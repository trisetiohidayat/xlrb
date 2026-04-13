---
title: Odoo XBRL Integration
date: 2026-04-12
tags: [xbrl, odoo, erp, integration, accounting, automation]
sources: []
links: [[XBRL]], [[Indonesia-Stock-Exchange-IDX], [Arelle], [Formula-Asersi-XBRL], [PSAK-IFRS-Convergence]]
---

# Odoo XBRL Integration

**Summary:** Integrasi Odoo ERP dengan XBRL untuk pelaporan keuangan pasar modal Indonesia memungkinkan companies melakukan automasi penuh — dari accounting entries di Odoo hingga generate XBRL instance document yang siap submit ke IDX. Saat ini belum ada modul Odoo XBRL production-ready untuk IDX, tapi komponen-komponen sudah tersedia.

## Overview

| Aspek | Detail |
|-------|--------|
| **ERP** | Odoo (formerly OpenERP) |
| **XBRL Purpose** | Financial reporting untuk listed companies |
| **Target Market** | Indonesia (IDX Taxonomy) |
| **Complexity** | Medium-high (taxonomy mapping + instance generation) |

---

## Why Integrate Odoo with XBRL?

### Without Integration (Manual Process)

```
Current typical workflow:
1. Accountant entries di Odoo → accounting module
2. Generate financial statements (PDF/Excel)
3. Map accounts MANUALLY ke taxonomy tags
4. Use third-party XBRL tool untuk create instance
5. Validate dengan IDX formula asersi
6. Submit via IDXnet portal

Pain points:
- Manual mapping = error-prone
- Double work (Odoo + external XBRL tool)
- Taxonomy changes = re-mapping required
- No automated validation
```

### With Odoo XBRL Integration (Goal)

```
Automated workflow:
1. Accountant entries di Odoo → accounting module
2. Odoo automatically maps accounts → taxonomy concepts
3. Generate XBRL instance document directly from Odoo
4. Validate against IDX Formula Asersi (built-in)
5. Submit via IDXnet (built-in or API)
6. Done

Benefits:
- No manual mapping
- Single source of truth (Odoo data)
- Automated validation
- Faster filing
- Fewer errors
```

---

## Architecture Overview

```
Odoo XBRL Integration Architecture

┌─────────────────────────────────────────────────┐
│                    Odoo ERP                      │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────┐  │
│  │ Accounting  │  │  Reporting   │  │  Custom   │  │
│  │   Module    │  │   Module    │  │  Module   │  │
│  └──────┬──────┘  └──────┬──────┘  └────┬────┘  │
│         │                │                │       │
│  ┌──────┴────────────────┴────────────────┴────┐│
│  │           XBRL Mapper Engine                  ││
│  │  - Account → Concept mapping                    ││
│  │  - DEI metadata                                ││
│  │  - Context generation                         ││
│  │  - Unit generation                            ││
│  └──────────────────┬───────────────────────────┘│
│                      │                             │
│  ┌──────────────────┴───────────────────────────┐│
│  │        XBRL Instance Generator               ││
│  │  - XML generation (XBRL 2.1 compliant)        ││
│  │  - Formula asersi generation                 ││
│  │  - XHTML display file                         ││
│  └──────────────────┬───────────────────────────┘│
└─────────────────────┼───────────────────────────────┘
                      │
                      ▼
              ┌───────────────┐
              │  IDXnet       │
              │  Portal       │
              │  Submission   │
              └───────────────┘
```

---

## Key Components

### 1. Account-to-Concept Mapper

Maps Odoo accounts → XBRL taxonomy concepts:

```python
# Concept mapping table (simplified)
IDX_TAXONOMY_MAPPING = {
    # Assets
    "1.1.1.01": ("idx:CurrentAssets", "asset", "instant"),
    "1.1.1.02": ("idx:CashAndCashEquivalents", "cash", "instant"),
    "1.2.1.01": ("idx:NonCurrentAssets", "asset", "instant"),
    "1.2.1.02": ("idx:PropertyPlantAndEquipment", "ppe", "instant"),
    # Liabilities
    "2.1.1.01": ("idx:CurrentLiabilities", "liability", "instant"),
    "2.2.1.01": ("idx:NonCurrentLiabilities", "liability", "instant"),
    # Equity
    "3.1.1.01": ("idx:Equity", "equity", "instant"),
    # Income
    "4.1.1.01": ("idx:Revenue", "income", "duration"),
    "4.2.1.01": ("idx:CostOfRevenue", "expense", "duration"),
    # Expenses
    "5.1.1.01": ("idx:OperatingExpenses", "expense", "duration"),
    "5.2.1.01": ("idx:IncomeTaxExpense", "expense", "duration"),
}
```

### 2. DEI Generator

Document Entity Information for IDX:

```python
DEI_FIELDS = {
    "EntityCentralIndexKey": " emiten_code",  # e.g., "BBCA"
    "EntityRegistrantName": "Bank Central Asia Tbk",
    "DocumentType": "AnnualReport",  # AnnualReport | QuarterlyReport
    "AccountingPeriodEndDate": "2024-12-31",
    "CurrencyCode": "IDR",
    "SubmissionPresentationProgress": "FI",
    "ConsolidatedIndicator": True,  # Consolidated or Non-consolidated
}
```

### 3. Context Builder

Generates XBRL contexts:

```python
def build_context(entity_id, period, dimensions=None):
    return f"""
    <xbrli:context id="ctx-{period}">
      <xbrli:entity>
        <xbrli:identifier scheme="https://idx.co.id">{entity_id}</xbrli:identifier>
        {dimensions or ''}
      </xbrli:entity>
      <xbrli:period>
        <xbrli:instant>{period}</xbrli:instant>
      </xbrli:period>
    </xbrli:context>
    """
```

### 4. Formula Asersi Linkbase Generator

Creates formula assertions based on IDX Taxonomy 2020 asersi:

```python
ASERSI_RULES = [
    {
        "id": "asr-total-assets",
        "description": "Total Assets = Current + Non-Current Assets",
        "concept": "idx:Assets",
        "sum_of": ["idx:CurrentAssets", "idx:NonCurrentAssets"],
    },
    {
        "id": "asr-total-liabilities",
        "description": "Total Liabilities = Current + Non-Current",
        "concept": "idx:Liabilities",
        "sum_of": ["idx:CurrentLiabilities", "idx:NonCurrentLiabilities"],
    },
    {
        "id": "asr-balance-sheet",
        "description": "Assets = Liabilities + Equity",
        "concepts": ["idx:Assets", "idx:Liabilities", "idx:Equity"],
    },
]
```

---

## Existing Odoo XBRL Modules

### Available Modules

| Module | Author | Scope | Status |
|--------|--------|-------|--------|
| **l10n_id_xbrl** | Community/Private | IDX-specific | Unknown/Private |
| **report_xbrl** | OCA | Generic XBRL | Basic/generic |
| **l10n_xbrl** | Community | Multi-country | Limited |

### OCA report_xbrl (Open Charpentier Association)

Odoo Community Association has a generic XBRL report module:

```bash
# Install
odoo-bin -u report_xbrl -d my_database

# Usage
# Generate XBRL from Odoo report
```

**Limitations:**
- Generic, not IDX-specific
- No IDX Taxonomy mapping
- No Formula Asersi
- No IDXnet integration

### Custom Development Required

For IDX Taxonomy 2020, custom development needed:
1. **IDX Taxonomy 2020 parser** — Parse taxonomy files, extract concepts
2. **Account mapper** — Map Odoo chart of accounts → IDX concepts
3. **XBRL instance generator** — Generate valid XBRL XML
4. **Formula asersi validator** — Validate using IDX rules
5. **IDXnet submitter** — Integrate with IDXnet portal

---

## Technical Challenges

### 1. Chart of Accounts Alignment

Odoo default chart of accounts ≠ IDX taxonomy accounts.

```
Challenge: Odoo's Indonesian chart (based on PSAK)
may not align 1:1 with IDX taxonomy concepts.

Solution: Build custom mapping table per company.
May need multiple Odoo accounts → single XBRL concept.
```

### 2. CALK Disclosure Mapping

IDX Taxonomy 2020 has 29 CALK accounts — these are **note disclosures**:

```
Example CALK mapping:
Odoo Note: "Piutang Usaha - related parties"
IDX Concept: "idx:TradeReceivablesRelatedParties"
XBRL Context: same period/entity
```

### 3. Period Type (Instant vs Duration)

```
Instant (balance sheet): Assets, Liabilities, Equity
  → Odoo: Trial Balance at specific date

Duration (income/expense): Revenue, Expenses
  → Odoo: P&L for the period
```

Odoo must distinguish these for context generation.

### 4. Consolidation vs Separate

Listed companies often have multiple Odoo databases:
- Parent company
- Subsidiaries (separate DBs)

XBRL requires consolidated + separate reports.

### 5. Currency and Units

```
IDX: IDR (Indonesian Rupiah)
May need:
- Scale: reported in millions (scale="6")
- Decimals: -3 (thousands) or -6 (millions)
```

### 6. Formula Asersi Compatibility

IDX Formula Asersi must be embedded dalam XBRL instance.
Odoo must generate formula linkbase that passes IDX validation.

---

## Development Roadmap

### Phase 1: Taxonomy Parser
```
1. Parse IDX Taxonomy 2020 ZIP
2. Extract all concepts, labels, calculations
3. Build concept database
4. Build concept browser/search
```

### Phase 2: Account Mapper
```
1. Import company's Odoo chart of accounts
2. Map each account → IDX concept(s)
3. Validate mapping completeness
4. Allow manual override
```

### Phase 3: XBRL Generator
```
1. Generate context elements
2. Generate unit elements
3. Map facts from Odoo → XBRL elements
4. Generate valid XBRL instance
5. Generate formula linkbase
```

### Phase 4: Validation
```
1. Integrate Arelle for validation
2. Run IDX Formula Asersi
3. Check calculation balance
4. Generate validation report
5. Highlight errors
```

### Phase 5: Submission
```
1. Generate XHTML display file
2. Package XBRL + XHTML
3. Submit via IDXnet
4. Receive validation response
```

---

## Using Arelle for Validation

Even without full Odoo integration, Arelle can be used:

```python
from arelle import ModelXbrl, CntlrCmdLine

# Validate generated XBRL
model = ModelXbrl.load("generated_instance.xml")

# Check formula assertions
# (requires formula linkbase)

# Export facts to JSON for inspection
for fact in model.facts:
    print(fact.concept.name, fact.value)

# Close
model.close()
```

---

## Related

- [[XBRL]] — Core concept
- [[Indonesia-Stock-Exchange-IDX]] — IDX context
- [[IDX-Taxonomy-2020]] — Taxonomy to map to
- [[Formula-Asersi-XBRL]] — Formula validation
- [[Arelle]] — Validation tool
- [[PSAK-IFRS-Convergence]] — Accounting standards alignment

## Sources

- [Odoo Apps](https://apps.odoo.com/) — XBRL-related apps
- [OCA GitHub](https://github.com/OCA/reporting-engine) — report_xbrl module
- [IDX Taxonomy 2020](https://idx.co.id/) — Taxonomy download
