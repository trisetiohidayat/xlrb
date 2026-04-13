---
title: XBRL Semantic Web and Linked Data — RDF, SPARQL, Knowledge Graphs
date: 2026-04-13
tags: [xbrl, semantic-web, RDF, SPARQL, knowledge-graph, linked-data, ontology, neo4j, triples]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-OIM-Future]], [[XBRL-AI-ML-Pipeline]], [[XBRL-Database-Schema-Design]]
---

# XBRL Semantic Web and Linked Data — RDF, SPARQL, Knowledge Graphs

**Summary:** XBRL was originally designed alongside RDF/OWL standards and natively supports RDF serialization. This page covers: XBRL RDF taxonomy export, SPARQL querying of XBRL data, Neo4j knowledge graph construction from XBRL filings, XBRL ontology design, and the gap between XBRL's current XML focus and the broader semantic web ecosystem.

---

## XBRL + RDF: Native Support

XBRL specification was designed with semantic web compatibility from the start:

```
XBRL → RDF MAPPING:
│
├── XBRL Concept (e.g. Assets)     → rdfs:Class (type) or rdf:Property
├── XBRL Linkbase role               → rdfs:seeAlso / owl:sameAs
├── XBRL Context                     → named graph in RDF
├── XBRL Fact                        → triple: entity → concept → value
├── XBRL Taxonomy label              → rdfs:label (multiple languages)
└── XBRL Hierarchy                  → SKOS taxonomy relations

RDF SERIALIZATION FORMATS:
├── Turtle (.ttl)          — human readable, recommended
├── RDF/XML (standard)     — legacy, verbose
├── JSON-LD                — modern, JSON-friendly
└── N-Triples             — line-based, efficient
```

### Arelle RDF Export

Arelle natively exports XBRL to RDF:

```bash
# Export XBRL instance to RDF
arelleCmdLine \
  --file instance.xbrl \
  --taxonomy taxonomy.zip \
  --exportRDF \
  --output /tmp/xbrl_facts.ttl

# Export taxonomy to OWL ontology
arelleCmdLine \
  --file taxonomy.zip \
  --exportRDF \
  --output /tmp/taxonomy_ontology.ttl
```

```python
# Python API: RDF export with Arelle
from arelle import ModelXbrl

model = ModelXbrl.load("/tmp/instance.xbrl")

# Export to RDF graph
model.exportRDF(
    "/tmp/output.ttl",
    namespace映射={
        "https://www.idx.co.id/taxonomy/2020": "idx",
    }
)

# Work with the RDF graph directly
graph = model.rdfGraph  # rdflib Graph object
for s, p, o in graph:
    print(f"{s} {p} {o}")
```

---

## XBRL Ontology Design

### Core XBRL RDF Ontology

```turtle
# xbrl-ontology.ttl — Core XBRL RDF vocabulary
@prefix xbrl:   <http://xbrl.org/2012/concept/> .
@prefix xbrli:  <http://xbrl.org/2012/instance/> .
@prefix rdfs:   <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rdf:    <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix xsd:    <http://www.w3.org/2001/XMLSchema#> .
@prefix skos:   <http://www.w3.org/2004/02/skos/core#> .

# XBRL Concept → RDFS Class
xbrl:Concept a rdfs:Class ;
    rdfs:label "XBRL Concept"@en ;
    rdfs:comment "Any reporting concept in an XBRL taxonomy"@en .

# Concept properties
xbrl:balance a rdf:Property ;
    rdfs:domain xbrl:Concept ;
    rdfs:range xsd:string ;
    rdfs:label "Balance type (debit/credit/none)"@en .

xbrl:periodType a rdf:Property ;
    rdfs:domain xbrl:Concept ;
    rdfs:range xsd:string ;
    rdfs:label "Period type (instant/duration)"@en .

# Concept relations
xbrl:extends a rdf:Property ;
    rdfs:label "extends"@en .
xbrl:requiresElement a rdf:Property ;
    rdfs:label "requires element"@en .

# XBRL Fact (instance) → RDF triple
xbrli:Fact a rdfs:Class .

xbrli:hasEntity a rdf:Property .
xbrli:hasPeriod a rdf:Property .
xbrli:hasValue a rdf:Property .
xbrli:hasUnit a rdf:Property .
```

### Extended IDX Taxonomy Ontology

```turtle
# idx-ontology.ttl — IDX-specific extensions
@prefix idx: <http://www.idx.co.id/ontology/2020/> .
@prefix xbrl: <http://xbrl.org/2012/concept/> .
@prefix skos: <http://www.w3.org/2004/02/skos/core#> .

# IDX Financial Statement Concepts
idx:Assets a xbrl:Concept ;
    xbrl:balance "debit" ;
    xbrl:periodType "instant" ;
    skos:broader idx:BalanceSheetAbstract ;
    skos:notation "idx:Assets" .

idx:RevenueFromContractsWithCustomers a xbrl:Concept ;
    xbrl:balance "credit" ;
    xbrl:periodType "duration" ;
    skos:broader idx:IncomeStatementAbstract .

# IDX Sector Classification
idx:sector a rdf:Property .
idx:industryGroup a rdf:Property .

idx:Finance a skos:Concept ;
    skos:prefLabel "Keuangan"@id ;
    skos:notation "sector-45" .

idx:Manufacturing a skos:Concept ;
    skos:prefLabel "Manufaktur"@id ;
    skos:notation "sector-20" .
```

---

## SPARQL Querying XBRL Data

### Basic SPARQL Queries

```sparql
-- Query 1: Get all assets for all companies in 2024
PREFIX idx: <http://www.idx.co.id/ontology/2020/>
PREFIX xbrli: <http://xbrl.org/2012/instance/>
PREFIX xbrl: <http://xbrl.org/2012/concept/>

SELECT ?company ?assets ?period
WHERE {
    ?fact a xbrli:Fact ;
          xbrl:concept idx:Assets ;
          xbrl:entity ?company ;
          xbrl:period ?period ;
          xbrl:value ?assets .

    FILTER(?period = "2024-12-31")
}
ORDER BY DESC(?assets)
LIMIT 20
```

```sparql
-- Query 2: Revenue comparison across sectors
PREFIX idx: <http://www.idx.co.id/ontology/2020/>
PREFIX xbrl: <http://xbrl.org/2012/concept/>
PREFIX xbrli: <http://xbrl.org/2012/instance/>

SELECT ?sector (AVG(?revenue) as ?avgRevenue) (COUNT(?company) as ?n)
WHERE {
    ?company idx:sector ?sector .
    ?fact xbrl:concept idx:RevenueFromContractsWithCustomers ;
          xbrl:entity ?company ;
          xbrl:value ?revenue ;
          xbrl:period "2024-12-31" .
}
GROUP BY ?sector
ORDER BY DESC(?avgRevenue)
```

```sparql
-- Query 3: Find companies with negative net income
PREFIX idx: <http://www.idx.co.id/ontology/2020/>
PREFIX xbrl: <http://xbrl.org/2012/concept/>

SELECT ?company ?netIncome
WHERE {
    ?fact xbrl:concept idx:ProfitLoss ;
          xbrl:entity ?company ;
          xbrl:value ?netIncome .
    FILTER(?netIncome < 0)
}
ORDER BY ?netIncome
```

### SPARQL Aggregation for Financial Ratios

```sparql
-- Query 4: Compute gross margin per company (derived ratio)
PREFIX idx: <http://www.idx.co.id/ontology/2020/>
PREFIX xbrl: <http://xbrl.org/2012/concept/>
PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>

SELECT ?company
       ?revenue
       ?cogs
       ((?revenue - ?cogs) / ?revenue * 100 as ?grossMarginPct)
WHERE {
    ?fact1 xbrl:concept idx:RevenueFromContractsWithCustomers ;
           xbrl:entity ?company ;
           xbrl:value ?revenue ;
           xbrl:period "2024-12-31" .

    ?fact2 xbrl:concept idx:CostOfRevenue ;
           xbrl:entity ?company ;
           xbrl:value ?cogs ;
           xbrl:period "2024-12-31" .

    FILTER(?revenue > 0)
}
ORDER BY DESC(?grossMarginPct)
```

---

## Neo4j Knowledge Graph from XBRL

Build a financial knowledge graph from XBRL filings:

```python
"""
XBRL → Neo4j Knowledge Graph Builder
Transform XBRL instance into a graph: companies, concepts, facts, ratios.
"""
import hashlib
from datetime import date
from typing import Optional

class XBRLToNeo4j:
    """Build Neo4j knowledge graph from XBRL instance."""

    def __init__(self, neo4j_uri: str, user: str, password: str):
        from neo4j import GraphDatabase
        self.driver = GraphDatabase.driver(neo4j_uri, auth=(user, password))

    def load_filing(
        self,
        xbrl_instance_path: str,
        taxonomy_path: str,
    ) -> None:
        """Load XBRL instance into Neo4j graph."""
        from arelle import ModelXbrl

        model = ModelXbrl.load(xbrl_instance_path, taxonomy=taxonomy_path)

        with self.driver.session() as session:
            # Load in a single transaction
            with session.begin_transaction() as tx:
                for fact in model.facts:
                    self._insert_fact(tx, fact)

                for concept in model.concepts.values():
                    self._insert_concept(tx, concept)

                for ctx in model.contexts.values():
                    self._insert_context(tx, ctx)

    def _insert_fact(self, tx, fact) -> None:
        """Insert a single fact as a graph node + relationships."""
        concept_name = fact.concept.name if fact.concept else 'unknown'

        cypher = """
        MERGE (c:Company {entityId: $entity_id})
        MERGE (concept:Concept {name: $concept_name})
        MERGE (ctx:Context {id: $context_id, period: $period})

        MERGE (c)-[:REPORTS]->(fact:Fact {
            id: $fact_id,
            value: $value,
            unit: $unit
        })-[:USES_CONCEPT]->(concept)
        MERGE (fact)-[:HAS_CONTEXT]->(ctx)
        """

        entity_id = fact.contextID.split('_')[0] if fact.contextID else 'unknown'
        context_parts = fact.contextID.split('_') if fact.contextID else []

        tx.run(cypher, {
            "entity_id": entity_id,
            "concept_name": concept_name,
            "context_id": fact.contextID or "unknown",
            "period": context_parts[-1] if len(context_parts) > 1 else "unknown",
            "fact_id": f"FACT-{hashlib.md5(f'{entity_id}{concept_name}{fact.contextID}'.encode()).hexdigest()[:12]}",
            "value": float(fact.value) if fact.value and fact.value.replace('.','').replace('-','').isdigit() else 0,
            "unit": str(fact.unit) if fact.unit else None,
        })

    def _insert_concept(self, tx, concept) -> None:
        """Insert concept with hierarchy."""
        cypher = """
        MERGE (concept:Concept {name: $name})
        SET concept.balance = $balance,
            concept.periodType = $period_type,
            concept.dataType = $data_type,
            concept.abstract = $abstract
        """
        tx.run(cypher, {
            "name": concept.name,
            "balance": getattr(concept, 'balance', None),
            "period_type": getattr(concept, 'periodType', None),
            "data_type": str(getattr(concept, 'type', 'unknown')),
            "abstract": getattr(concept, 'abstract', False),
        })

        # Add parent relationship if exists
        if hasattr(concept, 'parent'):
            tx.run("""
                MATCH (c:Concept {name: $child})
                MATCH (p:Concept {name: $parent})
                MERGE (c)-[:EXTENDS]->(p)
            """, {"child": concept.name, "parent": concept.parent.name})

    def compute_ratios_in_graph(self) -> None:
        """
        Compute financial ratios as graph-derived relationships.
        Uses Cypher aggregation.
        """
        with self.driver.session() as session:
            # Gross margin as relationship property
            session.run("""
                MATCH (c:Company)-[:REPORTS]->(rev:Fact)-[:USES_CONCEPT]->(rc:Concept {name: 'RevenueFromContractsWithCustomers'})
                MATCH (c)-[:REPORTS]->(cogs:Fact)-[:USES_CONCEPT]->(cc:Concept {name: 'CostOfRevenue'})
                MATCH (c)-[:REPORTS]->(f:Fact)-[:USES_CONCEPT]->(fc:Concept {name: 'ProfitLoss'})
                WHERE rev.period = cogs.period AND rev.period = f.period
                CREATE (c)-[:HAS_RATIO {
                    period: rev.period,
                    grossMargin: (rev.value - cogs.value) / rev.value * 100,
                    netMargin: f.value / rev.value * 100
                }]->(:RatioRecord {
                    period: rev.period,
                    revenue: rev.value,
                    grossProfit: rev.value - cogs.value,
                    netIncome: f.value
                })
            """)

    def sector_comparison_query(self, sector: str) -> list:
        """
        SPARQL-equivalent via Cypher: sector comparison.
        """
        with self.driver.session() as session:
            result = session.run("""
                MATCH (c:Company {sector: $sector})-[:REPORTS]->(f:Fact)-[:USES_CONCEPT]->(concept:Concept)
                WHERE concept.name IN ['Assets', 'RevenueFromContractsWithCustomers', 'ProfitLoss']
                RETURN c.name as company,
                       concept.name as concept,
                       f.value as value,
                       f.period as period
                ORDER BY c.name, concept.name
            """, sector=sector)
            return [dict(record) for record in result]


# --- Python usage ---
def build_idx_knowledge_graph( filings_dir: str, neo4j_uri: str ):
    """Build complete IDX knowledge graph from all filings."""
    import os

    loader = XBRLToNeo4j(neo4j_uri, "neo4j", "password")

    for filename in sorted(os.listdir(filings_dir)):
        if filename.endswith('.xbrl'):
            filepath = os.path.join(filings_dir, filename)
            print(f"Loading: {filename}")
            try:
                loader.load_filing(filepath, "/tmp/idx-taxonomy-2020.zip")
            except Exception as e:
                print(f"  Failed: {e}")

    # Compute derived ratios
    loader.compute_ratios_in_graph()
    print("Knowledge graph built successfully")
```

### Neo4j Query Examples (Cypher)

```cypher
-- Find all companies with ROE > 15%
MATCH (c:Company)-[:REPORTS]->(f:Fact)-[:USES_CONCEPT]->(concept:Concept {name: 'ReturnOnEquity'})
WHERE f.value > 0.15
RETURN c.name, c.sector, f.value as roe
ORDER BY f.value DESC

-- Trace ownership from XBRL facts (if available)
MATCH (parent:Company)-[:REPORTS]->(sub:Company)
WHERE parent.sector = 'Finance'
RETURN parent.name as parent, collect(sub.name) as subsidiaries

-- Multi-year trend for a specific company
MATCH (c:Company {name: 'PT Contoh Tbk'})-[:REPORTS]->(f:Fact)-[:USES_CONCEPT]->(concept:Concept {name: 'RevenueFromContractsWithCustomers'})
RETURN f.period as year, f.value as revenue
ORDER BY year

-- Identify anomalous ratios across sector
MATCH (c:Company)-[:HAS_RATIO]->(r)
WHERE r.grossMargin > 50 AND c.sector = 'Retail'
RETURN c.name, r.grossMargin, r.period
```

---

## XBRL LOD (Linked Open Data) Project

### Real-World XBRL LOD Implementations

| Project | URL | What It Does |
|---------|-----|-------------|
| **SEC XBRL LOD** | data.sec.gov/xbrl | US company filings as LOD, 20K+ companies |
| **EDINET RDF** | — | Japanese XBRL as structured data |
| **XBRL US Cloud** | xbrl.us | US GAAP taxonomy as linked data |
| **Esterum** | esterum.com | XBRL data marketplace (commercial) |
| **OpenDataWorld** | opendataworld.com | Financial data aggregator |

### Publishing XBRL as LOD

```python
"""
Publish XBRL instance as Linked Open Data.
Outputs Turtle/NTriples for public consumption.
"""
from dataclasses import dataclass
from datetime import datetime
from rdflib import Graph, Namespace, URIRef, Literal, RDF, RDFS
from rdflib.namespace import XSD

@dataclass
class XBRLLODPublisher:
    """
    Publish XBRL facts as Linked Open Data.
    Generates Turtle files for ingestion into triple stores.
    """

    base_uri: str  # e.g. "https://idx.example.com/xbrl/"

    XBRL = Namespace("http://xbrl.org/2012/concept/")
    IDX = Namespace("http://www.idx.co.id/ontology/2020/")
    TIME = Namespace("http://www.w3.org/2006/time#")

    def publish_filing(
        self,
        entity_name: str,
        period_end: str,
        facts: dict,
        output_path: str,
    ) -> None:
        """Publish XBRL filing as LOD."""
        g = Graph()

        entity_uri = URIRef(f"{self.base_uri}entity/{entity_name.replace(' ', '_')}")
        period_uri = URIRef(f"{self.base_uri}period/{period_end}")

        for concept_name, value in facts.items():
            concept_uri = URIRef(f"{self.IDX}{concept_name}")
            fact_uri = URIRef(f"{self.base_uri}fact/{entity_name}-{period_end}-{concept_name}")

            # Triple: fact → entity → concept
            g.add((fact_uri, RDF.type, self.XBRL['Fact']))
            g.add((fact_uri, self.XBRL['forEntity'], entity_uri))
            g.add((fact_uri, self.XBRL['forPeriod'], period_uri))
            g.add((fact_uri, self.XBRL['assertsConcept'], concept_uri))
            g.add((fact_uri, self.XBRL['value'], Literal(value, datatype=XSD.decimal)))

        # Serialize as Turtle
        g.serialize(output_path, format='turtle')
        print(f"Published {len(g)} triples to {output_path}")

    def publish_taxonomy(self, taxonomy_path: str, output_path: str) -> None:
        """Publish taxonomy as OWL ontology."""
        g = Graph()

        # Add XBRL base ontology
        g.add((URIRef(self.IDX), RDF.type, OWL.Ontology))
        g.add((URIRef(self.IDX), RDFS.label, Literal("IDX Taxonomy 2020")))

        # Load from Arelle model
        from arelle import ModelXbrl
        model = ModelXbrl.load(taxonomy_path)

        for concept in model.concepts.values():
            concept_uri = URIRef(f"{self.IDX}{concept.name}")
            g.add((concept_uri, RDF.type, self.XBRL['Concept']))
            g.add((concept_uri, RDFS.label, Literal(concept.name)))

            if hasattr(concept, 'periodType'):
                g.add((concept_uri, self.XBRL['periodType'], Literal(concept.periodType)))

        g.serialize(output_path, format='turtle')
```

---

## Triple Store Comparison for XBRL

| Store | Best For | Scale | SPARQL 1.1 | Notes |
|-------|----------|-------|------------|-------|
| **Apache Jena (Fuseki)** | General purpose, easy setup | Medium | ✓ | Good for single-node |
| **GraphDB (Ontotext)** | Enterprise, reasoning | Large | ✓ | RDFS/OWL inferencing |
| **Blazegraph** | High-volume (SEC-scale) | Very large | ✓ | Used by SEC LOD |
| **Neo4j** | Graph traversals, Cypher | Medium | ✗ (Cypher) | Best for analytics |
| **Amazon Neptune** | Cloud, multi-AZ | Large | ✓ | Managed service |
| **Virtuoso** | Linked data, LOD | Very large | ✓ | OpenLink Virtuoso |

---

## Related

- [[XBRL-OIM-Future]] — OIM (xBRL-JSON) and its RDF alignment
- [[XBRL-AI-ML-Pipeline]] — Neo4j graph used in ML pipeline
- [[XBRL-Database-Schema-Design]] — PostgreSQL vs RDF triple stores
- [[Arelle-Database-Integration]] — Arelle's RDF export options
- [[XBRL-Data-Extraction-Patterns]] — extracting facts for graph ingestion

## Sources

- [W3C XBRL RDF Mapping Specification](https://www.w3.org/TR/xbrl-rdf/)
- [SEC XBRL as Linked Open Data](https://www.sec.gov/developer)
- [Neo4j XBRL Use Cases](https://neo4j.com/use-cases/financial-analytics/)
- [XBRL International — Semantic Web](https://www.xbrl.org/contact-us/)