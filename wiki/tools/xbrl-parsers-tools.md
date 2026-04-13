---
title: XBRL Parsers & Tools
date: 2026-04-12
tags: [xbrl, tools, parser, arelle, python, validation, open-source]
sources: [xbrl-international-web]
links: [[XBRL]], [[Arelle]], [[Formula-Asersi-XBRL]], [[Inline-XBRL]], [[Indonesia-Stock-Exchange-IDX]], [[XBRL-International]], [[XBRL-Global-Taxonomy]]
---

# XBRL Parsers & Tools

**Summary:** Ekosistem tools XBRL meliputi open-source parsers (Arelle), commercial platforms (Workiva, CoreFiling), dan built-in viewers (IDX XBRL Viewer, EDINET Viewer, SEC IX Viewer). Arelle adalah tool open-source paling komprehensif dan banyak digunakan oleh 50+ regulator globally.

## Ecosystem Overview

```
XBRL Tools Landscape
├── Open Source
│   ├── Arelle (arelle.org) — THE open source XBRL platform
│   ├── XBRLAPI (xbrlapi.org) — Java-based XBRL API
│   └── python-xbrl (GitHub) — Python XBRL parser
├── Commercial
│   ├── Workiva — Enterprise XBRL platform (Wdesk)
│   ├── CoreFiling — XBRL tools + services
│   ├── Fujitsu — XBRL software
│   └── Toppan Merrill — XBRL solutions
├── Regulator-Built
│   ├── IDX XBRL Viewer — Indonesia
│   ├── EDINET Viewer — Japan
│   ├── SEC IX Viewer — US
│   └── ESMA ESEF tools — EU
└── Taxonomy Editors
    ├── XBRL Cloud Taxonomy Studio
    └── Toppan Merrill Taxonomy Authoring
```

---

## Arelle — Free Open Source XBRL Platform

**URL:** https://arelle.org/
**Documentation:** https://arelle.readthedocs.io/
**Since:** 2010
**Users:** 50+ regulators, banks, technology companies globally

### Key Capabilities

| Capability | Detail |
|-----------|--------|
| **XBRL Validation** | Full XBRL 2.1, Dimensions, Formula, Inline XBRL, Generic Linkbases |
| **Formula Validation** | Consistency assertions, existence assertions, value assertions |
| **Table Linkbase** | Table Linkbase 1.0 (Eurofiling forms) |
| **Taxonomy Packages** | EBA taxonomies, Oasis Catalogs |
| **Database Loading** | PostgreSQL, MySQL, MS SQL, Oracle, Graph (Titan/Cassandra) |
| **API** | Python API, Web Service API (bisa di-deploy di Google App Engine) |
| **Plugins** | ESEF, EDGAR, iXBRL Viewer, OIM, HMRC, CIPC |

### Python API

```python
from arelle import CntlrCmdLine

# Via command line
# arelleCmdLine --plugins /path/to/plugin --validate file.xbrl

# Via Python API
from arelle import ModelXbrl, CntlrLRW

# Load an XBRL instance
model_xbrl = ModelXbrl.load("path/to/instance.xml")

# Access facts
for fact in model_xbrl.facts:
    print(fact.concept.name, fact.value, fact.context.period)

# Save as OIM (JSON/CSV)
model_xbrl.save("output.json")  # OIM JSON format
```

### Arelle Plugins

| Plugin | Purpose |
|--------|---------|
| **ESEF** | European Single Electronic Format validation |
| **EDGAR** | SEC EDGAR filing processing |
| **iXBRL Viewer** | Inline XBRL document viewer |
| **Inline XBRL Document Set** | Multi-document iXBRL handling |
| **Save Loadable OIM** | OIM JSON/CSV export/import |
| **SEC Inline Transforms** | SEC-specific inline XBRL transforms |
| **Fact Deduplication** | Deduplicate XBRL facts |
| **Validation Plugins** | Custom validation rules |
| **Versioning** | Compare two taxonomy versions |

### Architecture

```
Arelle Architecture
├── GUI (Qt-based)       — Interactive desktop application
├── Command Line (CLI)   — Scriptable, no GUI
├── Web Service API      — HTTP API for integration
├── Python API           — Direct library import
└── Database Plugins     — Direct DB loading

Supported Specifications:
  ✓ XBRL 2.1 Base Specification
  ✓ XBRL Dimensions 1.0
  ✓ XBRL Formula 1.0
  ✓ Inline XBRL 1.0 / 1.1
  ✓ Generic Linkbases
  ✓ Unit Types Registry
  ✓ Table Linkbase 1.0
  ✓ OIM (Open Information Model)
```

---

## python-xbrl

**GitHub:** https://github.com

Python library untuk parsing XBRL instance documents. Lebih lightweight dari Arelle.

```python
from xbrl import XBRLParser

parser = XBRLParser()
xbrl_doc = parser.parse(open('instance.xml'))

for fact in xbrl_doc.facts:
    print(fact.name, fact.value)
```

### Capabilities vs Arelle

| Aspek | python-xbrl | Arelle |
|-------|------------|--------|
| **XBRL Instance** | Parse only | Full validation |
| **Formula** | No | Yes |
| **DTS loading** | Partial | Full |
| **Dependencies** | Lightweight | Heavier |
| **Maintenance** | Community | Active + funded |
| **Inline XBRL** | No | Yes |

---

## Workiva — Enterprise Commercial Platform

**URL:** https://www.workiva.com/
**Product:** Wdesk

Leading commercial XBRL platform:
- Cloud-based collaborative authoring
- Real-time validation
- Spreadsheet integration (like Excel live linking)
- Trusted by SEC filers
- One of XBRL International sustaining partners

### vs Arelle

| Aspek | Workiva | Arelle |
|-------|---------|--------|
| **Cost** | Enterprise (expensive) | Free & open source |
| **Support** | Commercial support | Community |
| **Features** | Full-featured SaaS | Open source core |
| **SEC filers** | Many use Workiva | Possible but harder |
| **Hosting** | Cloud (SaaS) | Self-hosted |

---

## IDX XBRL Viewer (Indonesia)

**URL:** https://idx.co.id/xbrl

Viewer web-based untuk XBRL filings perusahaan terdaftar di BEI:

- **Browse** XBRL filings by company
- **View** financial statements dalam format readable
- **Download** XBRL instance documents
- **Search** across filings

---

## EDINET Viewer (Japan)

**URL:** https://disclosure.edinet.go.jp/

Comprehensive web viewer:

- Filing search (by company, date, type)
- XBRL instance inspection
- Taxonomy navigation
- Ratio calculations
- Period comparison
- Export to Excel

---

## SEC IX Viewer (US)

**URL:** https://www.sec.gov/ixviewer/

Interactive viewer:

- Multi-year XBRL data
- Financial statement extraction
- Export to Excel
- XBRL JSON format
- Interactive charts

---

## ESMA ESEF Tools (EU)

**URL:** https://www.esma.europa.eu/

Official tools untuk ESEF filings:
- Filing validation checks
- Attachment requirements
- Reporting manual
- Compliance checking

Arelle ESEF plugin = reference implementation untuk banyak ESMA rules.

---

## Practical Tool Selection Guide

```
Use Case                          → Best Tool
─────────────────────────────────────────────────────
IDX XBRL parsing/validation       → Arelle (CLI or Python)
SEC XBRL analysis                 → SEC IX Viewer + Arelle
ESEF validation                   → Arelle ESEF plugin
EDINET XBRL parsing               → Arelle
Custom XBRL analysis (Python)     → Arelle Python API
Enterprise SEC filing             → Workiva
Lightweight XBRL parse only       → python-xbrl
Database integration              → Arelle xbrlDB plugin
Taxonomy comparison               → Arelle Versioning plugin
Inline XBRL viewing               → Arelle iXBRL Viewer
```

---

## Related

- [[XBRL]] — Core concept
- [[Formula-Asersi-XBRL]] — Formula validation
- [[Inline-XBRL]] — Inline XBRL
- [[Indonesia-Stock-Exchange-IDX]] — IDX context
- [[XBRL-OIM-Future]] — Future tools (JSON/CSV)
- [[Arelle]] — Tool entity page

## Sources

- [Arelle](https://arelle.org/) — Official website
- [Arelle ReadTheDocs](https://arelle.readthedocs.io/)
- [SEC IX Viewer](https://www.sec.gov/ixviewer/)
- [EDINET](https://disclosure.edinet.go.jp/)
- [ESEF Reporting Manual](https://www.esma.europa.eu/document/esef-reporting-manual)
