---
title: XBRL Indonesia Capital Market Regulations — POJK/SEOJK Deep Dive
date: 2026-04-13
tags: [Indonesia, regulatory, capital-market, POJK, SEOJK, XBRL, OJK, BEI, compliance]
sources: [idx-peraturan-bei-2026, idx-xbrl-perusahaan-tercatat, xbrl-international-web]
links: [[Indonesia-Stock-Exchange-IDX]], [[Indonesia-Regulatory-Landscape]], [[XBRL]], [[XBRL-ESG-Reporting]], [[Formula-Asersi-XBRL]]
---

# XBRL Indonesia Capital Market Regulations — POJK/SEOJK Deep Dive

**Summary:** Ekosistem regulatory XBRL Indonesia dibangun di atas POJK (Peraturan OJK) dan SEOJK (Surat Edaran OJK) sebagai fondasi hukum, ditambah Peraturan BEI sebagai rules teknis. Analisis mendalam mencakup: kronologi regulatory, cakupan filing requirements, sanksi, tenggat waktu, dan comparative context dengan jurisdiction lain.

---

## Regulatory Hierarchy

```
INDONESIA CAPITAL MARKET REGULATORY HIERARCHY:
│
├── 📜 UU (Undang-Undang) — Laws (highest authority)
│   ├── UU No. 8/1995 — Undang-Undang Pasar Modal
│   └── UU No. 21/2011 — Undang-Undang OJK
│
├── 📋 POJK (Peraturan OJK) — OJK Regulations
│   ├── POJK 30/2023 — Penyampaian Laporan Keuangan
│   ├── POJK 38/2022 — Laporan Tahunan Emiten
│   └── POJK 14/2022 — Tata Kelola Perusahaan
│
├── 📄 SEOJK (Surat Edaran OJK) — OJK Circular Letters
│   ├── SEOJK 16/2025 — Laporan Keberlanjutan (ESG)
│   ├── SEOJK 30/2022 — Format Laporan Keuangan
│   └── SEOJK 17/2023 — Roadmap Tata Kelola Digital
│
├── 🏛️ Peraturan BEI — Exchange Rules
│   ├── Peraturan BEI No. I-A — Pencatatan Saham
│   ├── Peraturan BEI No. I-E — Kewajiban Pelaporan
│   └── Surat Edaran BEI — XBRL Technical Requirements
│
└── 📚 IDX Guidelines — Technical Standards
    ├── IDX Taxonomy 2020
    ├── Formula Asersi IDX
    └── IDXnet Technical Manual
```

---

## Complete POJK/SEOJK Reference

### POJK 30/2023 — Penyampaian Laporan Keuangan

| Aspek | Detail |
|-------|--------|
| **Nomor** | POJK No. 30/POJK.04/2023 |
| **Judul** | Penyampaian Laporan Keuangan Berkala Emiten atau Perusahaan Publik |
| **Effective Date** | Januari 2024 |
| **XBRL Relevance** | Mandates structured financial reporting in XBRL format |

**Key Requirements:**
```
POJK 30/2023 REQUIREMENTS:
│
├── Laporan Keuangan Tahunan (Annual)
│   ├── Neraca (Balance Sheet)
│   ├── Laporan Laba Rugi (Income Statement)
│   ├── Laporan Arus Kas (Cash Flow)
│   ├── Laporan Perubahan Ekuitas (Equity Changes)
│   ├── Catatan atas Laporan Keuangan (CALK)
│   └── Laporan Auditor Independen (Audit Opinion)
│
├── Laporan Keuangan Interim (Quarterly)
│   ├── Neraca Interim
│   ├── Laporan Laba Rugi Interim
│   └── Opini Auditor Interim (if audited)
│
├── XBRL Filing Deadlines:
│   ├── Tahunan: akhir Februari tahun berikutnya
│   └── Kuartalan: 30 hari setelah akhir kuartal
│
└── Language:
    └── Bahasa Indonesia (with English translation optional)
```

### POJK 38/2022 — Laporan Tahunan Emiten

| Aspek | Detail |
|-------|--------|
| **Nomor** | POJK No. 38/POJK.03/2022 |
| **Judul** | Laporan Tahunan Emiten atau Perusahaan Publik |
| **Supersedes** | POJK 32/2011 |
| **XBRL Coverage** | Annual report content including governance sections |

**Annual Report Content Requirements:**
```
POJK 38/2022 ANNUAL REPORT STRUCTURE:
│
├── Bagian I: Ikhtisar Data Keuangan Penting
│   └── 5 tahun ringkasan data keuangan
│
├── Bagian II: Laporan Dewan Komisaris & Direksi
│   └── Tanda tangan basah required
│
├── Bagian III: Profil Perusahaan
│   ├── Identitas, kegiatan usaha
│   ├── Struktur organisasi
│   └── Dewan Komisaris, Direksi, Komite Audit
│
├── Bagian IV: Analisis & Pembahasan Manajemen
│   ├── Kinerja keuangan
│   ├── Prospek bisnis
│   └── Risiko material
│
├── Bagian V: Tata Kelola Perusahaan
│   ├── RUPS
│   ├── Direksi & Dewan Komisaris
│   ├── Nominasi & Remunerasi
│   └── Komite-komite
│
├── Bagian VI: Tanggung Jawab Sosial & Lingkungan
│   └── SEOJK 16/2025 integration (ESG)
│
└── XBRL XBRL Facts Required:
    ├── DEI (Document & Entity Information)
    ├── Financial Statements (all 4 statements)
    └── Notes to Financial Statements
```

### SEOJK 16/2025 — Laporan Keberlanjutan (ESG)

| Aspek | Detail |
|-------|--------|
| **Nomor** | SEOJK No. 16/SEOJK.04/2025 |
| **Judul** | Pedoman Pelaporan Keberlanjutan |
| **Effective Date** | 2025 (phased) |
| **XBRL ESG** | New ESG taxonomy, extension taxonomy pattern |

**ESG Reporting Requirements:**
```
SEOJK 16/2025 SCOPE:
│
├── Environmental (Lingkungan)
│   ├── Emisi Gas Rumah Kaca (Scope 1, 2, 3)
│   ├── Penggunaan energi
│   ├── Penggunaan air
│   └── Limbah dan daur ulang
│
├── Social (Sosial)
│   ├── Kesetaraan性别 equality
│   ├── Kesejahteraan karyawan
│   ├── Kesehatan & keselamatan
│   ├── Komunitas lokal
│   └── Supply chain
│
└── Governance (Tata Kelola)
    ├── Komposisi Dewan
    ├── Etika bisnis
    ├── Anti-korupsi
    └── Perlindungan data

COMPANY SIZE THRESHOLDS:
├── Large (Mandatory penuh):
│   └── Aset > Rp 50T OR employees > 1,000 OR revenue > Rp 100T
│
├── Medium (Mandatory parsial):
│   └── Aset 1-50T OR employees 100-1,000 OR revenue 10-100T
│
└── Small (Laporan sederhana):
    └── Aset < 1T OR employees < 100 OR revenue < 10T
```

### POJK 14/2022 — Tata Kelola Perusahaan

| Aspek | Detail |
|-------|--------|
| **Nomor** | POJK No. 14/POJK.03/2022 |
| **Title** | Rencana Aksi Keuangan Berkelanjutan |
| **XBRL Relevance** | Corporate governance data in XBRL annual filings |

---

## BEI XBRL Technical Regulations

### BEI Regulations Grid

| Regulation | Scope | XBRL Aspect |
|-----------|-------|-------------|
| **Peraturan BEI No. I-E** | Kewajiban Pelaporan | Mandates XBRL submission timeline |
| **Peraturan BEI No. I-A** | Pencatatan Saham | Listed company obligations |
| **SE BEI 00001/BEI/PSK/01-2021** | XBRL Technical Guidelines | ZIP structure, taxonomy version |
| **SE BEI 00202/BEI/PSK/07-2023** | Formula Asersi | Validation rule enforcement |

### Filing Deadlines Matrix

```
XBRL FILING DEADLINES:
│
├── Annual Report (Laporan Tahunan)
│   ├── XBRL instance: end of February (N+1)
│   ├── Annual report PDF: 30 days after AGM
│   ├── AGM deadline: June 30 (N+1)
│   └── Grace period: None (strict enforcement)
│
├── Quarterly Report (Laporan Kuartalan)
│   ├── Q1: May 15 (N)
│   ├── Q2: August 14 (N)
│   ├── Q3: November 14 (N)
│   └── Q4: See annual (end of February N+1)
│
├── Monthly Report (Laporan Bulanan)
│   ├── Listed companies with < 3yr history
│   ├── Due: 15th of following month
│   └── Format: Simplified XBRL or plain text
│
└── Special Circumstances
    ├── IPO: within 1 trading day of listing
    ├── Corporate action: 2 trading days
    └── Material information: immediate disclosure
```

### Notasi Khusus (Special Notations)

BEI imposes special notations on companies for XBRL non-compliance:

```
BEI NOTASI KHUSUS SYSTEM:
│
├── Level 1: Peringatan (Warning) — kode "W"
│   ├── Late XBRL submission (1-7 days)
│   ├── Minor formula asersi failure
│   └── Incomplete CALK notes
│
├── Level 2: Peringatan Khusus — kode "Y"
│   ├── Late XBRL (7-30 days)
│   ├── Repeated validation errors
│   └── Non-compliance for 2+ quarters
│
├── Level 3: Suspended — kode "S"
│   ├── Late XBRL (30+ days)
│   └── Multiple formula asersi failures
│
└── Level 4: Delisting Warning — kode "D"
    ├── Non-submission for 2 consecutive periods
    └── Intentional non-compliance
```

### Enforcement Chain

```
XBRL ENFORCEMENT CHAIN:
│
├── 1. BEI Monitoring
│   ├── Automated deadline tracking
│   ├── Formula asersi validation
│   └── Stock screener integration
│
├── 2. Notasi Khusus (BEI Level)
│   ├── W → Y → S → D escalation
│   ├── Published on BEI website
│   └── Visible to investors on stock screener
│
├── 3. OJ K Referral (for serious cases)
│   ├── BEI refers persistent violators to OJ K
│   ├── OJ K Case Review (10 business days)
│   └── Company response period
│
└── 4. OJ K Sanctions
    ├── Administrative fine: Rp 500jt - 5 M
    ├── Public warning (published)
    ├── Trading suspension
    └── Delisting recommendation
```

---

## Comparative Regulatory Analysis

### Indonesia vs Regional Peers

| Aspect | Indonesia (BEI) | Japan (FSA) | Singapore (SGX) | Malaysia (Bursa) |
|--------|-----------------|------------|-----------------|-----------------|
| **XBRL Start** | 2012 | 2008 | 2007 | 2010 |
| **Mandatory** | Yes | Yes | Yes | Yes |
| **Format** | Plain XBRL | Plain XBRL | XBRL + iXBRL | XBRL |
| **API Access** | Portal only | Full REST API | Full API | Portal only |
| **ESG XBRL** | 2025 (new) | 2020 | 2022 | 2021 |
| **Formula Rules** | Asersi 15+ | JIS S-1/S-2 | Limited | Moderate |
| **Public Viewer** | Yes | Yes (EDINET) | Yes | Yes |
| **Enforcement** | Notasi khusus | Direct FSA | SGX warning | Bursa notice |

### Indonesia's Regulatory Gaps

```
REGULATORY GAPS (Indonesia vs International Best Practice):
│
├── Gap 1: No Public API
│   ├── BEI: Portal only, no programmatic access
│   ├── EDINET: Full REST API, bulk download
│   └── Impact: Fintech/investor analysis hindered
│
├── Gap 2: No Real-time Validation SDK
│   ├── BEI: Validation only on submission
│   ├── SEC: Python Edgar API, offline validation
│   └── Impact: Errors only found after submission
│
├── Gap 3: Weak ESG XBRL Integration
│   ├── SEOJK 16/2025: New, minimal taxonomy
│   ├── ESEF: Full ESG taxonomy in taxonomy
│   └── Impact: ESG data quality low
│
├── Gap 4: No Digital Signature Requirement
│   ├── BEI: No XMLDSig required
│   ├── ESEF: XAdES-A mandatory
│   └── Impact: Document integrity unverified
│
├── Gap 5: Limited XBRL Taxonomy Updates
│   ├── BEI: Major update every 5-6 years (2014→2020)
│   ├── SEC: Annual update cycle
│   └── Impact: Concept set may lag accounting standards
│
└── Gap 6: No Multi-agency Data Sharing
    ├── BEI → OJ K: Informal/manual
    ├── BEI → DJP: None
    └── Impact: Duplicate reporting burden
```

---

## XBRL Compliance Checklist

### Pre-Submission Checklist

```python
"""
XBRL Pre-Submission Compliance Checklist
Indonesian Capital Market Requirements
"""

XBRL_CHECKLIST = {
    "deadline_check": {
        "annual": "February 28 (N+1)",
        "q1": "May 15 (N)",
        "q2": "August 14 (N)",
        "q3": "November 14 (N)",
        "q4": "February 28 (N+1)",
    },
    "required_documents": {
        "instance_xbrl": "Valid XBRL 2.1 instance document",
        "instance_xhtml": "Human-readable XHTML rendering",
        "submission_xml": "IDXnet submission metadata",
        "formula_linkbase": "Formula asersi validation rules",
    },
    "dei_required_fields": {
        "EntityName": "PT [Nama] Tbk",
        "EntityCentralIndexKey": "SID-[KODE]",
        "FiscalYearEnd": "December 31",
        "DocumentType": "Annual/Quarterly Report",
        "SubmissionDate": "YYYY-MM-DD",
        "AcceptanceDate": "Filled by BEI",
    },
    "financial_statements_required": {
        "balance_sheet": ["Assets", "Liabilities", "Equity"],
        "income_statement": ["Revenue", "Expenses", "NetIncome"],
        "cash_flow": ["OperatingCashFlow", "InvestingCashFlow", "FinancingCashFlow"],
        "equity_changes": ["IssuedCapital", "RetainedEarnings", "Dividends"],
    },
    "formula_asersi_rules": {
        "balance_sheet": "Assets == Liabilities + Equity",
        "revenue_sign": "Revenue >= 0",
        "expense_sign": "Expenses >= 0",
        "equity_sign": "Equity >= 0 (for solvent companies)",
        "cash_reconciliation": "EndingCash == BeginningCash + NetCashFlow",
    },
    "validation_required": {
        "schema_valid": "Must pass XSD schema validation",
        "formula_valid": "Must pass all formula asersi",
        "dimension_valid": "All dimensions in taxonomy",
        "context_valid": "No duplicate contexts",
        "unit_valid": "All units defined",
    },
    "common_rejection_reasons": [
        "Balance sheet equation failed (Assets ≠ L+E)",
        "Revenue/expense sign incorrect (negative value)",
        "Missing required concept (e.g., net income)",
        "Period mismatch (instant vs duration)",
        "Unit not defined",
        "Duplicate submission for same period",
        "Late submission past deadline",
    ],
}


def run_compliance_check(instance_path: str, checklist: dict) -> dict:
    """Run pre-submission compliance check."""
    from arelle import ModelXbrl

    results = {
        'passed': [],
        'warnings': [],
        'errors': [],
        'critical_issues': [],
    }

    model = ModelXbrl.load(instance_path)

    # Check required concepts exist
    dei_concepts = checklist['dei_required_fields'].keys()
    for concept_name in dei_concepts:
        concept_found = any(
            c.name.endswith(concept_name) or concept_name in c.name
            for c in model.concepts.values()
        )
        if concept_found:
            results['passed'].append(f"DEI: {concept_name}")
        else:
            results['errors'].append(f"Missing DEI concept: {concept_name}")

    # Check for formula asersi failures
    if model.errors:
        formula_errors = [
            e for e in model.errors
            if 'aspects' in str(e).lower() or 'formula' in str(e).lower()
        ]
        if formula_errors:
            results['critical_issues'].extend(formula_errors)

    # Check balance sheet equation
    assets = sum(f.value for f in model.facts if 'Assets' in str(f.concept))
    liabilities = sum(f.value for f in model.facts if 'Liabilities' in str(f.concept))
    equity = sum(f.value for f in model.facts if 'Equity' in str(f.concept) and 'Liabilities' not in str(f.concept))

    if abs(assets - liabilities - equity) > 1:  # Allow 1 unit rounding
        results['critical_issues'].append(
            f"Balance sheet equation failed: Assets={assets}, L+E={liabilities+equity}"
        )

    model.close()
    return results
```

---

## Related

- [[Indonesia-Regulatory-Landscape]] — Multi-agency overview
- [[Indonesia-Stock-Exchange-IDX]] — BEI entity
- [[XBRL-ESG-Reporting]] — ESG reporting requirements
- [[Formula-Asersi-XBRL]] — Formula validation rules
- [[XBRL-IDXnet-Submission]] — Submission workflow
- [[XBRL-Error-Codes]] — Complete error code reference

## Sources

- [OJK Regulations](https://www.ojk.go.id/)
- [BEI Regulations](https://www.idx.co.id/peraturan)
- [IDX XBRL Information](https://www.idx.co.id/xbrl)
