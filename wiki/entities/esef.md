---
title: ESEF — European Single Electronic Format
date: 2026-04-12
tags: [xbrl, esef, eu, europe, esma, iresail, csrd, esrs, inline-xbrl]
sources: [xbrl-international-web]
links: [[XBRL]], [[Inline-XBRL]], [[XBRL-International]], [[Indonesia-Stock-Exchange-IDX]], [[EDINET]], [[SEC-XBRL]], [[Formula-Asersi-XBRL]]
---

# ESEF — European Single Electronic Format

**Summary:** ESEF (European Single Electronic Format) adalah format pelaporan wajib untuk perusahaan yang listed di EU/EEA. ESEF require Inline XBRL (iXBRL) — XBRL facts embedded dalam HTML — untuk annual financial reports. Dikelola oleh ESMA, ini adalah regulasi XBRL paling advance secara teknis di dunia.

## Overview

| Aspek | Detail |
|-------|--------|
| **Full name** | European Single Electronic Format |
| **Regulator** | European Securities and Markets Authority (ESMA) |
| **Format** | **Inline XBRL (iXBRL)** — mandatory |
| **Taxonomy** | IFRS Taxonomy |
| **Companies affected** | ~7,000 listed companies di EU/EEA |
| **Effective date** | Berlaku bertahap mulai 2020/2021 |
| **Reporting manual** | ESMA ESEF Reporting Manual |
| **Validation** | ESMA Filing Checks + ESEF-specific rules |

---

## Regulatory Framework

### Directive

- **ESEF Delegated Directive (2019/815)** — amends Transparency Directive
- Requires annual financial reports dalam **human readable electronic format**
- XBRL chosen sebagai format untuk **machine readability**

### Scope

| Company Type | Requirement |
|-------------|-------------|
| EU listed companies (regulated market) | Mandatory ESEF (annual reports) |
| EEA equivalents | Mandatory ESEF |
| SME listed companies | Allowed but not mandatory |
| Non-EU companies (EU listed) | ESEF required |

### Timeline

| Year | Requirement |
|------|-----------|
| 2020 | Voluntary adoption begins |
| 2021 | Mandatory for annual reports (phased) |
| 2022 | Full mandatory adoption |
| 2024+ | Enhanced requirements (ongoing updates) |

---

## Technical Requirements

### Format: Inline XBRL

ESEF require **Inline XBRL (iXBRL)** bukan plain XBRL:

```
ESEF Filing Structure
├── XHTML document (primary filing)
│   ├── HTML body dengan narrative content
│   └── ix: prefixed elements untuk XBRL facts
└── XBRL taxonomy (IFRS Taxonomy)
    ├── Loaded from ESMA-hosted taxonomy package
    └── Mapped to facts dalam XHTML
```

### Key Technical Requirements

| Requirement | Detail |
|------------|--------|
| **Document format** | XHTML 1.0 (valid HTML5) |
| **Character encoding** | ASCII atau UTF-8 |
| **XBRL namespace** | `ix:` prefixed elements |
| **Taxonomy** | IFRS Taxonomy (ESMA-hosted) |
| **Language** | Report language (EN untuk multilingual) |
| **Compression** | ZIP archive (optional but recommended) |

### IFRS Taxonomy

ESEF menggunakan **IFRS Taxonomy** yang hosted oleh ESMA:

```
ESMA IFRS Taxonomy Package/
├── ifrs-full/                          # Full IFRS taxonomy
│   ├── ifrs-full.xsd                    # Schema
│   ├── ifrs-full_-lab-en.xml           # English labels
│   ├── ifrs-full_cal.xml               # Calculation linkbase
│   ├── ifrs-full_def.xml                # Definition linkbase
│   └── ifrs-full_pre.xml               # Presentation linkbase
└── ifrs-cor/                           # IFRS Conceptual Framework
```

---

## ESMA Filing Checks

ESMA menyediakan **standardized validation checks** untuk ESEF filings:

### Categories

| Category | Checks |
|----------|--------|
| **Document Structure** | Valid XHTML, proper namespace declarations |
| **XBRL Structure** | Valid iXBRL elements, proper nesting |
| **Taxonomy Mapping** | All facts map to IFRS concepts |
| **Calculation** | Sum checks (assets = liabilities + equity) |
| **Labeling** | Required labels present |
| **Units** | Valid units (ISO currency codes) |
| **Attachments** | Required embedded content present |

### Arelle ESEF Plugin

[[Arelle]] ESEF plugin adalah **reference implementation** dari ESMA filing checks:

```bash
# Validate ESEF filing
arelleCmdLine --plugins ESEF --validate esef-filing.xhtml

# With full ESEF checks
arelleCmdLine --plugins ESEF --arelle-validate-esef-full esef-filing.xhtml
```

Checks include:
- Image embedding requirements
- Document reference validation
- Unrecognised content marking
- Font embedding verification
- External reference validation

---

## ESEF Reporting Manual

**URL:** https://www.esma.europa.eu/document/esef-reporting-manual

Comprehensive guide dari ESMA:

### Manual Sections

| Section | Content |
|---------|---------|
| **1. Introduction** | Scope, regulatory framework, timeline |
| **2. Technical Requirements** | XHTML, iXBRL, taxonomy, encoding |
| **3. IFRS Taxonomy** | How to use IFRS taxonomy for ESEF |
| **4. Tagging Requirements** | What must be tagged (primary statements) |
| **5. Calculation Linkbase** | Balance sheet, income statement checks |
| **6. Label Linkbase** | Required labels and languages |
| **7. Definition Linkbase** | Dimensional requirements |
| **8. Transaction Level** | Per-transaction tagging (optional) |
| **9. Quality Assurance** | Pre-filing validation |
| **10. Filing Process** | How to submit to National Competent Authority |

---

## What Must Be Tagged

### Mandatory (Primary Financial Statements)

| Statement | Tagged Elements |
|-----------|-----------------|
| **Balance Sheet** | All line items, Assets, Liabilities, Equity |
| **Income Statement** | All revenue, expense, profit/loss items |
| **Statement of Comprehensive Income** | All OCI items |
| **Cash Flow Statement** | All cash flow categories |
| **Statement of Changes in Equity** | All equity movements |
| **Notes** | Mandatory note disclosures |

### Optional (Extended tagging)

| Level | Description |
|-------|-------------|
| **Block tagging** | Entire sections tagged as text block |
| **Granular tagging** | Individual numbers tagged |

---

## Comparison: ESEF vs IDX

| Aspek | ESEF (EU) | IDX (Indonesia) |
|-------|----------|-----------------|
| **Format** | **Inline XBRL** (mandatory) | Plain XBRL |
| **Taxonomy** | IFRS (single taxonomy) | PSAK-based (8 entry points) |
| **Dimensionality** | Moderate | Minimal |
| **Mandatory scope** | All primary statements | Financial statements |
| **Note tagging** | Comprehensive | Limited (CALK 29 accounts) |
| **Validation** | ESMA Filing Checks | IDX Asersi (15+ sheets) |
| **Viewer** | ESMA tools + Arelle | IDX XBRL Viewer |
| **API access** | Via NCAs | Limited |
| **Extension taxonomy** | Limited | Minimal |
| **iXBRL requirement** | **Mandatory** | Not required |

### Key Insight

IDX bisa belajar dari ESEF evolution:
1. **iXBRL migration path** — IDX mungkin akan add iXBRL support eventually
2. **Extended note tagging** — CALK expansion sudah dilakukan (29 accounts di Taxonomy 2020), bisa diperluas
3. **Validation sophistication** — IDX Asersi adalah simplified version dari ESMA checks

---

## Connection to CSRD / ESRS

ESEF adalah untuk **financial reporting**. Untuk **sustainability reporting**, EU memiliki **ESRS** (European Sustainability Reporting Standards) di bawah **CSRD (Corporate Sustainability Reporting Directive)**:

| Directive | Scope | Format |
|-----------|-------|--------|
| **ESEF** | Financial reporting | Inline XBRL |
| **CSRD/ESRS** | Sustainability/ESG | **XBRL for ESRS** (new requirement) |

**ESRS XBRL** adalah format baru untuk sustainability data:
- Mandatory untuk large companies
- Using **IFRS Sustainability Standards** taxonomy
- Filing via digital reporting portal

---

## Related

- [[Inline-XBRL]] — iXBRL specification
- [[XBRL-International]] — Standards organization
- [[Indonesia-Stock-Exchange-IDX]] — IDX comparison
- [[EDINET]] — Japan comparison
- [[SEC-XBRL]] — US comparison
- [[Formula-Asersi-XBRL]] — Formula validation
- [[XBRL-Global-Taxonomy]] — Global taxonomy comparison
- [[Arelle]] — ESEF validation tool

## Sources

- [ESMA ESEF](https://www.esma.europa.eu/regulation/post-trading/esef)
- [ESEF Reporting Manual](https://www.esma.europa.eu/document/esef-reporting-manual)
- [Arelle ESEF](https://arelle.readthedocs.io/en/latest/esef.html)
