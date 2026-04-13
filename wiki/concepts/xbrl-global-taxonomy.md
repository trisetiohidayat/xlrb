---
title: XBRL Global Taxonomy Landscape
date: 2026-04-12
tags: [xbrl, taxonomy, global, comparison, edinet, sec, esef]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-International]], [[EDINET]], [[SEC-XBRL]], [[ESEF]], [[Indonesia-Stock-Exchange-IDX]], [[IDX-Taxonomy-2020]], [[Inline-XBRL]], [[Formula-Asersi-XBRL]]
---

# XBRL Global Taxonomy Landscape

**Summary:** Perbandingan taxonomy XBRL di 4 pasar utama dunia — Indonesia (IDX), Jepang (EDINET), AS (SEC), dan EU (ESEF) — mencakup skala, struktur, format, dan adoption level.

## Overview

XBRL taxonomy adalah **standar pelaporan keuangan spesifik per negara/region**. Setiap taxonomy mendefinisikan:

- **Concepts** (akun XBRL) — e.g., `Assets`, `Revenue`, `EarningsPerShare`
- **Labels** — nama human-readable untuk setiap concept
- **Presentation links** — hierarki/tampilan laporan
- **Definition links** — hubungan antar concepts (parent-child, roll-up)
- **Calculation links** — hubungan penjumlahan (must sum to)
- **Formula assertions** — validasi otomatis

---

## 1. Indonesia — IDX Taxonomy

**Regulator:** Bursa Efek Indonesia (BEI/IDX)
**Format:** Plain XBRL instance documents
**Portal:** [[IDXnet]]

### Karakteristik

| Aspek | Detail |
|-------|--------|
| **Taxonomy versions** | IDX Taxonomy 2014, IDX Taxonomy 2020 |
| **Entry points** | 8 industri berbeda |
| **Akun tagged** | 218+ akun per entry point |
| **Submission format** | XBRL instance + XHTML display |
| **Formula assertions** | 15+ sheet per CALK (Catatan Atas Laporan Keuangan) |
| **Peraturan** | 25 Peraturan BEI terbaru (2026) |

### Struktur

```
IDX Taxonomy 2020/
├── idx-2020.xsd                          # Schema utama
├── idx-calc-2020.xml                     # Calculation linkbase
├── idx-def-2020.xml                      # Definition linkbase
├── idx-lab-2020.xml                      # Label linkbase
├── idx-pre-2020.xml                      # Presentation linkbase
├── idx-2014-*/                           # Taxonomies 2014 (backward compat)
├── cali/                                 # Calculation linkbases per entry point
├── defi/                                 # Definition linkbases per entry point
├── labi/                                 # Label linkbases per entry point
└── ent/                                  # 8 entry points (.xml)
```

### Companies
- **~958 Perusahaan Tercatat** wajib submit XBRL
- **24.959+ pengumuman** keterbukaan informasi per tahun
- **95% kepatuhan** pada Q3 2019

### vs Global

| Aspek | IDX | SEC (US) | EDINET (JP) | ESEF (EU) |
|-------|-----|----------|-------------|-----------|
| Format | Plain XBRL | Inline XBRL | Plain XBRL | Inline XBRL |
| Taxonomy basis | PSAK | US GAAP | J-GAAP / IFRS | IFRS |
| Entry points | 8 industri | Sektor + custom | Industri | Single (IFRS) |
| Formula | 15+ sheets | Advanced | Advanced | ESEF rules |

---

## 2. Jepang — EDINET

**Regulator:** Financial Services Agency (FSA) Japan
**System:** Electronic Disclosure for Investors' NETwork (EDINET)
**Format:** Plain XBRL instance documents
**URL:** https://disclosure.edinet.go.jp/

### Karakteristik

| Aspek | Detail |
|-------|--------|
| **Taxonomy** | J-GAAP + IFRS taxonomy |
| **Filing types** | Annual (有価証券報告書), Quarterly (四半期報告書), Interim |
| **Companies** | Semua perusahaan yang listed di TSE + others |
| **Viewer** | EDINET XBRL Viewer (web-based) |
| **Validation** | FSA validation rules |

### EDINET XBRL Viewer
- Web-based viewer untuk inspect XBRL filings
- Mendukung:
  - Filing search by company, date, type
  - XBRL instance inspection
  - Taxonomy navigation
  - Ratio calculations
  - Comparison between periods

### Comparison with IDX

| Aspek | EDINET | IDX |
|-------|--------|-----|
| Primary taxonomy | J-GAAP | PSAK |
| Secondary taxonomy | IFRS | IFRS |
| Entry points | Industri | 8 industri |
| XBRL viewer | EDINET viewer (built-in) | IDX XBRL Viewer |
| Filing frequency | Quarterly + annual | Quarterly + annual |
| SEC (XBRL) viewer | EDINET viewer | IDX XBRL Viewer |

---

## 3. US — SEC XBRL

**Regulator:** Securities and Exchange Commission (SEC)
**Format:** Inline XBRL (untuk GRF filings)
**URL:** https://www.sec.gov/ixviewer/

### Karakteristik

| Aspek | Detail |
|-------|--------|
| **Taxonomy** | US GAAP Taxonomy (GAAP Taxonomy) |
| **Standard** | EDGAR Filer Manual (EFM) |
| **Format** | Inline XBRL (ixbrl) untuk GRF; plain XBRL untuk other filings |
| **Scale** | ~15,000+ XBRL filings per year |
| **Viewer** | SEC IX Viewer (sec.gov/ixviewer) |
| **Validation** | EFM + SEC-specific rules |

### SEC IX Viewer Features
- Interactive XBRL viewer
- Multi-year comparison
- Financial statement extraction
- Export to Excel
- XBRL JSON format support

### US GAAP Taxonomy
- Salah satu taxonomy **terbesar dan paling detail** di dunia
- 20,000+ concepts
- Comprehensive coverage of US GAAP accounting
- Updated annually

---

## 4. EU — ESEF (European Single Electronic Format)

**Regulator:** European Securities and Markets Authority (ESMA)
**Format:** **Inline XBRL mandatory** untuk listed companies
**URL:** https://www.esma.europa.eu/document/esef-reporting-manual

### Karakteristik

| Aspek | Detail |
|-------|--------|
| **Format** | **Inline XBRL (iXBRL)** — mandatory |
| **Taxonomy** | IFRS Taxonomy (single European taxonomy) |
| **Mandate** | Semua listed companies di EU wajib submit iXBRL |
| **Validation** | ESMA Filing Checks + ESEF-specific rules |
| **Timeline** | Berlaku bertahap sejak 2020/2021 |

### ESEF Requirements
1. **Document format:** XHTML dengan embedded XBRL (Inline XBRL)
2. **XBRL tags:** Semua angka dalam primary statements harus di-tag
3. **Language:** ASCII atau UTF-8
4. **Validation:** File harus passes ESEF validation tests
5. **Archive:** Filed documents menjadi bagian dari official record

### Arelle ESEF Plugin
[[Arelle]] menyediakan ESEF validation plugin:
- Attachment requirements check
- Document reference validation
- Unrecognised content marking
- Font embedding requirements

---

## Comparative Summary

| Aspek | IDX (Indonesia) | EDINET (Japan) | SEC (US) | ESEF (EU) |
|-------|----------------|----------------|----------|-----------|
| **Format** | Plain XBRL | Plain XBRL | Inline XBRL | Inline XBRL |
| **Taxonomy** | PSAK-based | J-GAAP + IFRS | US GAAP | IFRS |
| **Entry points** | 8 industri | Multiple | Sector + custom | Single (IFRS) |
| **Scale (concepts)** | ~500 | ~2,000+ | ~20,000+ | ~5,000+ |
| **Companies** | ~958 | ~3,500 | ~15,000 | ~7,000 |
| **Formula** | IDX Asersi | FSA rules | EFM rules | ESEF rules |
| **Viewer** | IDX XBRL Viewer | EDINET Viewer | SEC IX Viewer | ESMA tools |
| **Public DB** | idx.co.id | edinet.go.jp | sec.gov | esma.europa.eu |
| **Year started** | 2015 | 2008 | 2009 (pilot) | 2020 |

---

## Global XBRL Jurisdiction Map

```
XBRL International
├── Asia-Pacific
│   ├── Indonesia (IDX) — PSAK taxonomy, Plain XBRL, sejak 2015
│   ├── Japan (EDINET) — J-GAAP/IFRS, Plain XBRL, sejak 2008
│   ├── China — MOF taxonomy
│   ├── South Korea (DART)
│   ├── Singapore (SGX)
│   ├── Hong Kong (HKEX)
│   └── India (MCA)
├── Americas
│   └── US (SEC) — US GAAP, Inline XBRL, sejak 2009
├── Europe
│   ├── EU (ESEF) — IFRS, Inline XBRL mandatory, sejak 2020
│   ├── UK (Companies House) — iXBRL mandatory
│   └── Switzerland (SIX)
└── Middle East/Africa
    └── [Emerging adoption]
```

---

## Key Takeaways

1. **Plain XBRL → Inline XBRL trend:** Pasar baru (IDX) mulai dengan plain XBRL; pasar maju (EU, UK, SEC) sudah/adopting iXBRL
2. **IFRS convergence:** IDX Taxonomy 2020 dan ESEF sama-sama berbasis IFRS, tapi IDX juga mengakomodasi PSAK specifics
3. **Formula complexity:** Semakin mature pasar, semakin sophisticated formula assertions
4. **Open data:** SEC dan EDINET sudah menyediakan public XBRL databases/APIs; IDX masih dalam pengembangan

## Related

- [[Indonesia-Stock-Exchange-IDX]] — IDX entity
- [[IDX-Taxonomy-2020]] — IDX taxonomy detail
- [[EDINET]] — Japan entity
- [[SEC-XBRL]] — US entity
- [[ESEF]] — EU entity
- [[Inline-XBRL]] — iXBRL specification
- [[Formula-Asersi-XBRL]] — Formula validation

## Sources

- [IDX XBRL](https://idx.co.id/xbrl) — Indonesia
- [EDINET](https://disclosure.edinet.go.jp/) — Japan
- [SEC XBRL](https://www.sec.gov/ixviewer/) — US
- [ESEF Reporting Manual](https://www.esma.europa.eu/document/esef-reporting-manual) — EU
