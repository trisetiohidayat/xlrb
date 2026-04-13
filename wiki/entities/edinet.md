---
title: EDINET — Japan Electronic Disclosure System
date: 2026-04-12
tags: [xbrl, japan, edinet, disclosure, financial-reporting, asean]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-International]], [[Indonesia-Stock-Exchange-IDX]], [[SEC-XBRL]], [[ESEF]], [[Inline-XBRL]]
---

# EDINET — Japan Electronic Disclosure System

**Summary:** EDINET (Electronic Disclosure for Investors' NETwork) adalah sistem disclosure elektronik milik Financial Services Agency (FSA) Japan yang menggunakan XBRL untuk pelaporan keuangan perusahaan. EDINET adalah salah satu early adopter XBRL terbesar dan paling mature di dunia, dimulai sejak 2008.

## Overview

| Aspek | Detail |
|-------|--------|
| **Regulator** | Financial Services Agency (FSA) Japan |
| **URL** | https://disclosure.edinet.go.jp/ |
| **Started** | 2008 |
| **Format** | Plain XBRL (instance documents) |
| **Taxonomy** | J-GAAP (Japanese GAAP) + IFRS taxonomy |
| **Companies** | ~3,500 companies (TSE listed + others) |
| **Filing types** | Annual, Quarterly, Interim reports |
| **XBRL Viewer** | EDINET XBRL Viewer (web-based) |
| **API** | EDINET API (JSON) tersedia |

---

## History & Development

### Timeline

| Year | Event |
|------|-------|
| 2008 | EDINET launched dengan XBRL support |
| 2010 | Expanded to include quarterly filings |
| 2013 | IFRS taxonomy adoption began |
| 2015 | Enhanced XBRL viewer released |
| 2018 | API access introduced |
| 2020 | Enhanced disclosure requirements |

### Relation to IDX Indonesia

| Aspek | EDINET (Japan) | IDX (Indonesia) |
|-------|---------------|-----------------|
| Started | 2008 | 2015 |
| Taxonomy basis | J-GAAP + IFRS | PSAK |
| Format | Plain XBRL | Plain XBRL |
| XBRL viewer | EDINET Viewer | IDX XBRL Viewer |
| API | EDINET API | idx.co.id (file-based) |
| Scale | ~3,500 companies | ~958 companies |

EDINET adalah **inspiration** untuk IDX dalam implementasi XBRL. IDX belajar dari pengalaman Japan dalam hal:
- Taxonomy development process
- Public review process
- Validation rules
- Viewer development

---

## EDINET Taxonomy

### Structure

Japan memiliki **multi-taxonomy approach**:

```
EDINET Taxonomy Set/
├── J-GAAP Taxonomy       # Japanese GAAP (mandatory for J-GAAP filers)
│   ├── Consolidated/      # Konsolidasi
│   └── Non-consolidated/  # Parent-only
├── IFRS Taxonomy          # IFRS (optional untuk IFRS adopters)
└── US-GAAP Taxonomy      # Rarely used
```

### Entry Points

EDINET menggunakan **industry-based entry points** seperti IDX:

| Industry | J-GAAP Entry Point | IFRS Equivalent |
|----------|-------------------|-----------------|
| Manufacturing | J-GAAP Mfg | IFRS Mfg |
| Finance | J-GAAP Finance | IFRS Finance |
| Real Estate | J-GAAP RE | IFRS RE |
| Retail | J-GAAP Retail | IFRS Retail |
| Services | J-GAAP Services | IFRS Services |

### Key Differences from IDX

| Aspek | EDINET | IDX |
|-------|--------|-----|
| Dimensional taxonomy | More dimensional | Less dimensional |
| Segment reporting | Extensive | Limited |
| IFRS dual taxonomy | Yes (J-GAAP + IFRS) | Partial (PSAK + IFRS) |
| Calculation complexity | High | Medium |
| Formula assertions | Sophisticated | IDX Asersi-style |

---

## Filing Types

### Annual Disclosure (有価証券報告書 — Yuka Shoken Hokokusho)
- Most comprehensive disclosure
- Includes full financial statements
- Submitted within 3 months of fiscal year end
- XBRL mandatory

### Quarterly Reports (四半期報告書)
- Quarterly financial statements
- Condensed format
- XBRL mandatory since 2010

### Interim Reports (半期報告書)
- Semi-annual reports
- Similar to quarterly

### Simplified Disclosure (_super_ 有価証券通知書)
- For smaller companies
- Simplified format
- XBRL sometimes optional

---

## EDINET XBRL Viewer

**URL:** https://disclosure.edinet.go.jp/

Web-based viewer untuk inspect XBRL filings:

### Features

```
EDINET XBRL Viewer Capabilities
├── Filing Search
│   ├── By company name/code
│   ├── By filing date
│   ├── By filing type
│   └── By industry
├── XBRL Instance Inspection
│   ├── Navigate taxonomy
│   ├── View facts
│   ├── Check contexts/units
│   └── Validate structure
├── Ratio Calculations
│   ├── ROE, ROA, Current Ratio
│   ├── Per-share metrics
│   └── Growth rates
├── Period Comparison
│   ├── Compare current vs prior period
│   └── Multi-year analysis
└── Export
    ├── To Excel
    └── Download XBRL files
```

---

## EDINET API

**URL:** https://disclosure.edinet.go.jp/api/

RESTful API untuk programmatic access:

### Endpoints

| Endpoint | Purpose |
|----------|---------|
| `/api/documents/information.json` | List filings with metadata |
| `/api/documents/{docId}` | Download specific filing |
| `/api/schedules.json` | Upcoming filing schedules |
| `/api/company.json` | Company information |

### Authentication

- No authentication required for public data
- Rate limiting applies
- JSON response format

### Example Usage

```python
import requests

# Get filings list
url = "https://disclosure.edinet.go.jp/api/documents/information.json"
params = {"date": "2024-12-31", "type": 2}  # Annual reports
response = requests.get(url, params=params)
filings = response.json()

# Download XBRL
doc_id = filings["results"][0]["docId"]
xbrl_url = f"https://disclosure.edinet.go.jp/api/documents/{doc_id}.zip"
xbrl_response = requests.get(xbrl_url)
# Contains XBRL instance + taxonomy files
```

---

## Comparison with Global Markets

| Aspek | EDINET (JP) | IDX (ID) | SEC (US) | ESEF (EU) |
|-------|-------------|----------|----------|-----------|
| Started | 2008 | 2015 | 2009 | 2020 |
| Format | Plain XBRL | Plain XBRL | iXBRL | iXBRL mandatory |
| Taxonomy | J-GAAP + IFRS | PSAK | US GAAP | IFRS |
| Dimensionality | High | Medium | Very High | Medium |
| API | Yes (public) | Limited | Yes (SEC API) | Limited |
| Viewer | Built-in | IDX Viewer | IX Viewer | ESMA tools |

---

## Significance for IDX Indonesia

EDINET adalah **model reference** untuk banyak keputusan IDX:

1. **Dual taxonomy approach** — EDINET support J-GAAP + IFRS; IDX Taxonomy 2020 support PSAK + IFRS alignment
2. **Industry entry points** — Both use industry-specific entry points
3. **XBRL viewer first** — EDINET built viewer early; IDX followed
4. **API access** — EDINET API launched ~2018; IDX masih file-based
5. **Formula complexity** — EDINET pioneered sophisticated formula rules; IDX Asersi adalah simplified version

---

## Related

- [[XBRL]] — Core concept
- [[Indonesia-Stock-Exchange-IDX]] — IDX context
- [[SEC-XBRL]] — US comparison
- [[ESEF]] — EU comparison
- [[Inline-XBRL]] — Format comparison
- [[XBRL-Global-Taxonomy]] — Global taxonomy comparison
- [[XBRL-Parsers-Tools]] — Tools ecosystem

## Sources

- [EDINET Home](https://disclosure.edinet.go.jp/)
- [EDINET XBRL Viewer](https://disclosure.edinet.go.jp/)
- [EDINET API Documentation](https://disclosure.edinet.go.jp/api/documents/information.json)
