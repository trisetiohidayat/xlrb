---
title: XBRL Expert Synthesis — Indonesia & Global Landscape
date: 2026-04-12
tags: [xbrl, synthesis, expert, indonesia, global, comprehensive]
sources: [xbrl-international-web, idx-xbrl-perusahaan-tercatat, idx-taxonomy-2020]
links: [[XBRL]], [[Indonesia-Stock-Exchange-IDX]], [[XBRL-International]], [[Inline-XBRL]], [[OIM]], [[Arelle]], [[Formula-Asersi-XBRL]]
---

# XBRL Expert Synthesis — Indonesia & Global Landscape

**Summary:** XBRL di Indonesia telah maturity sejak 2015 dengan IDX Taxonomy 2020 sebagai milestone convergence PSAK-IFRS. Secara global, evolution menuju Inline XBRL dan OIM JSON formats signals future direction. Integrasi automation (Odoo) dan open-source tools (Arelle) menjadi critical differentiator bagi companies yang ingin efisien.

## Executive Summary

XBRL telah menjadi **backbone pelaporan keuangan pasar modal** di Indonesia dan globally. Dari 958 perusahaan tercacatat di BEI hingga 7,000+ companies di EU, XBRL menyediakan standardized, machine-readable financial data yang essential untuk:

- **Investors** — automated data extraction dan comparison
- **Regulators** — real-time market monitoring
- **Analysts** — standardized data untuk quantitative research
- **Companies** — efficient, accurate, auditable reporting

---

## Key Findings

### Finding 1: Indonesia XBRL Ecosystem is Mature but Needs Evolution

**Strengths:**
- ✅ Taxonomy 2020 incorporating PSAK-IFRS convergence
- ✅ 95% filing compliance
- ✅ Formula Asersi (15+ sheets) ensuring data quality
- ✅ Public XBRL Viewer dan Stock Screener
- ✅ IDXnet infrastructure for submission

**Gaps:**
- ❌ No iXBRL (still plain XBRL, unlike EU/US)
- ❌ No public XBRL API (file-based only)
- ❌ No regular taxonomy versioning published
- ❌ CALK coverage limited (29 accounts)
- ❌ Odoo integration not production-ready

### Finding 2: Global Trend is Inline XBRL + API

**Observation:**
- EU (ESEF): **Mandatory iXBRL** since 2020/2021
- US (SEC): **iXBRL** for GRF filings
- UK: **iXBRL** mandatory
- Japan (EDINET): Plain XBRL + Public API
- Indonesia: Plain XBRL, no API

**Implication:** Indonesia should plan **iXBRL roadmap** dan **XBRL API** untuk competitiveness.

### Finding 3: OIM/JSON is the Future

**XBRL International's OIM initiative** signals shift from XML-only to JSON/CSV formats:
- **xBRL-JSON**: Easier for developers, AI-ready
- **xBRL-CSV**: Direct pandas/Excel loading for analysts
- **Timeline**: Specs already REC, adoption still early

**Indonesia consideration:** IDX could skip XML-only era dan go straight to OIM-enabled submission.

### Finding 4: Formula Validation is Critical for Data Quality

Research shows **5-15% error rates** in XBRL filings globally without proper formula validation.

IDX Formula Asersi provides good baseline but could be enhanced:
- More sophisticated consistency checks
- Cross-filing validation
- Automated quality scoring

### Finding 5: Arelle is the Universal XBRL Tool

Arelle is used by 50+ regulators globally for:
- Taxonomy parsing
- Instance validation
- Formula assertion checking
- ESEF/EDGAR/SEC specific rules
- OIM export

**Recommendation:** Indonesian companies dan regulators should standardize on Arelle for pre-filing validation.

---

## XBRL Ecosystem Map

```
                    XBRL International (Governance)
                           │
           ┌───────────────┼────────────────────┐
           │               │                    │
      Asia-Pacific     Americas             Europe
           │               │                    │
     ┌─────┴─────┐    ┌────┴────┐        ┌────┴────┐
     │           │    │         │        │          │
   IDX(Indonesia) EDINET(Japan)  SEC(US)   ESEF(EU)
   Plain XBRL   Plain XBRL    iXBRL      iXBRL
   PSAK-based   J-GAAP+IFRS  US GAAP     IFRS
     2015         2008        2009        2020
     958 co      3,500 co    15,000+ co  7,000 co
```

---

## Taxonomy Complexity Spectrum

| Market | Concepts | Dimensionality | Entry Points | Formula |
|--------|----------|---------------|-------------|---------|
| IDX (Indonesia) | ~500 | Low | 8 industri | IDX Asersi |
| EDINET (Japan) | ~2,000 | High | Multi | Advanced |
| ESEF (EU) | ~5,000 | Medium | Single (IFRS) | ESMA Checks |
| SEC (US) | ~20,000 | Very High | Sector+Custom | 500+ EFM |

**Key insight:** IDX taxonomy simplicity is both a **feature** (easier to implement) and a **limitation** (less granular data).

---

## The XBRL Report Generation Pipeline

```
Odoo ERP
    │
    │ (Phase 1: Accounting entries)
    ▼
Accounting Data (Chart of Accounts + Transactions)
    │
    │ (Phase 2: Mapping)
    ▼
XBRL Mapper Engine (Account → Taxonomy Concept)
    │
    │ (Phase 3: Instance Generation)
    ▼
XBRL Instance Document (XML)
    ├── DEI (Document Entity Information)
    ├── Contexts (Entity + Period + Dimensions)
    ├── Units (Currency/Measure)
    ├── Facts (Tagged Values)
    └── Formula Linkbase (Assertions)
    │
    │ (Phase 4: Validation)
    ▼
Arelle Validator
    ├── XBRL 2.1 Validation
    ├── Formula Asersi Checks
    └── IDX-specific Rules
    │
    ├─ PASS → XHTML Display Generation → IDXnet Submission
    └─ FAIL → Error Report → Fix → Re-validate
```

---

## Strategic Recommendations

### For Indonesian Companies

1. **Adopt Arelle** untuk pre-filing validation (free, comprehensive)
2. **Automate mapping** dari sistem akuntansi ke taxonomy tags
3. **Monitor taxonomy updates** — prepare for 2020+ transition lessons
4. **Build XBRL competency** dalam accounting + IT teams
5. **Consider Odoo integration** untuk long-term efficiency

### For IDX/BEI

1. **Plan iXBRL roadmap** — harmonize dengan global trends
2. **Publish public XBRL API** — enable fintech innovation
3. **Regular taxonomy versioning** — seperti SEC annual updates
4. **Expand CALK coverage** — increase disclosure granularity
5. **Enhance formula asersi** — more sophisticated validation

### For Indonesian Regulators

1. **Leverage XBRL data** untuk supervisory analytics
2. **Cross-border data sharing** dengan EDINET, SEC, ESMA
3. **XBRL education** untuk accounting profession
4. **ESG/XBRL integration** planning — CSRD-like sustainability reporting

---

## What's Next for IDX XBRL

### Short-term (2024-2026)
- Continued PSAK/IFRS alignment updates
- Enhanced CALK coverage expansion
- Formula asersi refinement
- XBRL viewer improvements

### Medium-term (2026-2030)
- iXBRL pilot or roadmap announcement
- Public XBRL API development
- Enhanced data quality monitoring
- Cross-market XBRL data agreements

### Long-term (2030+)
- OIM JSON/CSV format adoption
- Real-time XBRL reporting possibility
- ESG/Sustainability XBRL integration
- Full digital reporting ecosystem

---

## Wiki Pages Reference

| Category | Pages |
|----------|-------|
| **Core** | [[XBRL]] (L4 upgraded) |
| **Global** | [[XBRL-International]], [[Inline-XBRL]], [[OIM]] |
| **Global Taxonomy** | [[XBRL-Global-Taxonomy]], [[PSAK-IFRS-Convergence]] |
| **Countries** | [[Indonesia-Stock-Exchange-IDX]], [[EDINET]], [[SEC-XBRL]], [[ESEF]] |
| **Validation** | [[Formula-Asersi-XBRL]], [[XBRL-Data-Quality-Issues]] |
| **Tools** | [[Arelle]], [[XBRL-Parsers-Tools]] |
| **Technical** | [[XBRL-Taxonomy-Versioning]] |
| **Future** | [[Odoo-XBRL-Integration]] |
| **Synthesis** | This page |

## Sources

- [XBRL International](https://www.xbrl.org/)
- [IDX XBRL](https://idx.co.id/xbrl)
- [Arelle](https://arelle.org/)
- [ESMA ESEF](https://www.esma.europa.eu/)
- [EDINET](https://disclosure.edinet.go.jp/)
- [SEC XBRL](https://www.sec.gov/ixviewer/)
