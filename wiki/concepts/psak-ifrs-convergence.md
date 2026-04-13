---
title: PSAK / IFRS Convergence
date: 2026-04-12
tags: [xbrl, psak, ifrs, accounting, convergence, indonesia, iai]
sources: [xbrl-international-web]
links: [[XBRL]], [[Indonesia-Stock-Exchange-IDX]], [[IDX-Taxonomy-2020], [XBRL-Global-Taxonomy], [Formula-Asersi-XBRL]]
---

# PSAK / IFRS Convergence

**Summary:** PSAK (Pernyataan Standar Akuntansi Keuangan) Indonesia telah mengalami konvergensi bertahap menuju IFRS, yang secara langsung mempengaruhi IDX Taxonomy XBRL. Taxonomy IDX 2020 sudah incorporating IFRS-aligned concepts, sehingga filing XBRL Indonesia comparable dengan pasar yang fully IFRS.

## Overview

| Aspek | Detail |
|-------|--------|
| **PSAK** | Pernyataan Standar Akuntansi Keuangan — Standar Akuntansi Indonesia |
| **IFRS** | International Financial Reporting Standards — Global standard |
| **IAI** | Ikatan Akuntan Indonesia — Organisasi profession akuntan Indonesia |
| **DSAK IAI** | Dewan Standar Akuntansi Keuangan IAI — setter PSAK |
| **Convergence** | PSAK increasingly aligned with IFRS |

---

## Konvergensi PSAK-IFRS

### History

| Year | Event |
|------|-------|
| 1994 | PSAK pertama kali ditetapkan ( berbasis SAK) |
| 2002 | IAI memulai program konvergensi IFRS |
| 2009 | Konvergensi penuh dijadwalkan 2012 |
| 2012 | Banyak PSAK direvisi mendekati IFRS |
| 2017 | Konvergensi bertahap dengan IFRS 15, IFRS 9, IFRS 16 |
| 2020 | PSAK baru dan revisi terus berlanjut |
| 2024+ | On-going convergence dengan IFRS amendments |

### Convergence Levels

| Level | Status | PSAK-IFRS Alignment |
|-------|--------|-------------------|
| **Full convergence** | Many standards | Essentially identical to IFRS |
| **Partial convergence** | Some standards | Aligned with IFRS with local modifications |
| **Not converged** | Few standards | Significant differences remain |

---

## PSAK Standards by Convergence Status

### Fully Converged (≈ IFRS)

| PSAK | IFRS | Topic |
|------|------|-------|
| PSAK 1 | IAS 1 | Presentation of Financial Statements |
| PSAK 2 | IAS 7 | Statement of Cash Flows |
| PSAK 16 | IAS 16 | Property, Plant and Equipment |
| PSAK 19 | IAS 38 | Intangible Assets |
| PSAK 22 | IFRS 3 | Business Combinations |
| PSAK 23 | IAS 18 | Revenue |
| PSAK 24 | IAS 37 | Provisions, Contingent Liabilities |
| PSAK 26 | IAS 33 | Earnings per Share |
| PSAK 46 | IAS 12 | Income Taxes |
| PSAK 55 | IFRS 9 | Financial Instruments |
| PSAK 57 | IAS 36 | Impairment of Assets |
| PSAK 60 | IFRS 7 | Financial Instruments: Disclosures |
| PSAK 62 | IFRS 4 | Insurance Contracts |
| PSAK 68 | IFRS 13 | Fair Value Measurement |

### Recently Aligned

| PSAK | IFRS | Topic | Effective |
|------|------|-------|-----------|
| PSAK 72 | IFRS 15 | Revenue from Contracts with Customers | 2020 |
| PSAK 71 | IFRS 9 | Financial Instruments | 2020 |
| PSAK 73 | IFRS 16 | Leases | 2020 |
| PSAK 74 | IFRS 17 | Insurance Contracts | 2025 |

### Differences Remain

| PSAK | IFRS | Difference |
|------|------|-----------|
| PSAK 3 | IAS 21 | Functional currency |
| PSAK 4 | IAS 29 | Financial Reporting in Hyperinflationary Economies |
| PSAK 10 | IAS 21 | Effects of Changes in Foreign Exchange Rates |
| PSAK 108 | IFRS 5 | Accounting for Stock Splits |

---

## Implikasi untuk IDX Taxonomy XBRL

### Taxonomy 2014 vs 2020

| Aspek | IDX Taxonomy 2014 | IDX Taxonomy 2020 |
|-------|-----------------|-------------------|
| PSAK basis | PSAK lama | PSAK baru (IFRS-aligned) |
| IFRS alignment | Indirect | Direct |
| CALK accounts | Basic | 29 CALK accounts added |
| Industry coverage | Basic | Enhanced |
| Segment reporting | Minimal | More comprehensive |

### Key Changes di Taxonomy 2020

1. **New PSAK-aligned concepts** — Tags untuk akun yang baru ada di PSAK revisi
2. **Enhanced CALK tagging** — 29 akun CALK (Catatan Atas Laporan Keuangan)
3. **Better IFRS correspondence** — Taxonomy labels include IFRS equivalent names
4. **Improved calculation links** — More accurate sum relationships

### Impact on Filers

| Stakeholder | Impact |
|------------|--------|
| **Companies** | Tags baru harus dipelajari; mapping dari sistem akuntansi mungkin berubah |
| **Accountants** | Perlu understand PSAK-IFRS alignment untuk tagging yang tepat |
| **Analysts** | Data XBRL sekarang lebih comparable dengan IFRS-based filings globally |
| **Regulators** | Validasi formula perlu di-update untuk new concepts |

---

## XBRL Taxonomy Implications

### IFRS Taxonomy di ESEF

[[ESEF]] (EU) menggunakan **IFRS Taxonomy langsung**. Ini berarti:

```
IFRS Taxonomy Structure (ESEF)
├── ifrs-full.xsd                          # IFRS concepts (full)
├── ifrs-full_lab-en.xml                   # English labels
├── ifrs-full_cal.xml                     # Calculations
├── ifrs-full_def.xml                     # Definitions/dimensions
├── ifrs-full_pre.xml                     # Presentations
└── ifrs-cor/                            # Conceptual Framework
```

### IDX vs IFRS Taxonomy

| Aspek | IDX Taxonomy 2020 | IFRS Taxonomy (ESEF) |
|-------|------------------|---------------------|
| Concepts | ~500 tagged | ~5,000+ concepts |
| Languages | ID (Indonesian) | EN (English primary) |
| Dimensions | Minimal | Extensive |
| Segments | Single axis | Multiple axes |
| Labeling | PSAK names | IFRS names |
| Structure | Entry points by industry | Single taxonomy |
| CALK | 29 accounts | Full note disclosures |

---

## PSAK-IFRS Differences in XBRL Context

### Common Tagging Challenges

1. **Revenue recognition** — PSAK 72 vs IFRS 15 nuance differences
2. **Financial instruments** — PSAK 71 vs IFRS 9 hedging nuances
3. **Leases** — PSAK 73 vs IFRS 16 measurement differences
4. **Hyperinflation** — PSAK 3 still has IAS 29-based rules

### Validation Impact

Formula Asersi XBRL di IDX Taxonomy harus mengakomodasi differences ini:

```
Example: Lease right-of-use asset
- IFRS 16 (IFRS Taxonomy): ROU Asset = Lease Liability + Initial Direct Costs
- PSAK 73 (IDX Taxonomy): Similar but specific local adjustments

IDX Asersi validates: Neraca lease disclosures consistency
```

---

## IAI Role

**Ikatan Akuntan Indonesia (IAI)** adalah:

- **Standard setter** untuk PSAK (through DSAK IAI)
- **XBRL Indonesia member** — IAI represented di XBRL International jurisdiction
- **Professional organization** — Trains accountants on PSAK/IFRS

IAI website: https://www.iaiglobal.or.id/

---

## Related

- [[Indonesia-Stock-Exchange-IDX]] — Entity that uses XBRL
- [[IDX-Taxonomy-2020]] — Taxonomy yang incorporate PSAK-IFRS alignment
- [[Formula-Asersi-XBRL]] — Formula validation impacted by accounting standards
- [[XBRL-Global-Taxonomy]] — Global taxonomy landscape
- [[ESEF]] — IFRS taxonomy mandatory di EU
- [[EDINET]] — Japan IFRS adoption context

## Sources

- [IAI - Ikatan Akuntan Indonesia](https://www.iaiglobal.or.id/)
- [IFRS Foundation](https://www.ifrs.org/)
- [IFRS Taxonomy](https://www.ifrs.org/content-type/xbrl/)
- [ESMA IFRS Taxonomy](https://www.esma.europa.eu/)
