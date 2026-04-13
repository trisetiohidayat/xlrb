---
title: XBRL Data Exchange Formats — JSON, OIM, CSV, XBRL-XML
date: 2026-04-12
tags: [xbrl, data-exchange, json, oim, csv, format, api, integration]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-OIM-Future]], [[Inline-XBRL]], [[XBRL-Pipeline-End-to-End]], [[XBRL-Data-Consumption]]
---

# XBRL Data Exchange Formats — JSON, OIM, CSV, XBRL-XML

**Summary:** XBRL data exchange formats telah berkembang dari XML-only ke JSON, CSV, dan OIM (Open Information Model). Setiap format punya use case berbeda: XML untuk submission (regulatory), JSON untuk APIs dan developer, CSV untuk analytics, OIM sebagai future-ready standard.

---

## Format Landscape

```
XBRL FORMATS
    │
    ├── XBRL XML (Legacy/Regulatory)
    │   ├── Plain XBRL Instance  (.xml)
    │   ├── iXBRL               (.xhtml)
    │   └── Taxonomy packages   (.zip)
    │
    ├── OIM — Open Information Model (Modern)
    │   ├── xBRL-JSON           (.json)
    │   ├── xBRL-CSV           (.csv)
    │   └── xBRL-Linked-Data   (.ttl, .rdf)
    │
    └── Third-party / Derivative
        ├── RDF (SEC)
        └── Excel-compatible
```

---

## Format Comparison

| Aspect | XBRL XML | xBRL-JSON | xBRL-CSV | iXBRL |
|--------|----------|-----------|---------|-------|
| **Standard body** | XBRL International | XBRL International | XBRL International | XBRL International |
| **Status** | REC (stable) | REC (2024) | NOTE | REC |
| **Primary use** | Regulatory submission | APIs, developer | Data analysis | Human+machine readable |
| **Human readable** | No | Yes | Yes | Yes |
| **Schema validation** | XSD | JSON Schema | CSVW spec | XHTML + embedded |
| **Browser renderable** | No | Yes | No | Yes |
| **AI/ML friendly** | Low | High | Medium | Medium |
| **File size** | Large | Medium | Small | Large |
| **Indonesia use** | ✅ Mandatory (IDX) | ❌ Not supported | ❌ Not supported | ❌ Not supported |
| **EU (ESEF)** | Partial | Partial | No | ✅ Mandatory |
| **Japan (EDINET)** | ✅ API available | ✅ API available | No | No |

---

## XBRL XML (Plain Instance)

The traditional format — what IDX, EDINET, and SEC use.

```xml
<xbrli:xbrl>
  <xbrli:context id="ctx-2024">
    <xbrli:entity>
      <xbrli:identifier scheme="https://idx.co.id">BBCA</xbrli:identifier>
    </xbrli:entity>
    <xbrli:period>
      <xbrli:instant>2024-12-31</xbrli:instant>
    </xbrli:period>
  </xbrli:context>
  <xbrli:unit id="u-IDR">
    <xbrli:measure>iso4217:IDR</xbrli:measure>
  </xbrli:unit>
  <idx:Revenue contextRef="ctx-2024" unitRef="u-IDR"
               decimals="-3" scale="6">
    94,781,000,000,000
  </idx:Revenue>
</xbrli:xbrl>
```

**Strengths:**
- Universal regulatory acceptance
- Full schema validation
- Well-understood tooling (Arelle, etc.)

**Weaknesses:**
- Verbose, large file sizes
- Complex to parse
- Not developer-friendly

---

## xBRL-JSON (OIM)

The modern JSON representation of XBRL data.

### Specification

- **Spec:** [XBRL JSON Specification](https://www.xbrl.org/specification/xbrl-json/rec/2024-03-18/)
- **Status:** REC (March 2024) — officially standardized
- **File extension:** `.json`

### Document Structure

```json
{
  "document": {
    "type": "XBRL-JSON",
    "version": "1.0",
    "taxonomy": "https://www.xbrl.org/taxonomy/ifrs/ifrs-corptax-2024-01-01",
    "reportingEntity": {
      "identifier": "BBCA",
      "scheme": "https://idx.co.id"
    },
    "period": {
      "instant": "2024-12-31"
    },
    "creationTimestamp": "2024-03-28T14:30:00Z",
    "lang": "en"
  },

  "facts": {
    "ifrs:Revenue": [
      {
        "value": 94781000000000,
        "decimals": -3,
        "unit": { "measure": "iso4217:IDR" },
        "contextRef": "current_instant",
        "isAbstract": false,
        "isTypedDimension": false
      }
    ],

    "ifrs:Assets": [
      {
        "value": 1250000000000000,
        "decimals": -3,
        "unit": { "measure": "iso4217:IDR" },
        "contextRef": "current_instant"
      }
    ]
  },

  "contexts": {
    "current_instant": {
      "entity": { "identifier": "BBCA", "scheme": "https://idx.co.id" },
      "period": { "instant": "2024-12-31" }
    }
  },

  "units": {
    "u-IDR": { "measure": "iso4217:IDR" }
  },

  "taxonomy": {
    "labels": {
      "ifrs:Revenue": { "en": "Revenue", "id": "Pendapatan" }
    }
  }
}
```

### Python: Parse xBRL-JSON

```python
import json
import requests

def fetch_xbrl_json(ticker, year):
    """Fetch xBRL-JSON filing (when IDX supports it)."""
    # Note: IDX currently doesn't support xBRL-JSON
    # This is how it would work:

    response = requests.get(
        f"https://api.idx.co.id/xbrl/v1/filings/{ticker}/{year}",
        headers={"Accept": "application/xbrl+json"}
    )
    return response.json()

def analyze_json_filing(json_data):
    """Analyze xBRL-JSON filing."""
    facts = json_data["facts"]

    # Get revenue
    revenue = facts.get("idx:Revenue", [{}])[0].get("value", 0)
    assets = facts.get("idx:Assets", [{}])[0].get("value", 0)

    print(f"Revenue: {revenue:,.0f} IDR")
    print(f"Assets:  {assets:,.0f} IDR")

    # All facts as DataFrame
    rows = []
    for concept, fact_list in facts.items():
        for fact in fact_list:
            rows.append({
                "concept": concept,
                "value": fact.get("value"),
                "unit": fact.get("unit", {}).get("measure"),
                "period": fact.get("contextRef"),
            })

    import pandas as pd
    return pd.DataFrame(rows)
```

---

## xBRL-CSV (OIM)

Tabular format for spreadsheet-compatible analysis.

### Use Case

- Direct pandas loading
- Excel import
- Data journalism
- Simple financial analysis

### Structure

```csv
# facts.csv
concept,value,unit,period,entity,dimensions
idx:Revenue,94781000,IDR,2024-12-31,BBCA,
idx:Assets,1250000000,IDR,2024-12-31,BBCA,
idx:Liabilities,750000000,IDR,2024-12-31,BBCA,
idx:Equity,500000000,IDR,2024-12-31,BBCA,
idx:Revenue,89120000,IDR,2023-12-31,BBCA,
```

### Python: Generate and Load

```python
import pandas as pd
from arelle import ModelXbrl

def xbrl_to_csv(instance_xml, output_csv):
    """Export XBRL facts as CSV (OIM format)."""
    model = ModelXbrl.load(instance_xml)

    rows = []
    for fact in model.facts:
        rows.append({
            "concept": fact.concept.name,
            "value": fact.value,
            "unit": str(fact.unit) if fact.unit else "",
            "period": str(fact.context.period),
            "entity": str(fact.context.entityIdentifier),
        })

    df = pd.DataFrame(rows)
    df.to_csv(output_csv, index=False)
    model.close()

    return output_csv

def csv_for_analysis(csv_path):
    """Load xBRL CSV for financial analysis."""
    df = pd.read_csv(csv_path)

    # Pivot for comparison
    pivot = df.pivot_table(
        values="value",
        index="concept",
        columns="period"
    )

    # Calculate growth
    periods = sorted(df["period"].unique())
    revenue = pivot.loc["idx:Revenue"]
    if len(periods) >= 2:
        growth = (revenue[periods[-1]] - revenue[periods[-2]]) / revenue[periods[-2]]
        print(f"Revenue growth: {growth:.1%}")

    return pivot
```

---

## OIM Conversion with Arelle

### Export Instance → OIM JSON

```bash
arelleCmdLine \
  --file instance.xml \
  --plugin "saveLoadableOim" \
  --saveOutput instance.oim.json \
  --outputFormat OIM
```

### Export Instance → OIM CSV

```bash
arelleCmdLine \
  --file instance.xml \
  --plugin "saveLoadableOim" \
  --outputFormat csv \
  --saveOutput facts.csv
```

### Python: Convert XML → JSON → CSV

```python
from arelle import ModelXbrl
import json

def convert_instance_to_oim(instance_path):
    """Convert XBRL XML to OIM JSON and CSV."""
    model = ModelXbrl.load(instance_path)

    # Build OIM JSON structure
    oim_doc = {
        "document": {
            "type": "XBRL-JSON",
            "version": "1.0",
            "reportingEntity": get_entity_id(model),
            "period": get_period(model),
        },
        "facts": {},
        "contexts": {},
        "units": {},
    }

    # Facts
    for fact in model.facts:
        concept = fact.concept.name
        if concept not in oim_doc["facts"]:
            oim_doc["facts"][concept] = []
        oim_doc["facts"][concept].append({
            "value": fact.value,
            "unit": str(fact.unit) if fact.unit else None,
            "contextRef": fact.contextID,
            "decimals": fact.decimals,
        })

    # Contexts
    for ctx_id, ctx in model.contexts.items():
        oim_doc["contexts"][ctx_id] = {
            "entity": str(ctx.entityIdentifier),
            "period": str(ctx.period),
        }

    model.close()
    return oim_doc

def oim_to_csv(oim_doc, output_csv):
    """Convert OIM JSON to CSV."""
    import csv
    with open(output_csv, 'w', newline='') as f:
        writer = csv.writer(f)
        writer.writerow(['concept', 'value', 'unit', 'context', 'period'])
        for concept, facts in oim_doc['facts'].items():
            for fact in facts:
                writer.writerow([
                    concept,
                    fact['value'],
                    fact.get('unit', ''),
                    fact.get('contextRef', ''),
                    oim_doc['contexts'].get(fact.get('contextRef', ''), {}).get('period', '')
                ])
```

---

## Inline XBRL (iXBRL) as Display Format

iXBRL embeds XBRL in XHTML — simultaneously human and machine readable.

```html
<!-- iXBRL: XBRL embedded in HTML -->
<html>
<body>
  <p>Revenue for 2024 was:
    <ix:nonFraction
      name="idx:Revenue"
      contextRef="current_period"
      unitRef="u-IDR"
      scale="6">
      94,781,000
    </ix:nonFraction>
    million IDR.
  </p>
</body>
</html>
```

### iXBRL vs OIM: When to Use

| Scenario | Best Format |
|---------|------------|
| Regulatory submission (IDX, ESEF) | XBRL XML or iXBRL |
| Public API for developers | xBRL-JSON |
| Spreadsheet analysis | xBRL-CSV |
| Data journalism / public disclosure | iXBRL |
| AI training data | xBRL-JSON |
| Graph database / semantic web | xBRL-RDF |

---

## Indonesia Format Support

| Format | Status | Notes |
|--------|--------|-------|
| Plain XBRL XML | ✅ Mandatory | IDX requires .xml format |
| iXBRL | ❌ Not required | EU mandatory; IDX not yet |
| xBRL-JSON | ❌ Not available | EDINET has API; IDX no API |
| xBRL-CSV | ❌ Not available | Future consideration |
| OIM | ❌ Not required | International standard; not mandated |

---

## Related

- [[XBRL-OIM-Future]] — OIM vision and roadmap
- [[Inline-XBRL]] — iXBRL format details
- [[XBRL-Pipeline-End-to-End]] — Format selection in pipeline
- [[XBRL-Data-Consumption]] — Consuming different formats
- [[Arelle-Database-Integration]] — Arelle OIM export

## Sources

- [xBRL-JSON Specification](https://www.xbrl.org/specification/xbrl-json/rec/2024-03-18/)
- [OIM Working Group](https://www.xbrl.org/the-standard/what/introducing-the-oim/)
- [Arelle OIM Plugin](https://arelle.readthedocs.io/en/latest/plugins/popular/save_loadable_oim.html)
