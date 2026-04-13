---
title: XBRL in AI/ML Pipelines — Training Data, NLP Extraction, Knowledge Graphs
date: 2026-04-12
tags: [xbrl, ai, machine-learning, nlp, knowledge-graph, data-science, development]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-Data-Consumption], [XBRL-OIM-Future], [Arelle-Database-Integration]]
---

# XBRL in AI/ML Pipelines — Training Data, NLP Extraction, Knowledge Graphs

**Summary:** XBRL adalah structured training data yang ideal untuk AI/ML — standardized taxonomy provides labeled data without annotation cost, machine-readable structure enables feature engineering, dan OIM JSON format enables direct ingestion. Use cases: financial NLP models, fraud detection, ESG scoring, automated analysis, dan knowledge graph construction.

---

## Why XBRL is Ideal for AI/ML

```
XBRL advantages for ML:
├── Standardized taxonomy → labeled data without annotation cost
├── Machine-readable → direct parsing, no OCR or NLP extraction needed
├── Structured facts → easy feature engineering
├── Dimensional data → multi-axis analysis possible
├── Time series → longitudinal datasets across years
└── Global coverage → comparable across companies/countries
```

---

## XBRL Data for Training

### Building Training Datasets

```python
import sqlite3
from arelle import ModelXbrl
import pandas as pd

def build_xbrl_training_dataset(filing_paths, output_db):
    """
    Build a structured dataset from XBRL filings for ML training.
    Each row = one fact, enabling supervised learning.
    """
    conn = sqlite3.connect(output_db)
    conn.execute("""
        CREATE TABLE xbrl_facts (
            fact_id INTEGER PRIMARY KEY,
            entity_id TEXT,
            entity_name TEXT,
            sector TEXT,
            year INTEGER,
            quarter INTEGER,
            concept TEXT,
            concept_label TEXT,
            value REAL,
            unit TEXT,
            scale INTEGER,
            period_type TEXT,
            is_consolidated INTEGER,
            filing_date TEXT,
            taxonomy_version TEXT
        )
    """)

    for path in filing_paths:
        model = ModelXbrl.load(path)

        # Extract entity info from DEI
        dei = extract_dei(model)

        for fact in model.facts:
            if fact.value is None:
                continue

            conn.execute("""
                INSERT INTO xbrl_facts VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)
            """, (
                None,                  # fact_id (auto)
                dei.get('entity_id'),
                dei.get('entity_name'),
                dei.get('sector'),
                dei.get('year'),
                dei.get('quarter'),
                fact.concept.name,
                fact.concept.label() if fact.concept else None,
                normalize_value(fact),
                str(fact.unit) if fact.unit else None,
                getattr(fact, 'scale', None),
                fact.context.periodType if fact.context else None,
                1 if is_consolidated(model, fact) else 0,
                dei.get('filing_date'),
                dei.get('taxonomy'),
            ))

        model.close()

    conn.execute("CREATE INDEX idx_entity ON xbrl_facts(entity_id, year)")
    conn.execute("CREATE INDEX idx_concept ON xbrl_facts(concept)")
    conn.commit()
    conn.close()

def extract_dei(model):
    """Extract DEI fields from instance."""
    dei = {}
    dei_map = {
        'EntityCentralIndexKey': 'entity_id',
        'EntityRegistrantName': 'entity_name',
        'Sector': 'sector',
        'AccountingPeriodEndDate': 'period',
    }
    for fact in model.facts:
        if fact.concept and 'DEI' in str(fact.concept.qname):
            key = str(fact.concept.qname).split(':')[-1]
            if key in dei_map:
                dei[dei_map[key]] = fact.value
    return dei
```

---

## NLP on XBRL Text Facts

### Text Extraction Pipeline

```python
from arelle import ModelXbrl
import pandas as pd

def extract_text_facts(instance_path):
    """Extract text disclosures (ix:nonNumeric) for NLP."""
    model = ModelXbrl.load(instance_path)

    records = []
    for fact in model.facts:
        # Skip numeric facts
        if not hasattr(fact, 'text') and not is_text_fact(fact):
            continue

        text = get_fact_text(fact)
        if not text or len(text) < 10:
            continue

        records.append({
            'concept': fact.concept.name,
            'concept_label': fact.concept.label() if fact.concept else None,
            'text': text,
            'period': str(fact.context.period) if fact.context else None,
            'entity': str(fact.context.entityIdentifier) if fact.context else None,
            'language': getattr(fact, 'xmlLang', 'en'),
            'word_count': len(text.split()),
            'char_count': len(text),
        })

    model.close()
    return pd.DataFrame(records)
```

### Sentiment Analysis on MD&A

```python
from transformers import pipeline
import pandas as pd

# Load pre-trained sentiment model
sentiment = pipeline("sentiment-analysis", model="nlptown/bert-base-multilingual-uncased-sentence-sentiment")

def analyze_mda_sentiment(text_facts_df):
    """Analyze sentiment of Management Discussion & Analysis text."""

    mda_facts = text_facts_df[
        text_facts_df['concept'].str.contains('ManagementDiscussion', na=False) |
        text_facts_df['concept_label'].str.contains('Discussion', na=False, case=False)
    ]

    results = []
    for _, row in mda_facts.iterrows():
        text = row['text'][:512]  # truncate for model
        try:
            sentiment_result = sentiment(text)[0]
            results.append({
                'entity': row['entity'],
                'period': row['period'],
                'sentiment_label': sentiment_result['label'],
                'sentiment_score': sentiment_result['score'],
                'text_length': len(row['text']),
            })
        except Exception as e:
            print(f"Error processing {row['entity']}: {e}")

    return pd.DataFrame(results)
```

---

## Structured ML: Financial Ratios from XBRL

### Feature Engineering

```python
import sqlite3
import pandas as pd
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import train_test_split

def prepare_ml_features(db_path):
    """Prepare features from XBRL facts for ML."""

    conn = sqlite3.connect(db_path)

    # Pivot: each company-year = one row
    df = pd.read_sql("""
        SELECT entity_id, year, concept, value
        FROM xbrl_facts
        WHERE concept IN (
            'idx:Revenue',
            'idx:GrossProfit',
            'idx:OperatingExpenses',
            'idx:ProfitForTheYear',
            'idx:Assets',
            'idx:Liabilities',
            'idx:Equity',
            'idx:CashAndCashEquivalents',
            'idx:WeightedAverageSharesOutstanding'
        )
    """, conn)

    # Pivot to wide format
    df['concept_clean'] = df['concept'].str.replace('idx:', '')
    pivot = df.pivot_table(
        index=['entity_id', 'year'],
        columns='concept_clean',
        values='value',
        aggfunc='first'
    ).reset_index()

    # Calculate financial ratios
    pivot['gross_margin'] = pivot['GrossProfit'] / pivot['Revenue']
    pivot['operating_margin'] = pivot['ProfitForTheYear'] / pivot['Revenue']
    pivot['debt_to_equity'] = pivot['Liabilities'] / pivot['Equity']
    pivot['current_ratio'] = pivot['Assets'] / pivot['Liabilities']
    pivot['roe'] = pivot['ProfitForTheYear'] / pivot['Equity']

    # Drop rows with missing target
    pivot = pivot.dropna(subset=['ProfitForTheYear', 'Revenue'])

    conn.close()
    return pivot

def train_ratio_model(db_path):
    """Train model to predict profit from other ratios."""
    df = prepare_ml_features(db_path)

    features = ['gross_margin', 'operating_margin', 'debt_to_equity',
                'current_ratio', 'roe', 'Assets', 'Revenue']
    X = df[features].fillna(0)
    y = df['ProfitForTheYear']

    X_train, X_test, y_train, y_test = train_test_split(
        X, y, test_size=0.2, random_state=42
    )

    model = RandomForestRegressor(n_estimators=100)
    model.fit(X_train, y_train)
    score = model.score(X_test, y_test)
    print(f"Model R² score: {score:.3f}")

    return model
```

---

## Knowledge Graph from XBRL

### Build Entity-Concept Knowledge Graph

```python
from arelle import ModelXbrl
import networkx as nx
from neo4j import GraphDatabase

def build_xbrl_knowledge_graph(filing_paths, neo4j_uri, user, password):
    """Build a knowledge graph from XBRL filings."""

    graph = nx.DiGraph()

    for path in filing_paths:
        model = ModelXbrl.load(path)

        # Nodes: Entities
        entity_id = get_entity_id(model)
        entity_name = get_entity_name(model)
        sector = get_sector(model)

        graph.add_node(entity_id, label='Company',
                       name=entity_name, sector=sector)

        # Nodes: Concepts (from taxonomy)
        for concept in model.concepts.values():
            if concept.name:
                graph.add_node(
                    concept.name,
                    label='Concept',
                    name=concept.label(),
                    type=str(concept.type),
                    periodType=concept.periodType,
                )

        # Edges: Company → Concept (has_fact)
        # and Concept → Concept (calculation relationships)
        for fact in model.facts:
            if fact.value is not None and fact.concept:
                graph.add_edge(
                    entity_id,
                    fact.concept.name,
                    label='reported',
                    value=float(fact.value),
                    period=str(fact.context.period) if fact.context else None,
                    year=extract_year(fact.context),
                )

        # Concept calculation edges
        for arcrole in ['http://www.xbrl.org/2003/arcrole/concept-calculation']:
            rels = model.relationshipSet(arcrole)
            for rel in rels or []:
                src = rel.source.name if rel.source else None
                tgt = rel.target.name if rel.target else None
                weight = getattr(rel, 'weight', 1)
                if src and tgt:
                    graph.add_edge(src, tgt, label='sum_of', weight=weight)

        model.close()

    # Save to Neo4j
    save_to_neo4j(graph, neo4j_uri, user, password)
    return graph

def save_to_neo4j(graph, uri, user, password):
    """Persist XBRL knowledge graph to Neo4j."""
    driver = GraphDatabase.driver(uri, auth=(user, password))

    with driver.session() as session:
        # Clear existing data
        session.run("MATCH (n) DETACH DELETE n")

        # Create nodes and edges
        for node, attrs in graph.nodes(data=True):
            label = attrs.get('label', 'Entity')
            props = {k: v for k, v in attrs.items() if k != 'label'}
            session.run(f"""
                MERGE (n:{label} {{id: $id}})
                SET n += $props
            """, id=node, props=props)

        for src, tgt, attrs in graph.edges(data=True):
            rel_type = attrs.get('label', 'RELATED')
            props = {k: v for k, v in attrs.items() if k != 'label'}
            session.run(f"""
                MATCH (a {{id: $src}}), (b {{id: $tgt}})
                MERGE (a)-[r:{rel_type}]->(b)
                SET r += $props
            """, src=src, tgt=tgt, props=props)

    driver.close()
```

---

## ESG Scoring from XBRL

```python
def compute_esg_score_from_xbrl(instance_path):
    """
    Compute ESG scores from XBRL facts.
    Maps XBRL concepts to ESG dimensions.
    """
    model = ModelXbrl.load(instance_path)

    esg = {
        'E': {'score': 0, 'max': 0, 'indicators': []},
        'S': {'score': 0, 'max': 0, 'indicators': []},
        'G': {'score': 0, 'max': 0, 'indicators': []},
    }

    # E: Environmental
    e_indicators = {
        'idx:EnergyConsumption': (1, 'lower_is_better'),
        'idx:WaterConsumption': (1, 'lower_is_better'),
        'idx:GreenhouseGasEmissions': (1, 'lower_is_better'),
        'idx:RenewableEnergyUsage': (1, 'higher_is_better'),
        'idx:WasteRecycled': (1, 'higher_is_better'),
    }

    # S: Social
    s_indicators = {
        'idx:EmployeeCount': (1, 'neutral'),
        'idx:WomenInWorkforce': (1, 'higher_is_better'),
        'idx:TrainingHoursPerEmployee': (1, 'higher_is_better'),
        'idx:SafetyIncidents': (1, 'lower_is_better'),
    }

    # G: Governance
    g_indicators = {
        'idx:BoardIndependence': (1, 'higher_is_better'),
        'idx:RelatedPartyTransactions': (1, 'lower_is_better'),
        'idx:AuditFees': (1, 'neutral'),
    }

    for fact in model.facts:
        concept = fact.concept.name if fact.concept else None
        value = parse_numeric(fact.value)

        for indicator, (weight, direction) in {**e_indicators, **s_indicators, **g_indicators}.items():
            if concept == indicator and value is not None:
                dimension = 'E' if indicator in e_indicators else ('S' if indicator in s_indicators else 'G')
                esg[dimension]['max'] += weight
                esg[dimension]['indicators'].append({'concept': concept, 'value': value})
                if direction == 'higher_is_better':
                    esg[dimension]['score'] += weight * min(value / 100, 1)
                elif direction == 'lower_is_better':
                    esg[dimension]['score'] += weight * max(0, 1 - value / 100)

    model.close()

    for dim in esg:
        if esg[dim]['max'] > 0:
            esg[dim]['pct'] = esg[dim]['score'] / esg[dim]['max'] * 100

    return esg
```

---

## OIM JSON for ML Ingestion

xBRL-JSON makes ML ingestion trivial:

```python
import requests
import json
import pandas as pd

def load_xbrl_json_as_training_data(api_url):
    """Load xBRL-JSON and convert to ML-ready DataFrame."""
    response = requests.get(api_url)
    data = response.json()

    rows = []
    for concept, facts in data['facts'].items():
        for fact in facts:
            rows.append({
                'concept': concept,
                'value': fact.get('value'),
                'unit': fact.get('unit', {}).get('measure'),
                'period': data['contexts'][fact.get('contextRef', '')]['period'],
                'entity': data['document']['reportingEntity']['identifier'],
            })

    return pd.DataFrame(rows)
```

---

## Related

- [[XBRL-Data-Consumption]] — How to access XBRL data for analysis
- [[XBRL-OIM-Future]] — xBRL-JSON format for ML
- [[Arelle-Database-Integration]] — Build XBRL SQLite/PostgreSQL datasets
- [[XBRL-Pipeline-End-to-End]] — Pipeline that feeds ML

## Sources

- [XBRL International AI/ML](https://www.xbrl.org/usage/artificial-intelligence-machine-learning/)
- [xBRL-JSON Spec](https://www.xbrl.org/specification/xbrl-json/rec/2024-03-18/)
