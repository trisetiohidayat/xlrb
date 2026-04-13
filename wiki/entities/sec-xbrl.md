---
title: SEC XBRL (US Securities and Exchange Commission)
date: 2026-04-12
tags: [xbrl, sec, us, gaap, taxonomy, edgar, financial-reporting]
sources: [xbrl-international-web]
links: [[XBRL]], [[Inline-XBRL]], [[XBRL-International]], [[ESEF]], [[XBRL-Global-Taxonomy]], [[Arelle]]
---

# SEC XBRL (US Securities and Exchange Commission)

**Summary:** SEC mandatkan XBRL filings untuk US listed companies menggunakan US GAAP Taxonomy. SEC adalah salah satu early adopter XBRL terbesar di dunia, dengan ~15,000+ filings per tahun dan US GAAP Taxonomy yang merupakan salah satu yang terbesar dan paling detail secara global.

## Overview

| Aspek | Detail |
|-------|--------|
| **Regulator** | US Securities and Exchange Commission (SEC) |
| **Started** | 2009 (pilot), mandatory 2009-2011 (phased) |
| **Format** | Inline XBRL (iXBRL) untuk GRF; Plain XBRL untuk other filings |
| **Taxonomy** | US GAAP Taxonomy (~20,000+ concepts) |
| **Standard** | Edgar Filer Manual (EFM) |
| **Annual filings** | ~15,000+ |
| **Viewer** | SEC IX Viewer (sec.gov/ixviewer) |

---

## US GAAP Taxonomy

### Scale and Scope

US GAAP Taxonomy adalah salah satu taxonomy **terbesar dan paling comprehensive** di dunia:

| Metric | Value |
|--------|-------|
| Concepts | ~20,000+ |
| Labels | Multi-language (English primary) |
| Industry Axes | 100+ |
| Presentation Links | Comprehensive |
| Calculation Links | Full balance sheet + income + cash flow |
| Dimensions | Extensive (segments, products, geography) |

### Difference from IDX Taxonomy

| Aspek | US GAAP (SEC) | IDX (Indonesia) |
|-------|-------------|-----------------|
| Primary focus | US GAAP | PSAK + IFRS alignment |
| Dimensionality | Highly dimensional | Mostly non-dimensional |
| Segments | Multiple axes | Single dimension |
| Scale | ~20,000 concepts | ~500 concepts |
| Update cycle | Annual | Irregular |
| Extension taxonomy | Common (companies add custom) | Minimal |

### Taxonomy Structure

```
US GAAP Taxonomy/
├── gaap/                              # Core GAAP concepts
├── us-roles/                          # Extended linkbase roles
├── dq/                                # Document & Quarterly
├── dei/                               # DEI (Document & Entity Information)
├── us-gaap-xxx/                       # Industry-specific modules
├── srt/                               # Securities Offering and Trading
└── dei-ext/                           # Extended DEI
```

---

## Filing Requirements

### Who Must File

- Listed companies di US exchanges (NYSE, NASDAQ)
- Foreign private issuers (FPIs)
- Companies dengan registered securities

### Timeline

| Phase | Date | Requirement |
|-------|------|-------------|
| Phase 1 | 2009 | Large accelerated filers (>$700M market cap) |
| Phase 2 | 2010 | Accelerated filers (>$100M market cap) |
| Phase 3 | 2011 | All filers required |

### Filing Types

| Filing | Format | Due |
|--------|--------|-----|
| Annual reports (10-K) | iXBRL | 60-90 days after fiscal year end |
| Quarterly reports (10-Q) | iXBRL | 40-45 days after quarter end |
| 8-K (current events) | XBRL (if financial data) | 4 business days |

---

## SEC IX Viewer

**URL:** https://www.sec.gov/ixviewer/

Interactive web-based XBRL viewer:

### Features

- **Multi-year data** — Compare XBRL data across multiple fiscal years
- **Financial statement extraction** — Pull specific line items
- **Export to Excel** — Download data for analysis
- **Interactive charts** — Visualize financial data
- **XBRL JSON** — Programmatic access via JSON format
- **Search** — Find specific concepts across all filings

### Capabilities

```
SEC IX Viewer Capabilities
├── Statement navigation (Balance Sheet, Income, Cash Flow)
├── Concept search across taxonomy
├── Period comparison
├── Unit conversion display
├── Link to raw XBRL filing
├── XBRL JSON export
└── Embed/share specific views
```

---

## Edgar Filer Manual (EFM)

SEC's technical specification for XBRL filings:

| EFM Section | Content |
|-------------|---------|
| 5.1 | Document type requirements |
| 5.2 | Instance document requirements |
| 5.3 | Taxonomy requirements |
| 5.4 | Filing preparation |
| 5.5 | Calculation linkbase rules |
| 5.6 | Label linkbase rules |
| 5.7 | Presentation linkbase rules |
| 5.8 | Definition linkbase rules |

### EFM Validation Rules

EFM includes ~500+ specific validation rules beyond XBRL 2.1:
- Document type consistency
- Required facts completeness
- Calculation balance
- Dimension validity
- Label uniqueness
- Reference completeness

---

## Comparison: SEC vs IDX vs ESEF

| Aspek | SEC (US) | IDX (Indonesia) | ESEF (EU) |
|-------|----------|----------------|-----------|
| Format | Inline XBRL | Plain XBRL | Inline XBRL (mandatory) |
| Taxonomy | US GAAP | PSAK-based | IFRS |
| Scale | ~20,000 | ~500 | ~5,000 |
| Entry points | Industry + custom | 8 industri | Single (IFRS) |
| Dimensions | Extensive | Minimal | Moderate |
| Public viewer | IX Viewer | IDX XBRL Viewer | ESMA tools |
| Database | SEC EDGAR API | idx.co.id | ESMA database |
| Extension taxonomy | Yes (common) | No (minimal) | Limited |
| Filing frequency | Quarterly + annual | Quarterly + annual | Annual only |

---

## Related

- [[XBRL]] — Core concept
- [[Inline-XBRL]] — iXBRL specification
- [[ESEF]] — European mandate
- [[Indonesia-Stock-Exchange-IDX]] — Indonesian context
- [[XBRL-Global-Taxonomy]] — Global comparison
- [[Arelle]] — Tool yang mendukung SEC/EFM

## Sources

- [SEC IX Viewer](https://www.sec.gov/ixviewer/)
- [SEC EDGAR](https://www.sec.gov/cgi-bin/browse-edgar)
- [US GAAP Taxonomy](https://www.sec.gov/spotlight/xbrl.shtml)
