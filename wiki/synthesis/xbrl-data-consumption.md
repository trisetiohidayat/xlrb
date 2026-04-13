---
title: XBRL Data Consumption — How Third Parties Use XBRL Data
date: 2026-04-12
tags: [xbrl, consumption, analytics, fintech, investor, api, data-access]
sources: [idx-xbrl-perusahaan-tercatat, xbrl-international-web]
links: [[XBRL]], [[Indonesia-Stock-Exchange-IDX]], [[IDXnet]], [[Inline-XBRL]], [[XBRL-OIM-Future]], [[XBRL-Pipeline-End-to-End]]
---

# XBRL Data Consumption — How Third Parties Use XBRL Data

**Summary:** XBRL data consumption adalah tahap akhir pipeline — bagaimana investor, analis, regulator, dan fintech mengakses dan memanfaatkan XBRL data. Indonesia masih terbatas pada file-based consumption (manual download), sementara global trend bergerak ke API-first dan streaming data.

---

## Consumption Landscape

```
                    XBRL FILING
                        │
        ┌───────────────┼────────────────────┐
        │               │                    │
   ┌────▼────┐   ┌──────▼──────┐   ┌────────▼────────┐
   │ VIEWER   │   │  DOWNLOAD   │   │   API ACCESS    │
   │ (web)    │   │  (file)    │   │  (programmatic)  │
   └────┬────┘   └──────┬──────┘   └────────┬────────┘
        │               │                   │
   IDX XBRL       IDX XBRL           EDINET (Japan)
   Viewer         Download            SEC EDGAR
   BEI Website    idx.co.id          ESMA ODRS
                              ┌──────────────┐
                              │   CONSUMER   │
                              │              │
                              │  Investor    │
                              │  Analyst     │
                              │  Fintech     │
                              │  Regulator   │
                              │  Academic    │
                              │  Journalist  │
                              └──────────────┘
```

---

## Consumer Types

### 1. Retail Investor

**Use case:** Understand a company's financial health.

**Access method:** IDX XBRL Viewer (web browser)

```bash
# Process: Manual, no technical knowledge required
1. Open idx.co.id/xbrl
2. Find company
3. Click XBRL Viewer
4. Browse financial statements
5. Compare years
```

**Limitations:**
- No bulk download
- No programmatic comparison
- Human-readable only

### 2. Financial Analyst

**Use case:** Quantitative analysis of multiple companies.

**Access method:** Download ZIP, parse with Arelle, analyze in Python/R.

```python
from arelle import ModelXbrl
import pandas as pd

# Step 1: Download and extract from idx.co.id
# (Manual or via web scraping)

# Step 2: Parse with Arelle
def extract_facts(instance_path):
    model = ModelXbrl.load(instance_path)

    facts = []
    for fact in model.facts:
        facts.append({
            'concept': fact.concept.name,
            'value': float(fact.value),
            'unit': str(fact.unit) if fact.unit else None,
            'period': fact.context.period,
            'entity': fact.context.entityIdentifier,
        })

    model.close()
    return pd.DataFrame(facts)

# Step 3: Analyze
revenue_df = extract_facts('PT-Test-Tbk-2024.xml')
print(revenue_df[revenue_df['concept'].str.contains('Revenue')])
```

### 3. Fintech / App Developer

**Use case:** Build investment apps, portfolio trackers, screening tools.

**Current Indonesia state:** No public API. Must scrape or manually download.

**Required capabilities:**
```python
# Ideal: XBRL API client
import xbrl_api_client

client = xbrl_api_client.IDXClient()

# List all companies
companies = client.list_companies()

# Get latest filing
filing = client.get_filing(
    company='BBCA',
    year=2024,
    filing_type='annual'
)

# Get specific facts
revenue = filing.get_fact('idx:Revenue')
assets = filing.get_fact('idx:Assets')
```

**Comparison: EDINET API (Japan)**

EDINET provides a public API that Indonesian fintech desperately needs:

```python
# EDINET API - works today
import requests

# Search for XBRL documents
response = requests.get(
    "https://disclosure.edinet.go.jp/api/v2/documents.json",
    params={
        "date": "2024-12-31",
        "type": 2,  # XBRL
        "secCode": "1234"
    },
    headers={"Ocp-Apim-Subscription-Key": API_KEY}
)

for doc in response.json()["results"]:
    # Download XBRL ZIP
    xbrl_zip_url = doc["xbrlFile"]
    # Parse and analyze
```

### 4. Regulator (OJK, DJP)

**Use case:** Supervisory oversight, tax compliance, market surveillance.

**Access method:** Direct system-to-system integration with BEI.

```python
# Regulator direct access (hypothetical)
class RegulatorAccess:
    def __init__(self, regulator_id):
        self.regulator_id = regulator_id
        self.access_level = "full"  # vs "public"

    def get_all_filings(self, date_range):
        """Get all XBRL filings for supervisory review."""
        return self.bei_api.get_filings(
            access_level="regulatory",
            date_from=date_range[0],
            date_to=date_range[1],
            include_drafts=False
        )

    def cross_check_filings(self, entity_id):
        """Cross-check XBRL data with tax filings (DJP)."""
        xbrl_data = self.get_filing(entity_id, "annual", 2024)
        tax_data = self.djp_api.get_tax_return(entity_id, 2024)
        return self.compare(xbrl_data, tax_data)
```

### 5. Academic Researcher

**Use case:** Empirical research on financial reporting quality.

**Ideal access:** Bulk XBRL data download + XBRL database.

```python
# Build research database from XBRL
from arelle import ModelXbrl
import sqlite3

def build_research_db(filing_paths, output_db):
    """Build SQLite database for academic research."""
    conn = sqlite3.connect(output_db)
    conn.execute("""
        CREATE TABLE facts (
            company_id TEXT,
            year INTEGER,
            concept TEXT,
            value REAL,
            unit TEXT,
            period TEXT,
            is_consolidated INTEGER
        )
    """)

    for path in filing_paths:
        model = ModelXbrl.load(path)
        for fact in model.facts:
            conn.execute("""
                INSERT INTO facts VALUES (?, ?, ?, ?, ?, ?, ?)
            """, (
                fact.context.entityIdentifier,
                extract_year(fact.context),
                fact.concept.name,
                fact.value,
                str(fact.unit),
                str(fact.context.period),
                is_consolidated(fact.context)
            ))
        model.close()

    conn.execute("CREATE INDEX idx_concept ON facts(concept)")
    conn.execute("CREATE INDEX idx_company ON facts(company_id)")
    conn.commit()
    conn.close()
```

---

## Access Methods Comparison

| Feature | IDX Viewer | IDX Download | EDINET API | SEC EDGAR API |
|---------|-----------|--------------|------------|---------------|
| **Format** | HTML | ZIP (XBRL XML) | JSON + XBRL ZIP | JSON + XBRL |
| **Bulk access** | No | Manual | Yes (API) | Yes (API) |
| **Real-time** | No | No | No (daily) | Yes |
| **Historical** | Limited | Limited | 10+ years | 20+ years |
| **Filter by date** | Yes | Manual | Yes (API) | Yes (API) |
| **Filter by industry** | No | Manual | Yes | Yes |
| **API available** | No | No | Yes | Yes |
| **Free access** | Yes | Yes | Yes (limited) | Yes |

---

## Data Quality from Consumer Perspective

### Common Issues

| Issue | Frequency | Consumer Impact | Detection |
|-------|----------|----------------|-----------|
| Missing facts (nulls) | High | Incomplete analysis | Check for zero vs null |
| Wrong period type | Medium | Incorrect comparability | Context period check |
| Scale inconsistency | High | Apples-to-oranges | Normalize units |
| Duplicate facts | Low | Double counting | Arelle deduplication |
| Delayed filings | Medium | Stale data | Compare filing date |
| Revision filings | Medium | Data not latest | Track amendment flags |

### Data Cleaning Pipeline

```python
def clean_xbrl_for_analysis(instance_path, prior_year_path=None):
    """Clean XBRL facts for financial analysis."""
    model = ModelXbrl.load(instance_path)

    facts = {}
    for fact in model.facts:
        key = (fact.concept.name, str(fact.context.period))
        value = normalize_value(fact.value, fact.unit)

        if key in facts:
            # Deduplicate — prefer more recent/amended
            if is_amended(fact) and not is_amended(facts[key]):
                facts[key] = fact
        else:
            facts[key] = fact

    model.close()

    # Convert to analysis-ready format
    df = pd.DataFrame([
        {
            'concept': k[0],
            'period': k[1],
            'value': normalize_value(v.value, v.unit),
            'unit': normalize_unit(v.unit),
            'scale': get_scale(v),
        }
        for k, v in facts.items()
    ])

    return df

def normalize_value(value, unit):
    """Normalize to millions IDR."""
    if value is None:
        return None
    try:
        v = float(value)
    except:
        return None

    # Scale normalization
    if unit and 'millions' in str(unit).lower():
        v = v  # Already in millions
    else:
        v = v / 1_000_000  # Convert to millions

    return round(v, 3)
```

---

## OIM as Game-Changer for Consumption

OIM (Open Information Model) dramatically simplifies consumption:

### xBRL-JSON Example

```json
{
  "document": {
    "type": "XBRL-JSON",
    "version": "1.0",
    "taxonomy": "idx-taxonomy-2020",
    "entity": "BBCA",
    "period": "2024-12-31"
  },
  "facts": {
    "idx:Revenue": [{
      "value": 94781000,
      "unit": "IDR",
      "scale": 6,
      "decimals": -3,
      "context": "current",
      "footnotes": []
    }],
    "idx:Assets": [{
      "value": 1250000000000,
      "unit": "IDR",
      "scale": 6,
      "context": "current"
    }]
  },
  "contexts": {
    "current": {
      "entity": "BBCA",
      "period": {"instant": "2024-12-31"}
    }
  },
  "units": {
    "u-IDR": {"measure": "iso4217:IDR"}
  }
}
```

Consumer benefit: No XML parsing required, direct JSON consumption in any language.

---

## Indonesia-Specific Gaps

### Gap 1: No Public XBRL API

**Impact:** No Indonesian fintech XBRL products, no programmatic analysis.

**Recommendation:** IDX should follow EDINET's API model:
- Public JSON API for document discovery
- XBRL ZIP download endpoint
- Rate limit: 100 requests/hour (free tier)

### Gap 2: No Bulk Data Download

**Impact:** Academic research and market analysis are severely limited.

**Recommendation:** XBRL database for researchers (like SEC's XBRL database).

### Gap 3: No Amendment Tracking API

**Impact:** Analysts may use superseded data.

**Recommendation:** Flag amended filings, provide amendment history.

### Gap 4: Limited XBRL Viewer Features

**Impact:** IDX XBRL Viewer has less functionality than SEC IX Viewer.

**Recommendation:** Add comparison view, export to Excel, embeddable widgets.

---

## Related

- [[XBRL-Pipeline-End-to-End]] — Complete pipeline architecture
- [[Indonesia-Stock-Exchange-IDX]] — BEI entity
- [[EDINET]] — Reference API model
- [[XBRL-OIM-Future]] — xBRL-JSON format
- [[Inline-XBRL]] — Human + machine readable
- [[Arelle-Database-Integration]] — Build XBRL analysis database

## Sources

- [XBRL International](https://www.xbrl.org/)
- [EDINET API](https://disclosure.edinet.go.jp/api/)
- [SEC EDGAR](https://www.sec.gov/edgar/sec-api)
- [IDX XBRL](https://idx.co.id/xbrl)
