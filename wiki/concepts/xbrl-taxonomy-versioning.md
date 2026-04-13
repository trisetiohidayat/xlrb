---
title: XBRL Taxonomy Versioning
date: 2026-04-12
tags: [xbrl, versioning, taxonomy, changes, migration, updates]
sources: [xbrl-international-web]
links: [[XBRL]], [[Indonesia-Stock-Exchange-IDX]], [[IDX-Taxonomy-2020], [Formula-Asersi-XBRL], [Arelle]]
---

# XBRL Taxonomy Versioning

**Summary:** XBRL Taxonomy Versioning adalah standardized report yang mendokumentasikan perubahan antara 2 versi taxonomy. IDX Taxonomy 2014 → 2020 migration adalah contoh nyata. Understanding versioning critical bagi companies yang harus adaptasi ke taxonomy baru tanpa kehilangan historical comparability.

## Overview

XBRL taxonomy **evolves** — regulator update taxonomy secara berkala untuk:
- Reflect new accounting standards (PSAK/IFRS changes)
- Add new disclosure requirements
- Fix errors atau ambiguities
- Improve concept definitions
- Add new industry coverage

**Versioning** memastikan:
1. **Companies** bisa adaptasi perubahan tanpa chaos
2. **Historical data** tetap comparable
3. **Regulators** bisa track taxonomy evolution
4. **Analysts** memahami impact perubahan

---

## XBRL Versioning Report

### What It Is

XBRL Versioning Report adalah **standardized document** yang:
- Compares two taxonomy versions
- Lists all changes between versions
- Categorizes changes by type and impact
- Maps old concepts to new concepts

### Standard

- **XBRL Versioning 1.0** — Specification for versioning reports
- Uses Versioning Linkbase (part of Dimensions spec)
- [[Arelle]] supports versioning report generation

### Change Categories

| Category | Description | Example |
|----------|-------------|---------|
| **New concept** | Concept added in new version | New PSAK 72 revenue concept |
| **Deleted concept** | Concept removed | Deprecated J-GAAP concept |
| **Renamed concept** | Label changed | "Laba Bersih" → "Laba Tahun Berjalan" |
| **Moved concept** | Location in hierarchy changed | From Assets to Liabilities |
| **Type changed** | Data type altered | String → Decimal |
| **Calculation changed** | Sum relationships modified | New subtotal added |
| **Definition changed** | Parent-child relationship changed | New dimension added |

---

## IDX Taxonomy Versioning: 2014 → 2020

### Key Changes

| Area | IDX Taxonomy 2014 | IDX Taxonomy 2020 | Impact |
|------|-------------------|-------------------|--------|
| **PSAK basis** | PSAK lama | PSAK baru (IFRS-aligned) | New concepts for IFRS-aligned accounts |
| **CALK coverage** | Basic | 29 CALK accounts added | Significantly more note disclosures tagged |
| **Industry coverage** | Basic | Enhanced | Better coverage for specialized industries |
| **Calculation links** | Basic | More comprehensive | Better validation |
| **Labels** | ID only | ID + IFRS equivalent | Easier mapping for IFRS users |

### Migration Considerations

For companies filing under IDX Taxonomy 2020:

```
Before Filing Under 2020
1. Review taxonomy changes (new vs old concepts)
2. Update account-to-tag mapping in accounting system
3. Train staff on new PSAK-aligned concepts
4. Validate with IDX Formula Asersi (updated)
5. Maintain historical comparability notes
6. Submit and verify
```

### What Changes for Filers

| Item | Impact |
|------|--------|
| **New tags** | Some accounts now have new/more specific tags |
| **CALK tags** | 29 new CALK accounts must be tagged |
| **Formula asersi** | Validation rules updated (may catch new issues) |
| **Historical comparison** | Old filings remain in 2014 taxonomy |

---

## Versioning Report Structure

### Conceptual Structure

```
Versioning Report (TwoTaxonomies DTS-A → DTS-B)
├── Header
│   ├── DTS-A (From taxonomy)
│   └── DTS-B (To taxonomy)
├── New Concepts (in B, not in A)
│   ├── Concept name
│   ├── Definition
│   └── Suggested replacement
├── Deleted Concepts (in A, not in B)
│   ├── Concept name
│   └── Reason for deletion
├── Renamed Concepts
│   ├── Old label → New label
│   └── Concept ID unchanged
├── Moved Concepts
│   ├── Concept
│   └── Old location → New location
└── Calculation Changes
    ├── New calculation arcs
    └── Removed calculation arcs
```

### Arelle Versioning Report

```bash
# Generate versioning report
arelleCmdLine --plugins Versioning \
  --file "idx-taxonomy-2020.zip" \
  --compare "idx-taxonomy-2014.zip" \
  --output "versioning-report.xml"

# Compare two DTSes
arelleCmdLine --versioning \
  --source-dts taxonomy-v1 \
  --target-dts taxonomy-v2 \
  --output versioning-report.html
```

---

## Global Taxonomy Versioning Examples

### SEC US GAAP Taxonomy Updates

| Year | Major Changes |
|------|--------------|
| 2024 | New ESG disclosure concepts |
| 2023 | Update for new SEC rules |
| 2022 | IFRS 17 insurance concepts |
| 2021 | Taxonomy improvements |

SEC publishes annual update with:
- Change log
- New concepts
- Deleted concepts
- Effective date

### ESEF IFRS Taxonomy Updates

ESMA updates IFRS Taxonomy untuk:
- New IFRS standards
- Amendments to existing IFRS
- Conceptual Framework changes

### IDX Taxonomy Updates

IDX hasn't published regular update schedule:
- 2014 → Initial taxonomy
- 2020 → Major revision (PSAK convergence)

**Gap identified:** IDX could benefit dari **regular versioning process** seperti SEC publishes.

---

## Versioning Challenges

### 1. Historical Comparability

**Problem:** Same economic concept tagged differently across years.

```
Year 2014: Revenue tagged as "OperatingRevenue"
Year 2020: Revenue tagged as "RevenueFromContractsWithCustomers"

Both are "Revenue" but technically different concepts.
```

**Solution:** Versioning reports map old → new concepts.
Analysts build mapping tables for comparison.

### 2. Dual-Taxonomy Filing

Some markets require:
- Historical filings in old taxonomy
- New filings in new taxonomy
- Comparison across versions

### 3. Company Extension Taxonomy

SEC allows companies to add **custom extension concepts**:
- Company-specific tags
- Must follow naming conventions
- Can create comparability issues

### 4. Formula Assertions Versioning

When taxonomy changes, formula assertions may:
- Need updating for new concepts
- Catch different errors in new version
- Require new validation rules

---

## Best Practices

### For Companies

```
□ Review taxonomy versioning reports sebelum filing
□ Update mapping tables dari sistem akuntansi
□ Test dengan sample filing sebelum full submission
□ Maintain documentation of tagging decisions
□ Train accounting staff on new taxonomy concepts
□ Verify historical data bisa tetap compared
□ Submit early to allow time for corrections
```

### For Analysts

```
□ Obtain versioning reports untuk taxonomies used
□ Build concept mapping tables for comparison
□ Account for new/deleted concepts dalam analysis
□ Use XBRL viewer untuk inspect both versions
□ Flag potential comparability issues
□ Track taxonomy evolution over time
```

### For Regulators

```
□ Publish taxonomy versioning reports
□ Maintain clear effective dates
□ Provide migration guidance
□ Update formula asersi untuk new taxonomy
□ Monitor filings untuk concept mapping errors
```

---

## Related

- [[Indonesia-Stock-Exchange-IDX]] — IDX taxonomy versioning
- [[IDX-Taxonomy-2020]] — Latest IDX taxonomy
- [[Formula-Asersi-XBRL]] — Formula validation
- [[Arelle]] — Versioning report generation
- [[XBRL-Global-Taxonomy]] — Global taxonomy landscape

## Sources

- [XBRL International](https://www.xbrl.org/)
- [SEC US GAAP Taxonomy](https://www.sec.gov/ixviewer/)
- [ESMA IFRS Taxonomy](https://www.esma.europa.eu/)
