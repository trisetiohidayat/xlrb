---
title: Arelle — XBRL Open Source Platform
date: 2026-04-12
tags: [xbrl, open-source, tools, parser, validation]
sources: [xbrl-international-web]
links: [[XBRL]], [[Formula-Asersi-XBRL]], [[Inline-XBRL]], [[OIM]], [[ESEF]], [[Indonesia-Stock-Exchange-IDX]]
---

# Arelle — XBRL Open Source Platform

**Summary:** Arelle adalah free, open-source XBRL platform yang menyediakan desktop application dan Python API untuk parse, validate, dan analyze XBRL instance documents dan taxonomies. Digunakan oleh 50+ regulator, bank, dan perusahaan teknologi globally.

## Overview

**URL:** https://arelle.org/
**Documentation:** https://arelle.readthedocs.io/
**Since:** 2010
**License:** Open source (Apache 2.0)
**Users:** 50+ regulators, banks, technology companies globally

**Mission:** *"to standardize business reporting by facilitating the global adoption of XBRL"*

**Vision:** *"to be the free, open source platform that enables regulators, software providers, auditors and filers to build, validate and process structured data worldwide"*

---

## Strategic Themes

1. **Performance** — Improve speed of loading, validating, dan executing structured data regulations
2. **Specification Support** — Support all XBRL International specifications and structured data regulations
3. **Usability and Functionality** — Easy to implement via modern GUI dan API
4. **Global Community** — Active open source community of contributors

---

## Product Principles

- Open Source ✓
- Free ✓
- Global ✓
- Standards Compliant ✓
- Community Based ✓
- Easily Consumable ✓
- Performant ✓
- Extensible ✓

---

## Supported Specifications

Arelle adalah tool XBRL **paling lengkap** dalam hal specification coverage:

| Specification | Status |
|--------------|--------|
| XBRL 2.1 Base Specification | ✅ Full |
| XBRL Dimensions 1.0 | ✅ Full |
| XBRL Formula 1.0 | ✅ Full |
| Inline XBRL 1.0 / 1.1 | ✅ Full |
| Generic Linkbases | ✅ Full |
| Unit Types Registry | ✅ Full |
| Table Linkbase 1.0 | ✅ Full |
| OIM (Open Information Model) | ✅ Via plugin |
| XBRL Versioning Reports | ✅ Full |

---

## Supported Regulatory Frameworks

| Framework | Region | Status |
|-----------|--------|--------|
| SEC Edgar Filer Manual (EFM) | US | ✅ Full |
| IFRS Global Filing Manual | Global | ✅ Full |
| HMRC | UK | ✅ Full |
| CIPC | South Africa | ✅ Full |
| ESMA Filing Checks (ESEF) | EU | ✅ Full (ESEF plugin) |
| EBA/BIRD (European Banking) | EU | ✅ Full |
| IDX Taxonomy | Indonesia | ✅ Via general XBRL support |

---

## Installation

```bash
# Via pip
pip install arelle

# Download pre-built
# https://arelle.org/arelle/pub/

# Command line
python -m arelle --help
```

---

## Command Line Interface

```bash
# Validate an XBRL instance
arelleCmdLine --validate file.xbrl

# Load instance and show facts
arelleCmdLine --facts file.xbrl

# Convert to JSON (OIM)
arelleCmdLine --save --file file.xbrl --format JSON

# Load to database
arelleCmdLine --plugins xbrlDB --database "postgresql://localhost/xbrl" --load file.xbrl

# ESEF validation
arelleCmdLine --plugins ESEF --validate esef-report.xhtml
```

---

## Python API

```python
from arelle import ModelXbrl, CntlrCmdLine

# Load an XBRL instance
model_xbrl = ModelXbrl.load("instance.xml")

# Iterate through facts
for fact in model_xbrl.facts:
    print(f"Concept: {fact.concept.name}")
    print(f"Value: {fact.value}")
    print(f"Unit: {fact.unit}")
    print(f"Period: {fact.context.period}")
    print(f"Entity: {fact.entityIdentifier}")

# Get concepts
for concept in model_xbrl.concepts.values():
    print(concept.name, concept.type)

# Save as OIM JSON
model_xbrl.save("output.json")

# Save as CSV
model_xbrl.save("output.csv")

# Close
model_xbrl.close()
```

### Key Classes

| Class | Fungsi |
|-------|--------|
| `ModelXbrl` | Represents loaded XBRL instance/taxonomy |
| `CntlrCmdLine` | Command line controller |
| `CntlrWebMain` | Web service controller |
| `ModelConcept` | Represents taxonomy concept |
| `ModelFact` | Represents single fact in instance |
| `ModelContext` | Represents context (entity, period, dimensions) |
| `ModelUnit` | Represents unit (currency, measure) |

### Formula Validation API

```python
from arelle import ModelXbrl
from arelle.formula import FormulaEvaluator

model = ModelXbrl.load("instance.xml")

# Run formula assertions
results = FormulaEvaluator.run_assertions(model)

for result in results:
    print(f"Assertion: {result.id}")
    print(f"Status: {'PASS' if result.satisfied else 'FAIL'}")
    print(f"Message: {result.message}")
```

---

## Plugins

Arelle supports an extensible plugin architecture:

### Core Plugins

| Plugin | Purpose |
|--------|---------|
| **xbrlDB** | Load XBRL to PostgreSQL, MySQL, MS SQL, Oracle, Graph DB |
| **Versioning** | Compare two taxonomy versions |
| **Table Linkbase** | Render tables from table definitions |
| **Save Loadable OIM** | Save/load OIM JSON and CSV formats |

### Popular Plugins

| Plugin | Purpose | URL |
|--------|---------|-----|
| **ESEF** | European Single Electronic Format validation | https://arelle.readthedocs.io/en/latest/esef.html |
| **EDGAR** | SEC EDGAR filing processing | https://arelle.readthedocs.io/en/latest/plugins/popular/edgar.html |
| **iXBRL Viewer** | Inline XBRL document viewer | https://arelle.readthedocs.io/en/latest/plugins/popular/arelle_ixbrl_viewer.html |
| **Inline XBRL Document Set** | Multi-document iXBRL handling | https://arelle.readthedocs.io/en/latest/plugins/popular/inline_xbrl_document_set.html |
| **SEC Inline Transforms** | SEC-specific inline XBRL transforms | https://arelle.readthedocs.io/en/latest/plugins/popular/transforms_sec.html |
| **Fact Deduplication** | Deduplicate duplicate XBRL facts | https://arelle.readthedocs.io/en/latest/plugins/popular/ |
| **Taxonomy Package Manager** | Manage EBA taxonomy packages | Built-in |

### Installing Plugins

```bash
# Via command line
arelleCmdLine --plugin "ESEF|https://github.com/arelle/arelle-plugin-esef"

# Via plugin manager GUI
# File > Manage Plugins > Add from URL
```

---

## ESEF Plugin (European Single Electronic Format)

**Most important plugin for EU XBRL compliance.**

Validates against ESMA filing requirements:

- **Attachment requirements** — embedded documents must be properly linked
- **Document reference** — document reference must match filed document
- **Unrecognised content** — checks for unmarked XBRL content
- **Font embedding** — verifies required fonts are embedded
- **Image validation** — checks external image references

```bash
# ESEF validation
arelleCmdLine --plugins ESEF --validate esef-filing.xhtml

# ESEF with all checks
arelleCmdLine --plugins ESEF --arelle-validate-esef-full esef-filing.xhtml
```

---

## Database Integration (xbrlDB Plugin)

Supports multiple database backends:

| Database | Status | Notes |
|----------|--------|-------|
| PostgreSQL | ✅ Full | Recommended |
| MySQL | ✅ Full | |
| MS SQL Server | ✅ Full | 2011+ |
| Oracle | ✅ Full | 11g+ |
| Graph (Titan/Cassandra) | ✅ Via Rexter | |
| RDF (Turtle/XML) | ✅ | |
| JSON (files) | ✅ | |
| SQLite | ✅ | |

```bash
# Load to PostgreSQL
arelleCmdLine --plugins xbrlDB \
  --database "postgresql://user:pass@localhost:5432/xbrl_db" \
  --load filings/*.xbrl

# Load from RSS feed
arelleCmdLine --plugins xbrlDB \
  --database "postgresql://localhost/xbrl" \
  --rssFeed "https://www.sec.gov/cgi-bin/browse-edgar?action=getfeed"
```

---

## Web Service API

Deploy Arelle as a web service for programmatic XBRL processing:

```bash
# Start web service
arelleCmdLine --webserver port=8080

# Or with Google App Engine
# See: https://arelle.org/arelle/pub/
```

Endpoints:
- `/rest/` — XBRL processing REST API
- `/xbrl/` — XBRL filing endpoint

---

## Comparison with Other Tools

| Aspect | Arelle | Workiva | python-xbrl |
|--------|--------|---------|-------------|
| Cost | Free | Enterprise | Free |
| XBRL 2.1 | Full | Full | Parse only |
| Formula | Full | Full | No |
| Inline XBRL | Full | Full | No |
| Database | Yes | SaaS only | No |
| Commercial support | Community | Yes | Community |
| GUI | Yes (Qt) | Web app | No |
| Active development | Yes (2024+) | Yes | Limited |

---

## Related

- [[XBRL]] — Core concept
- [[Formula-Asersi-XBRL]] — Formula validation
- [[Inline-XBRL]] — Inline XBRL specification
- [[XBRL-OIM-Future]] — OIM support
- [[XBRL-Parsers-Tools]] — Tool ecosystem
- [[ESEF]] — European mandate

## Sources

- [Arelle Official](https://arelle.org/)
- [Arelle ReadTheDocs](https://arelle.readthedocs.io/)
- [Arelle GitHub](https://github.com/Arelle/Arelle)
- [Arelle Python API](https://arelle.readthedocs.io/en/latest/python_api/python_api.html)
