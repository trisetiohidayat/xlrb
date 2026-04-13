---
title: XBRL Pipeline End-to-End — Architecture & Flow
date: 2026-04-12
tags: [xbrl, pipeline, architecture, end-to-end, odoo, idxnet, development, integration]
sources: [idx-xbrl-perusahaan-tercatat, xbrl-international-web, idx-taxonomy-2020]
links: [[XBRL]], [[Indonesia-Stock-Exchange-IDX]], [[IDXnet]], [[Odoo-XBRL-Integration]], [[Formula-Asersi-XBRL]], [[XBRL-Taxonomy-Versioning]]
---

# XBRL Pipeline End-to-End — Architecture & Flow

**Summary:** Pipeline XBRL dari accounting data (Odoo ERP) hingga data dikonsumsi oleh investor, regulator, dan analis — mencakup 6 tahap kritis: Data → Mapping → Instance Generation → Validation → Submission → Consumption. Setiap tahap memiliki technical requirements spesifik dan failure points yang harus ditangani.

---

## Pipeline Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    XBRL END-TO-END PIPELINE                              │
│                                                                         │
│  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌──────────┐   ┌─────────┐│
│  │ DATA    │──▶│ MAPPING │──▶│ INSTANCE│──▶│VALIDATION│──▶│SUBMISSION││
│  │ SOURCE  │   │         │   │GENERATOR│   │          │   │          ││
│  └─────────┘   └─────────┘   └─────────┘   └──────────┘   └────┬─────┘│
│       │                                                  │         │
│  ┌────┴────┐   ┌─────────┐   ┌─────────┐   ┌──────────┐   │    ┌────▼────┐│
│  │ Odoo ERP │   │ IDX     │   │ XBRL 2.1│   │ Formula  │   │    │ IDXnet  ││
│  │ GL/Modules│  │Taxonomy2020│ │ Schema  │   │ Asersi   │   │    │ Portal  ││
│  └─────────┘   └─────────┘   └─────────┘   └──────────┘   │    └─────────┘│
│                                                          │              │
│                                                   ┌──────▼──────────────┴─────┐
│                                                   │   CONSUMPTION              │
│                                                   │  ┌────────┐ ┌──────────┐  │
│                                                   │  │ Investor│ │Analyst  │  │
│                                                   │  └────────┘ └──────────┘  │
│                                                   │  ┌────────┐ ┌──────────┐  │
│                                                   │  │Regulator│ │ Fintech │  │
│                                                   │  └────────┘ └──────────┘  │
│                                                   └──────────────────────────┘│
└─────────────────────────────────────────────────────────────────────────┘
```

---

## Stage 1: Data Source

### Odoo ERP as Source

Accounting data resides in Odoo modules:

| Module | Data for XBRL |
|--------|--------------|
| `account` | Chart of accounts, GL entries, trial balance |
| `account_asset` | Fixed asset schedules (CALK) |
| `account_move` | Journal entries, financial statements |
| `res_partner` | Entity info (for DEI) |
| `res_company` | Company details for DEI |

### Key Odoo Models

```python
# Trial balance extraction
trial_balance = env['account.account'].read_group(
    domain=[('company_id', '=', company_id)],
    fields=['balance'],
    groupby=['code_prefix']
)

# Financial statements
pnl = env['account.move'].create_financial_report(
    report_type='pnl',
    date_from='2024-01-01',
    date_to='2024-12-31'
)

balance_sheet = env['account.move'].create_financial_report(
    report_type='balance_sheet',
    date_to='2024-12-31'
)
```

### Data Extraction Points

```
Odoo Database
    │
    ├── account.account          → All accounts + balances
    ├── account_move_line        → Transaction detail
    ├── account_financial_report → P&L, Balance Sheet
    ├── account_asset            → Fixed assets (CALK)
    └── res_partner             → Related party disclosures
```

---

## Stage 2: Taxonomy Mapping

### Account-to-Concept Mapping Table

The critical bridge between Odoo accounts and XBRL taxonomy concepts:

```python
IDX_TAXONOMY_MAPPING = {
    # Balance Sheet - Assets
    "1-10000": ("idx:Assets", "asset", "instant"),
    "1-11000": ("idx:CurrentAssets", "current_asset", "instant"),
    "1-11100": ("idx:CashAndCashEquivalents", "cash", "instant"),
    "1-11200": ("idx:TradeReceivables", "receivable", "instant"),
    "1-11300": ("idx:OtherCurrentAssets", "other_current", "instant"),
    "1-12000": ("idx:NonCurrentAssets", "non_current_asset", "instant"),
    "1-12100": ("idx:PropertyPlantAndEquipment", "ppe", "instant"),
    "1-12200": ("idx:IntangibleAssets", "intangible", "instant"),

    # Balance Sheet - Liabilities
    "2-10000": ("idx:Liabilities", "liability", "instant"),
    "2-11000": ("idx:CurrentLiabilities", "current_liability", "instant"),
    "2-12000": ("idx:NonCurrentLiabilities", "non_current_liability", "instant"),

    # Balance Sheet - Equity
    "3-10000": ("idx:Equity", "equity", "instant"),
    "3-11000": ("idx:IssuedCapital", "equity", "instant"),
    "3-12000": ("idx:RetainedEarnings", "retained_earnings", "instant"),

    # P&L - Income
    "4-10000": ("idx:Revenue", "income", "duration"),
    "4-11000": ("idx:CostOfRevenue", "expense", "duration"),
    "4-12000": ("idx:GrossProfit", "income", "duration"),
    "4-13000": ("idx:OperatingExpenses", "expense", "duration"),
    "4-14000": ("idx:ProfitBeforeTax", "income", "duration"),
    "4-15000": ("idx:IncomeTaxExpense", "expense", "duration"),
    "4-16000": ("idx:ProfitForTheYear", "income", "duration"),

    # Earnings Per Share
    "4-90000": ("idx:BasicEarningsPerShare", "per_share", "duration"),
}

# Period type mapping
PERIOD_TYPES = {
    "instant": ["1", "2", "3"],      # Assets, Liabilities, Equity
    "duration": ["4", "5", "6", "9"], # Income, Expenses
}
```

### Mapping Quality Issues

| Issue | Impact | Detection |
|-------|--------|-----------|
| 1:many mapping | Single Odoo account → multiple XBRL concepts | Manual review |
| Cross-period calculation | YTD vs QTD values | Context period check |
| Null/zero facts | Concept tagged but no value | Formula asersi |
| Duplicate tagging | Same fact tagged twice | Arelle deduplication |

---

## Stage 3: Instance Document Generation

### The 7 Components

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!-- 1. xbrli:xbrl root with namespace declarations -->
<xbrli:xbrl
  xmlns:xbrli="http://www.xbrl.org/2003/instance"
  xmlns:link="http://www.xbrl.org/2003/linkbase"
  xmlns:idx="http://www.idx.co.id/taxonomy/2020-04-01"
  xmlns:iso4217="http://www.xbrl.org/2003/iso4217">

  <!-- 2. schemaRef - links to taxonomy -->
  <link:schemaRef
    xlink:href="idx-2020-04-01.xsd"
    xlink:type="simple"/>

  <!-- 3. linkbaseRef - calculation, definition, label linkbases -->
  <link:linkbaseRef xlink:type="simple"
    xlink:href="idx-calculation-2020.xml"/>
  <link:linkbaseRef xlink:type="simple"
    xlink:href="idx-definition-2020.xml"/>

  <!-- 4. ctx:context - entity + period definitions -->
  <xbrli:context id="ctx-2024-current">
    <xbrli:entity>
      <xbrli:identifier scheme="https://idx.co.id">0E1TC00000TBC000</xbrli:identifier>
    </xbrli:entity>
    <xbrli:period>
      <xbrli:instant>2024-12-31</xbrli:instant>
    </xbrli:period>
  </xbrli:context>

  <!-- 5. xbrli:unit - currency definition -->
  <xbrli:unit id="u-IDR">
    <xbrli:measure>iso4217:IDR</xbrli:measure>
  </xbrli:unit>

  <!-- 6. xbrli:unit - scale (millions) -->
  <xbrli:unit id="u-IDR-millions">
    <xbrli:divide>
      <xbrli:measure>iso4217:IDR</xbrli:measure>
      <xbrli:measure>iso4217:XXX</xbrli:measure>  <!-- multiplied by 1,000,000 -->
    </xbrli:divide>
  </xbrli:unit>

  <!-- 7. idx:fact - the actual data values -->
  <idx:Assets contextRef="ctx-2024-current"
    unitRef="u-IDR-millions" decimals="-3">12500000</idx:Assets>
  <idx:Liabilities contextRef="ctx-2024-current"
    unitRef="u-IDR-millions" decimals="-3">7500000</idx:Liabilities>
  <idx:Equity contextRef="ctx-2024-current"
    unitRef="u-IDR-millions" decimals="-3">5000000</idx:Equity>

</xbrli:xbrl>
```

### DEI (Document Entity Information) Requirements

```xml
<!-- DEI block - mandatory for IDX submission -->
<idx:EntityCentralIndexKey scheme="https://idx.co.id">BBCA</idx:EntityCentralIndexKey>
<idx:EntityRegistrantName>Bank Central Asia Tbk</idx:EntityRegistrantName>
<idx:DocumentType>AnnualReport</idx:DocumentType>
<idx:AccountingPeriodEndDate>2024-12-31</idx:AccountingPeriodEndDate>
<idx:CurrencyCode>IDR</idx:CurrencyCode>
<idx:ConsolidatedIndicator>true</idx:ConsolidatedIndicator>
<idx:SubmissionPresentationProgress>FI</idx:SubmissionPresentationProgress>
```

---

## Stage 4: Validation

### Validation Layers

```
Layer 1: XBRL 2.1 Specification (mandatory)
├── Well-formed XML
├── Valid schema refs
├── Required contexts/units present
└── No orphaned facts

Layer 2: Formula Validation (IDX Asersi)
├── Balance sheet check: Assets = Liabilities + Equity
├── Calculation check: Subtotals = sum of items
├── Context check: Entity + Period consistency
└── Unit check: All numeric facts have unitRef

Layer 3: Business Rule Validation
├── Reasonableness: Revenue > 0, Equity > 0
├── Period-over-period: Revenue not wildly different from prior year
└── Dimensional: All dimensions valid
```

### Arelle Validation Command

```bash
# Full IDX validation pipeline
arelleCmdLine \
  --file PT-Test-Tbk-2024-instance.xml \
  --taxonomy idx-taxonomy-2020.zip \
  --validate \
  --formula \
  --formulaAsserTable \
  --output validation-report.xml

# Validate with ESEF rules (if iXBRL)
arelleCmdLine \
  --file annual-report.xhtml \
  --plugin "ESEF|validate" \
  --output esef-report.xml
```

---

## Stage 5: IDXnet Submission

### Submission Flow

```
Generated XBRL Instance
        │
        ▼
  Pre-flight Check
  (Arelle validation)
        │
        ▼ Pass
  Package XBRL + XHTML
  (zip archive)
        │
        ▼
  IDXnet Login
  (emiten credentials)
        │
        ▼
  Upload Package
  via IDXnet Portal
  or API (if available)
        │
        ▼
  BEI System Validation
  (server-side checks)
        │
        ├─ PASS → Receipt confirmation
        └─ FAIL → Error report → Fix → Resubmit
```

### Submission Package Contents

```
PT-Test-Tbk-2024.zip
├── instance.xml              # Main XBRL instance
├── idx-2020-04-01.xsd       # Taxonomy schema (or ref)
├── idx-calculation-2020.xml  # Calculation linkbase
├── idx-definition-2020.xml   # Definition linkbase
├── idx-label-2020.xml        # Label linkbase
├── idx-presentation-2020.xml # Presentation linkbase
├── formula-assertions.xml    # Formula asersi (if embedded)
└── report.xhtml              # XHTML display file
```

### XHTML Display File Requirements

```html
<!-- Minimum XHTML for IDX submission -->
<?xml version="1.0" encoding="UTF-8"?>
<html xmlns="http://www.w3.org/1999/xhtml"
      xmlns:xbrli="http://www.xbrl.org/2003/instance"
      xmlns:idx="http://www.idx.co.id/taxonomy/2020-04-01">
<head>
  <title>PT Test Tbk - Annual Report 2024</title>
</head>
<body>
  <!-- Financial statements rendered from XBRL facts -->
  <table>
    <tr><th>Assets</th>
        <td xbrli:nonFraction contextRef="ctx-2024-current"
            unitRef="u-IDR-millions" decimals="-3">12,500,000</td></tr>
  </table>
</body>
</html>
```

---

## Stage 6: Consumption & Distribution

### How Third Parties Access XBRL Data

| Consumer | Access Method | Use Case |
|---------|--------------|----------|
| **Investor Retail** | IDX XBRL Viewer (web) | Browse company filings |
| **Analyst** | Download ZIP from IDXnet | Quantitative analysis |
| **Fintech/App** | IDX XBRL Viewer (embed) | Portfolio trackers |
| **Regulator (OJK)** | Direct access to BEI system | Supervisory review |
| **Academic** | XBRL API (future) | Research datasets |
| **Media** | XBRL Viewer | Data journalism |

### EDINET API (Reference — IDX has no equivalent)

Japan's EDINET provides public API for XBRL consumption — a model IDX should follow:

```python
# EDINET API - public, free access
# GET /api/v2/documents.json?date=2024-12-31&type=2

import requests

response = requests.get(
    "https://disclosure.edinet.go.jp/api/v2/documents.json",
    params={
        "date": "2024-12-31",
        "type": 2,  # XBRL instances
        "Subscription-Key": API_KEY
    }
)
documents = response.json()["results"]

# Download XBRL for a specific document
for doc in documents:
    if doc["secCode"] == "1234":
        xbrl_url = doc["xbrlFile"]
        # Download and parse
```

**Gap: Indonesia has no public XBRL API.** All consumption requires manual download from IDX XBRL Viewer. This limits fintech innovation and academic research.

---

## Failure Points & Solutions

| Stage | Common Failure | Solution |
|-------|---------------|----------|
| Mapping | Wrong concept selected | Taxonomy browser + validation |
| Context | Wrong period type (instant vs duration) | Auto-detect from account type |
| Unit | Missing scale/precision | Standardize unit table per filing type |
| DEI | Wrong entity ID | Validate against IDX company list |
| Validation | Formula asersi failures | Arelle pre-check before submission |
| IDXnet | Portal unavailable | Retry + contact BEI support |
| Package | Invalid ZIP structure | Use Arelle packaging tool |

---

## Related

- [[XBRL]] — Core concept
- [[Odoo-XBRL-Integration]] — Odoo ERP integration
- [[IDXnet]] — Submission portal
- [[Indonesia-Stock-Exchange-IDX]] — BEI entity
- [[Formula-Asersi-XBRL]] — IDX validation rules
- [[Arelle-Python-API-Tutorial]] — Validation automation
- [[Arelle-CLI-Workflow]] — Validation commands

## Sources

- [IDX XBRL](https://idx.co.id/xbrl)
- [IDX Taxonomy 2020](https://idx.co.id/xbrl/taxonomy)
- [XBRL International](https://www.xbrl.org/)
