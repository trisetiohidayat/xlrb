---
title: XBRL Data Quality Issues
date: 2026-04-12
tags: [xbrl, data-quality, problems, challenges, validation, accuracy]
sources: [xbrl-international-web]
links: [[XBRL]], [[Formula-Asersi-XBRL], [Indonesia-Stock-Exchange-IDX], [IDX-Taxonomy-2020], [Arelle]]
---

# XBRL Data Quality Issues

**Summary:** XBRL promise automated data quality through standardized tags, but reality shows widespread data quality problems: incorrect concept mapping, inconsistent units, dimensional errors, calculation imbalances, and restatement frequency. Formula assertions help but don't eliminate issues. Studies consistently show 5-15% of XBRL filings contain material errors.

## Overview

XBRL seharusnya **improve data quality** through:
- Standardized tags (no free-form entry)
- Automated validation (formula assertions)
- Consistent taxonomy (uniform concept definitions)

**Tapi realitanya:** Data quality issues persist. Research consistently finds significant error rates in XBRL filings globally.

---

## Global Error Rates

| Study / Source | Market | Error Rate | Notes |
|---------------|--------|-----------|-------|
| SEC Staff Analysis | US | 5-12% | Material errors found in SEC filings |
| Duke University Study | US | ~8% | Calculation inconsistencies |
| EDINET Analysis | Japan | ~5% | Incorrect concept mapping |
| IDX Internal Review | Indonesia | ~10% | Formula asersi violations |
| Various Academic | Global | 5-15% | Across multiple markets |

---

## Common XBRL Data Quality Issues

### 1. Incorrect Concept Mapping

**Problem:** Facts tagged dengan concept yang salah.

```
Example:
Company reports "Total Revenue" but tags it as "Operating Revenue"
or tags "Gross Profit" using the "Net Income" concept.

Impact: Data aggregated or compared incorrectly.
```

**Causes:**
- Taxonomy complexity (similar-sounding concepts)
- Accountant tidak familiar dengan taxonomy nuances
- No auto-mapping dari sistem akuntansi

### 2. Calculation Imbalance

**Problem:** Arithmetic relationships tidak balance.

```
Example (XBRL 2.1 rule violation):
Assets = 1,000,000
Liabilities = 400,000
Equity = 500,000  ← Should be 600,000

Calculation linkbase: Assets = Liabilities + Equity
This filing violates that constraint.
```

**IDX Asersi detects:** Neraca ↔ CALK consistency
**[[Arelle]] detects:** `ValidateXbrlCalcs` failures

### 3. Context Errors

**Problem:** Wrong context untuk facts.

```
Example:
Revenue tagged with "as-of" instant context (wrong)
Should be "duration" context for the reporting period.

Balance sheet items → instant context
Income items → duration context
```

**Common mistakes:**
- Duration items tagged as instant (and vice versa)
- Wrong entity segment
- Wrong dimensional members

### 4. Unit Errors

**Problem:** Wrong atau missing units.

```
Example:
Revenue = 1000000  (tagged as USD)
Actual: 1,000,000 IDR

Impact: Data scaled incorrectly in aggregation.
```

**Required:** Valid unitref pointing to ISO currency or valid measure.

### 5. Dimensional Errors

**Problem:** Incorrect dimensional taxonomy usage (SEC/US GAAP).

```
Example:
Revenue by Segment tagged with wrong axis:
Should be: [us-gaap:RevenueBySegmentAxis]
Tagged as: [us-gaap:ProductRevenueAxis]  ← Wrong axis

Impact: Data appears under wrong category in analysis.
```

### 6. Missing Required Facts

**Problem:** Required concepts tidak submitted.

```
Example:
10-K filing missing "Earnings Per Share" fact.
SEC requires: All primary line items must be present.

Impact: Incomplete financial picture.
```

### 7. Duplicate Facts

**Problem:** Same fact submitted multiple times.

```
Example:
Revenue submitted twice:
<rev:Revenue contextRef="ctx-2023">1000</rev:Revenue>
<us-gaap:Revenue contextRef="ctx-2023">1000</us-gaap:Revenue>

Different concepts = OK
Same concept, same context = DUPLICATE (error)
```

**Arelle Fact Deduplication plugin** detects this.

### 8. Label/Text Errors

**Problem:** Human-readable labels tidak match XBRL facts.

```
Example:
Fact shows: Net Income = 100,000
Label: "Gross Profit"  ← Label doesn't match fact

Should be consistent across instance.
```

---

## IDX-Specific Issues

### Formula Asersi Violations

[[Formula-Asersi-XBRL]] di IDX Taxonomy validates:

| Assertion | Checks |
|-----------|--------|
| Asset consistency | Total assets = komponen assets |
| Liability consistency | Total liabilities = komponen liabilities |
| Equity consistency | Equity = assets - liabilities |
| Revenue consistency | Total revenue ≥ component revenues |
| CALK linkage | CALK disclosures consistent dengan primary statements |

**Common violations:**
- Total assets ≠ sum of asset components
- Revenue tidak consistent dengan CALK note
- Equity equation violated (assets ≠ liabilities + equity)

### Causes di Indonesia

1. **Taxonomy complexity** — PSAK baru (IFRS-aligned) taxonomy 2020
2. **Mapping errors** — Sistem akuntansi lokal ke taxonomy tags
3. **Human error** — Manual tagging introduces errors
4. **Software limitations** — Some filing software tidak validate thoroughly

---

## Academic Research Findings

### SEC XBRL Data Quality

Research oleh Duke University's Capital Markets Research Center:

> *"We find that approximately 8% of XBRL filings contain calculation inconsistencies... investors using XBRL data without validation may be misled."*

Key findings:
- Calculation errors paling umum
- Most errors are **immaterial** but some are material
- Companies with errors tend to be smaller/less sophisticated
- Error rates decrease over time as filers gain experience

### Japan EDINET Studies

Analysis of EDINET XBRL filings found:
- ~5% filings with concept mapping errors
- Most common: using parent concept instead of specific child concept
- Dimensional errors in segment reporting

---

## Impact of Data Quality Issues

### For Investors/Analysts

| Impact | Description |
|--------|-------------|
| **Wrong valuation** | Key metrics computed incorrectly |
| **Misleading comparison** | Cross-company comparisons invalid |
| **Incomplete data** | Missing facts create gaps |
| **API errors** | Automated data collection fails |

### For Regulators

| Impact | Description |
|--------|-------------|
| **Enforcement burden** | Must detect and correct errors |
| **Market quality** | Poor data undermines market efficiency |
| **Investor protection** | Investors may be misled |

### For Companies

| Impact | Description |
|--------|-------------|
| **Restatement** | Must refile corrected XBRL |
| **Notasi Khusus** | BEI may apply notation (L) for non-compliance |
| **Reputational** | Data quality visible to market |

---

## Solutions and Mitigation

### 1. Formula Assertions (Regulatory)

IDX Formula Asersi: 15+ validation sheets
SEC EFM: 500+ validation rules
ESEF Filing Checks: Comprehensive validation

```xml
<!-- XBRL Formula assertion example -->
<assertion id="total-assets-eq"
          absoluteAcceptanceRadius=".01"
          evaluatesTo="xs:boolean">
  <description>Total Assets must equal sum of asset components</description>
  <variable name="totalAssets" concept="totalAssets"/>
  <variable name="currentAssets" concept="currentAssets"/>
  <variable name="nonCurrentAssets" concept="nonCurrentAssets"/>
  <test>
    ($totalAssets - $currentAssets - $nonCurrentAssets) le 0.01
  </test>
</assertion>
```

### 2. Pre-filing Validation (Software)

Companies should validate sebelum submit:
- Use [[Arelle]] untuk pre-validation
- Check calculation balance
- Verify context correctness
- Validate units

### 3. XBRL Viewer Inspection

Regulators menyediakan viewer:
- [[Indonesia-Stock-Exchange-IDX]] — IDX XBRL Viewer
- EDINET Viewer (Japan)
- SEC IX Viewer

### 4. Fact Deduplication

[[Arelle]] Fact Deduplication plugin:
- Detects duplicate facts
- Identifies which fact should be kept
- Reports inconsistencies

### 5. Ongoing Monitoring

Regulators monitor submissions:
- BEI: Automated formula validation via IDXnet
- SEC: EFM validation + periodic review
- ESMA: ESEF filing checks

---

## Best Practices for Filers

```
XBRL Filing Quality Checklist
□ Map accounts BEFORE filing — understand taxonomy
□ Validate with Arelle BEFORE submitting
□ Check all calculation equations balance
□ Verify context types (instant vs duration)
□ Confirm units are correct
□ Run formula assertions
□ Use XBRL Viewer to inspect output
□ Cross-check XBRL numbers vs source financial statements
□ Train accounting staff on taxonomy concepts
□ Document tag decisions for audit trail
□ Review updates to taxonomy before each filing
```

---

## Related

- [[XBRL]] — Core concept
- [[Formula-Asersi-XBRL]] — Formula validation
- [[Indonesia-Stock-Exchange-IDX]] — IDX validation
- [[IDX-Taxonomy-2020]] — Taxonomy used for validation
- [[Arelle]] — Validation tools
- [[Notasi-Khusus]] — BEI notation for non-compliance

## Sources

- Duke Capital Markets Research Center — XBRL Data Quality Studies
- SEC EDGAR XBRL Validation
- ESMA ESEF Filing Checks Documentation
- Academic papers on XBRL data quality (various)
