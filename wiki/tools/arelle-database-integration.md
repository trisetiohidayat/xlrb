---
title: Arelle Database Integration
date: 2026-04-12
tags: [arelle, xbrl, database, sqlite, postgresql, integration, sql]
sources: [xbrl-international-web]
links: [[Arelle]], [[Arelle-Python-API-Tutorial]], [[Odoo-XBRL-Integration]], [[Formula-Asersi-XBRL]]
---

# Arelle Database Integration

**Summary:** Arelle mendukung integrasi database untuk menyimpan dan querying XBRL facts secara persistent. OIM export dan SQLite output memungkinkan integrasi dengan sistem accounting (termasuk Odoo) untuk analisis dan auditing.

## Database Output Formats

Arelle mendukung beberapa format database-oriented output:

| Format | Use Case | Integration |
|--------|----------|-------------|
| **SQLite** | Standalone storage, single filing | Direct query |
| **OIM JSON** | Modern format, AI-ready | REST API, Odoo |
| **OIM CSV** | Spreadsheet analysis | pandas, Excel |
| **Inline DB Plugin** | Live PostgreSQL/MySQL | Enterprise systems |

---

## SQLite Export

### Basic Export

```python
from arelle import ModelXbrl

model = ModelXbrl.load("instance.xml")
model.save("filing.db", format="SQLite")
```

### Query SQLite Output

```python
import sqlite3

conn = sqlite3.connect("filing.db")
cursor = conn.cursor()

# List all tables
cursor.execute("SELECT name FROM sqlite_master WHERE type='table';")
print(cursor.fetchall())

# Query facts
cursor.execute("""
    SELECT concept_name, value, period
    FROM fact
    JOIN dimension USING (dimension_id)
    WHERE concept_name LIKE '%Revenue%'
""")
for row in cursor.fetchall():
    print(row)

conn.close()
```

### Merged Database

```python
# Append facts to existing database
from arelle import ModelXbrl

model = ModelXbrl.load("instance2.xml")
model.save("consolidated.db", format="SQLite", append=True)
```

---

## OIM (Open Information Model) Export

OIM adalah format modern yang lebih mudah diintegrasikan dengan sistem modern:

### JSON Export

```python
from arelle import ModelXbrl

model = ModelXbrl.load("instance.xml")
model.save("filing.oim.json", format="JSON")
```

### OIM JSON Structure

```json
{
  "document": {
    "type": "XBRL-JSON",
    "version": "1.0"
  },
  "facts": {
    "idx:Revenue": [
      {
        "value": 1000000000,
        "unit": "IDR",
        "period": "2024-12-31",
        "dimensions": {
          "idx:Entity": "BBCA"
        }
      }
    ]
  },
  "contexts": {...},
  "units": {...}
}
```

### CSV Export (OIM)

```python
# Export as CSV for pandas
from arelle import ModelXbrl

model = ModelXbrl.load("instance.xml")

# Save as CSV (one file per concept type)
for concept in ["Revenue", "Expenses", "Assets"]:
    model.saveFactsCSV(
        f"facts_{concept}.csv",
        conceptFilter=concept
    )
```

### Load OIM into pandas

```python
import pandas as pd

# Load OIM CSV
facts_df = pd.read_csv("facts.csv")
print(facts_df.head())

# Filter for analysis
revenue_df = facts_df[facts_df['concept'].str.contains('Revenue')]
print(revenue_df[['period', 'value', 'unit']])
```

---

## PostgreSQL Integration

### Schema Setup

```sql
-- Create XBRL facts table
CREATE TABLE xbrl_facts (
    id SERIAL PRIMARY KEY,
    entity_id VARCHAR(50),
    concept_name VARCHAR(255),
    value DECIMAL(20, 3),
    unit VARCHAR(50),
    period_start DATE,
    period_end DATE,
    period_instant DATE,
    filing_id INTEGER,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Indexes for fast queries
CREATE INDEX idx_facts_entity ON xbrl_facts(entity_id);
CREATE INDEX idx_facts_concept ON xbrl_facts(concept_name);
CREATE INDEX idx_facts_period ON xbrl_facts(period_end);
```

### Export to PostgreSQL

```python
import psycopg2
from arelle import ModelXbrl

def export_to_postgres(instance_path, conn_params):
    model = ModelXbrl.load(instance_path)

    conn = psycopg2.connect(**conn_params)
    cursor = conn.cursor()

    for fact in model.facts:
        cursor.execute("""
            INSERT INTO xbrl_facts
            (entity_id, concept_name, value, unit,
             period_start, period_end, period_instant)
            VALUES (%s, %s, %s, %s, %s, %s, %s)
        """, (
            fact.context.entityIdentifier,
            fact.concept.name,
            fact.value,
            str(fact.unit) if fact.unit else None,
            fact.context.startDate,
            fact.context.endDate,
            fact.context.instant
        ))

    conn.commit()
    cursor.close()
    conn.close()
    model.close()
```

---

## Graph Database (RDF)

Arelle can export XBRL as RDF for graph databases:

```bash
# Export as RDF
arelleCmdLine \
  --file instance.xml \
  --outputFormat RDF \
  --saveOutput facts.rdf
```

### Load into Neo4j

```python
from neo4j import GraphDatabase

def load_rdf_to_neo4j(rdf_file, uri, user, password):
    driver = GraphDatabase.driver(uri, auth=(user, password))

    with driver.session() as session:
        # Load RDF using APOC
        session.run("""
            CALL apoc.import.rdf(
                $file,
                "N-TRIPLES",
                {shortenUrls: true}
            )
        """, file=rdf_file)

    driver.close()
```

---

## Odoo Integration Pattern

### Step 1: Export XBRL to SQLite

```python
from arelle import ModelXbrl

def extract_facts_for_odoo(instance_path, output_db):
    model = ModelXbrl.load(instance_path)

    # Export facts to SQLite
    model.save(output_db, format="SQLite")

    model.close()
    return output_db
```

### Step 2: Sync to Odoo

```python
import sqlite3
import xmlrpc.client

def sync_to_odoo(sqlite_db, odoo_url, db, user, password):
    # Connect to Odoo
    uid = xmlrpc.client.ServerProxy(f"{odoo_url}/xmlrpc/2/common").authenticate(
        db, user, password, {}
    )
    models = xmlrpc.client.ServerProxy(f"{odoo_url}/xmlrpc/2/object")

    # Read facts from SQLite
    conn = sqlite3.connect(sqlite_db)
    cursor = conn.cursor()

    cursor.execute("""
        SELECT entity_id, concept_name, value, period_instant
        FROM fact
        WHERE concept_name LIKE 'idx:%'
    """)

    for entity, concept, value, period in cursor.fetchall():
        # Map to Odoo account.move.line
        odoo_account = map_concept_to_odoo_account(concept)
        if odoo_account:
            models.execute_kw(
                db, uid, password,
                'account.move.line', 'create', [{
                    'account_id': odoo_account,
                    'balance': value,
                    'date': period,
                    'x_src_concept': concept,
                }]
            )

    conn.close()
```

---

## Query Patterns

### Find Inconsistencies Across Filings

```python
import sqlite3

def find_balance_sheet_errors(db_paths):
    """Find filings where Assets ≠ Liabilities + Equity."""
    for db_path in db_paths:
        conn = sqlite3.connect(db_path)
        cursor = conn.cursor()

        cursor.execute("""
            SELECT
                (SELECT value FROM fact WHERE concept_name = 'idx:Assets') -
                (SELECT value FROM fact WHERE concept_name = 'idx:Liabilities') -
                (SELECT value FROM fact WHERE concept_name = 'idx:Equity')
            AS imbalance
        """)

        imbalance = cursor.fetchone()[0]
        if abs(imbalance) > 0.01:
            print(f"Error in {db_path}: imbalance = {imbalance}")

        conn.close()
```

### Time Series Analysis

```python
import sqlite3
import pandas as pd

def build_time_series(db_dir, concept):
    files = glob.glob(f"{db_dir}/*.db")

    records = []
    for f in files:
        conn = sqlite3.connect(f)
        df = pd.read_sql(f"""
            SELECT value, period_instant AS date
            FROM fact
            WHERE concept_name = 'idx:{concept}'
        """, conn)
        conn.close()
        records.append(df)

    combined = pd.concat(records)
    combined['date'] = pd.to_datetime(combined['date'])
    return combined.sort_values('date')
```

---

## Performance Tips

| Technique | Benefit |
|-----------|---------|
| Index concepts + periods | 10x faster queries |
| Use append mode for bulk | Single DB per entity |
| Filter in SQL, not Python | 100x faster for large datasets |
| Use OIM JSON for web APIs | Simpler parsing |

---

## Related

- [[Arelle]] — Entity page
- [[Arelle-Python-API-Tutorial]] — API reference
- [[Odoo-XBRL-Integration]] — Odoo integration architecture
- [[Formula-Asersi-XBRL]] — Formula validation
- [[XBRL-OIM-Future]] — OIM format details

## Sources

- [Arelle OIM Plugin](https://arelle.readthedocs.io/en/latest/plugins/popular/save_loadable_oim.html)
- [Arelle SQLite](https://arelle.readthedocs.io/en/latest/plugins/popular/xbrldb.html)
