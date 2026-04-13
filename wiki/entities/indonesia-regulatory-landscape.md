---
title: XBRL Indonesia Regulatory Landscape — OJK, DJP, PSAK, and BAPEPAM
date: 2026-04-13
tags: [indonesia, regulatory, OJK, DJP, PSAK, XBRL, pasar-modal, pajak, standar-akuntansi]
sources: [idx-xbrl-perusahaan-tercatat, idx-peraturan-bei-2026]
links: [[Indonesia-Stock-Exchange-IDX]], [[XBRL]], [[XBRL-Pipeline-End-to-End]], [[XBRL-IDXnet-Submission]]
---

# XBRL Indonesia Regulatory Landscape — OJK, DJP, PSAK, and BAPEPAM

**Summary:** Ekosistem XBRL Indonesia tidak hanya melibatkan BEI — ada 4+ institusi regulatory yang terlibat: OJK (pengawasan pasar modal), DJP (pajak), PSAK/IAI (standar akuntansi), dan BAPEPAM (sekarang terintegrasi ke OJK). Masing-masing punya peran berbeda: BEI mengatur XBRL submission, OJK mengawasi compliance, DJP butuh XBRL untuk perpajakan, dan PSAK menentukan konsep akuntansi yang mendasari taxonomy. Tax gap analysis menunjukkan Indonesia belum memanfaatkan XBRL secara optimal untuk multi-regulator integration.

---

## Institutional Map

```
INDONESIA REGULATORY ECOSYSTEM FOR XBRL
│
├── 🏛️ OJK (Otoritas Jasa Keuangan)
│   ├── Formerly: BAPEPAM-LK (2001-2011)
│   ├── Role: Market conduct authority (capital markets)
│   └── XBRL: Receives XBRL data from BEI, oversees compliance
│
├── 📋 BEI (Bursa Efek Indonesia)
│   ├── Role: Stock exchange, self-regulatory organization
│   └── XBRL: Taxonomy developer, submission portal, validator
│
├── 🏦 DJP (Direktorat Jenderal Pajak)
│   ├── Role: Tax authority (Ministry of Finance)
│   └── XBRL: Potential user (XBRL untuk SPT Tahunan?)
│
├── 📊 PSAK / IAI (Pernyataan Standar Akuntansi Keuangan)
│   ├── Role: Accounting standards body
│   └── XBRL: Taxonomies based on PSAK (IDX Taxonomy 2020)
│
├── 🏛️ BKF (Badan Kebijakan Fiskal) — Kemenkeu
│   └── XBRL: Potential fiscal data standardization
│
└── 🔍 LPS (Lembaga Penjamin Simpanan)
    └── XBRL: Potential for bank XBRL reporting
```

---

## OJK — Otoritas Jasa Keuangan

### Overview

| Aspek | Detail |
|-------|--------|
| **Founded** | 22 December 2011 (post-BAPEPAM merger) |
| **Law** | UU No. 21 Tahun 2011 |
| **Mandate** | Regulasi dan pengawasan seluruh sektor jasa keuangan |
| **Chairman** | Berikut berdasarkan kursi (as of 2024) |
| **Website** | www.ojk.go.id |

### Before OJK: BAPEPAM-LK

```
BAPEPAM TIMELINE:
│
├── 1991 — BAPEPAM established under Minister of Finance
├── 2001 — BAPEPAM reorganized (BAPEPAM dan LK)
├── 2011 — Dissolved, functions split:
│   ├── BAPEPAM → OJK (capital markets)
│   └── Sekretariat kabinet → other ministries
└── 2011 — OJ K formally established
```

### OJ K's Role in XBRL

OJK tidak secara langsung mengelola XBRL tapi memiliki peran penting:

```
OJK XBRL INVOLVEMENT:
│
├── 1. Regulatory Oversight
│   └── Otorisasi BEI sebagai SRO (Self-Regulatory Organization)
│       yang mengelola XBRL untuk perusahaan terbuka
│
├── 2. Enforcement
│   └── OJK can impose sanctions on companies that fail XBRL compliance
│       - Administrative sanctions (warning, fine)
│       - Trading suspension
│       - Delisting recommendation
│
├── 3. XBRL Data Access
│   └── OJK receives XBRL filings from BEI for market monitoring
│       - Financial health of listed companies
│       - Cross-company analysis
│       - Systemic risk monitoring
│
└── 4. Future XBRL Regulation
    └── Potential expansion of XBRL to:
        - Mutual funds (reksa dana) XBRL
        - Pension funds
        - Insurance companies
```

### Key OJK Regulations for XBRL

| Regulation | Scope | XBRL Relevance |
|------------|-------|---------------|
| **SEOJK 16/2025** | Sustainability reporting (ESG) | Future XBRL ESG taxonomy |
| **POJK 30/2023** | Financial statement disclosure | XBRL as format option |
| **POJK 38/2022** | Annual report content | XBRL for financial statements |
| **UU 8/1995** | Capital markets law (BAPEPAM era) | Foundation for XBRL obligation |

### XBRL Enforcement by OJK

```
OJK XBRL COMPLIANCE ENFORCEMENT:
│
├── Trigger for Investigation:
│   ├── Complaint from investor
│   ├── Market anomaly (suspicious financials)
│   ├── Delayed XBRL filing (> deadline)
│   └── Referenced by BEI (notasi khusus)
│
├── Investigation Process:
│   1. BEI flags XBRL compliance issue
│   2. BEI reports to OJK
│   3. OJK requests clarification from company
│   4. Company must respond within 10 business days
│   5. OJK determines if sanction warranted
│
└── Available Sanctions:
    ├──Administrative fine (Rp 500jt - 5 M)
    ├──Public warning
    ├──Trading suspension
    ├──Special examination (pemeriksaan khusus)
    └──Recommendation for delisting to BEI
```

---

## DJP — Direktorat Jenderal Pajak

### Overview

| Aspek | Detail |
|-------|--------|
| **Ministry** | Kementerian Keuangan RI |
| **Role** | Eksekutif pajak (income tax, VAT, excise) |
| **Annual Report** | SPT Tahunan (Annual Tax Return) |
| **e-Filing** | DJP Online (djponline.pajak.go.id) |

### DJP XBRL Potential

XBRL untuk DJP masih **tidak dipakai secara aktif** meskipun potensi besar:

```
DJP XBRL OPPORTUNITY:
│
├── Current State (2026):
│   ├── No mandatory XBRL for tax filings
│   ├── SPT Tahunan submitted via DJP Online (text-based)
│   ├── Excel upload for detailed schedules
│   └── No structured data exchange with XBRL
│
├── Why XBRL Would Help DJP:
│   ├── Automated cross-checking (avoid manual reconciliation)
│   ├── Faster tax audit selection (flag anomalies)
│   ├── Cross-company benchmarking
│   ├── Integration with XBRL dari BEI (satu source of truth)
│   └── Reduced tax gap (identify underreporting)
│
├── Potential XBRL Taxonomy for DJP:
│   ├── Based on SPT Tahunan structure
│   ├── Taxable income computation
│   ├── Fixed assets (depreciation schedules)
│   ├── Withholding tax details
│   └── Transfer pricing documentation
│
└── International Reference:
    ├── OECD is exploring XBRL for tax (BEPS project)
    └── Singapore IRAS uses structured data formats
```

### DJP-BEI XBRL Integration Gap

```
DJP-BEI XBRL INTEGRATION GAP:
│
├── The Opportunity:
│   ├── Company submits XBRL to BEI (with financial data)
│   ├── Same data should flow to DJP (for tax calculation)
│   └── No double reporting (efficiency for companies)
│
├── The Gap:
│   ├── No automatic data sharing BEI → DJP
│   ├── DJP uses different format (DJP Online, not XBRL)
│   ├── Different concepts/mappings (PSAK vs Tax Code)
│   └── Privacy concerns (tax data vs market data)
│
├── Required Infrastructure:
│   ├── Inter-ministerial data sharing agreement (OJK/BEI/DJP)
│   ├── Tax concept taxonomy (mapped to PSAK)
│   ├── Secure API for data transfer
│   └── Privacy-preserving aggregation
│
└── Indonesia's Position:
    └── Behind: Singapore IRAS already has API-based structured reporting
```

---

## PSAK / IAI — Standar Akuntansi

### Overview

| Aspek | Detail |
|-------|--------|
| **Full Name** | Pernyataan Standar Akuntansi Keuangan |
| **Organization** | Ikatan Akuntan Indonesia (IAI) |
| **Foundation** | 1998 (after Asian Financial Crisis) |
| **Latest Convergence** | IFRS convergence ongoing (2020s) |

### PSAK and XBRL Taxonomy

PSAK adalah **basis konseptual** untuk IDX Taxonomy 2020:

```
PSAK → XBRL TAXONOMY MAPPING:
│
├── How it works:
│   ├── PSAK sets accounting rules (what, how to measure)
│   ├── IDX creates XBRL taxonomy (standardized tags for PSAK concepts)
│   └── Companies tag financial data using XBRL concepts (which follow PSAK)
│
├── Key PSAK → IDX Taxonomy mappings:
│   ├── PSAK 1 (Presentation of Financial Statements) → DEI linkbase
│   ├── PSAK 2 (Cash Flow Statements) → CF linkbase
│   ├── PSAK 3 (Accounting Policies) → CALK notes
│   ├── PSAK 16 (Fixed Assets) → Property, Plant & Equipment concepts
│   ├── PSAK 26 (Borrowing Costs) → Interest expense concepts
│   ├── PSAK 68 (Fair Value Measurement) → Fair value hierarchy concepts
│   └── PSAK 71/73/74 (IFRS 9/16/17 convergence) → Financial instruments, leases, insurance
│
└── PSAK Updates Impact on XBRL:
    When PSAK changes → IDX Taxonomy must be updated
    Example: PSAK 71 adoption (2020) → new financial instruments taxonomy
```

### PSAK Timeline (IFRS Convergence)

```
PSAK IFRS CONVERGENCE TIMELINE:
│
├── 2008 — First convergence program launched (PSAK 2009)
├── 2012 — Significant PSAK alignment with IFRS (PSAK 2012)
├── 2015 — PSAK 71 (Financial Instruments) issued
├── 2018 — PSAK 72 (Revenue) issued
├── 2019 — PSAK 73 (Leases) issued
├── 2020 — IDX Taxonomy 2020 (reflects PSAK convergence)
│   └── Major revision to reflect PSAK 71/72/73
├── 2021-2023 — Continued IFRS convergence
└── 2025+ — Further alignment with IFRS 17 (Insurance) and IASB updates
```

### PSAK 71 Impact on XBRL (Example)

```python
"""
PSAK 71 (Financial Instruments) mapping to XBRL concepts.
Companies must classify financial assets/liabilities per PSAK 71.
"""
PSAK71_TO_XBRL_MAPPING = {
    # Financial Assets Classification
    'amortized_cost': {
        'psak71_test': 'SPPI test + business model test (hold to collect)',
        'xbrl_concepts': ['FinancialAssetsAtAmortizedCost', 'CashAndCashEquivalents'],
        'measurement': 'Amortized Cost',
        'impairment': 'Expected Credit Loss (ECL)',
    },
    'fair_value_through_oci': {
        'psak71_test': 'SPPI test + business model test (hold to collect + sell)',
        'xbrl_concepts': ['FinancialAssetsAtFairValueThroughOtherComprehensiveIncome'],
        'measurement': 'Fair Value',
        'impairment': 'ECL (but OCI impact)',
    },
    'fair_value_through_profit_loss': {
        'psak71_test': 'Either not SPPI or held for trading',
        'xbrl_concepts': ['FinancialAssetsAtFairValueThroughProfitOrLoss', 'TradingAssets'],
        'measurement': 'Fair Value',
        'impairment': 'No ECL, changes to P&L',
    },

    # Required Disclosures
    'credit_risk': {
        'xbrl_concepts': [
            'CreditRiskExposure',
            'AllowanceForCreditLosses',
            'ECLMeasurementTechnique',
            'CollateralHeldAsSecurity',
        ],
    },

    # Equity Method
    'equity_method': {
        'psak': 'PSAK 15 (Investments in Associates)',
        'xbrl_concepts': ['InvestmentsInAssociates'],
    },
}
```

---

## Regulatory Coordination Framework

### Current: BEI-Centric

```
CURRENT XBRL ECOSYSTEM (BEI-CENTRIC):
│
├── BEI (Taxonomy + Submission)
│   └── Primary coordinator
│
├── BEI ← → OJK (Data sharing)
│   └── BEI reports compliance issues to OJK
│
├── BEI ← → Companies (XBRL submission)
│   └── Direct relationship
│
└── DJP / Other Regulators
    └── No XBRL integration yet
```

### Ideal: Multi-Agency XBRL Hub

```
IDEAL XBRL ECOSYSTEM (MULTI-AGENCY):
│
├── Single XBRL Submission (Company)
│   │
│   ├── Submitted once via IDXnet
│   │
│   ├── Multi-purpose routing:
│   │   ├── BEI → XBRL Viewer (public)
│   │   ├── BEI → Stock Screener (public)
│   │   ├── BEI → Formula Asersi (validation)
│   │   ├── BEI → OJK (market oversight)
│   │   ├── DJP (tax data extraction)
│   │   └── BPS (statistical aggregation)
│   │
│   └── Privacy controls:
│       ├── Public data (public financials)
│       ├── Regulated data (OJK/DJP access)
│       └── Confidential (restricted access)
│
└── Benefit:
    ├── Company reports once
    ├── Multiple agencies use same data
    └── Consistency across regulators
```

---

## Indonesia vs Regional Regulatory Comparison

| Regulator | Country | XBRL Adoption | Multi-Agency Integration |
|----------|---------|--------------|--------------------------|
| **SEC** | US | Mandatory | EDGAR API shared with IRS, Fed |
| **FSA** | Japan | Mandatory | EDINET shares with METI, local governments |
| **ESMA** | EU | Mandatory | National regulators share ESEF data |
| **BEI/OJK** | Indonesia | Mandatory (BEI only) | No cross-agency sharing |
| **IRAS** | Singapore | Structured reporting | Tax API integrated with ACRA |

---

## Compliance Risk Matrix

```
XBRL COMPLIANCE RISK MATRIX:
│
├── Regulatory Risk (by institution):
│   ├── BEI: High (direct enforcement, notasi khusus)
│   ├── OJK: Medium (indirect, via BEI referral)
│   └── DJP: Low (no XBRL mandate yet)
│
├── Financial Risk:
│   ├── Fines: Rp 500jt - 5 M (OJK)
│   ├── Trading suspension: Lost market access
│   └── Delisting: Loss of public company status
│
├── Reputational Risk:
│   ├── Public notasi display (L, Y, etc.)
│   ├── BEI news release on violations
│   └── Investor confidence impact
│
└── Operational Risk:
    ├── Manual XBRL preparation = human error
    ├── Formula asersi failures = resubmission cost
    └── Taxonomy update = mapping rebuild
```

---

## Related

- [[Indonesia-Stock-Exchange-IDX]] — BEI entity detail
- [[XBRL-IDXnet-Submission]] — Submission workflow
- [[Formula-Asersi-XBRL]] — Validation rules (BEI)
- [[PSAK-IFRS-Convergence]] — PSAK standard evolution
- [[XBRL-Data-Quality-Issues]] — Compliance risk management

## Sources

- [OJ K Official](https://www.ojk.go.id/)
- [IAI/PSAK](https://www.iaiglobal.or.id/)
- [DJP Online](https://www.pajak.go.id/)
- [BEI Regulations](https://www.idx.co.id/)