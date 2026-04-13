---
title: XBRL International Comparison — SEC vs ESEF vs EDINET vs IDX
date: 2026-04-12
tags: [xbrl, comparison, global, sec, esef, edinet, idx, regulatory, taxonomy]
sources: [xbrl-international-web]
links: [[XBRL]], [[SEC-XBRL]], [[ESEF]], [[EDINET]], [[Indonesia-Stock-Exchange-IDX]], [[XBRL-Global-Taxonomy]]
---

# XBRL International Comparison — SEC vs ESEF vs EDINET vs IDX

**Summary:** Perbandingan komprehensif empat sistem XBRL utama — SEC (US), ESEF (EU), EDINET (Japan), dan IDX (Indonesia). Setiap jurisdiction mengadopsi XBRL secara berbeda: format (iXBRL vs plain), taxonomy scope (500–20,000 concepts), API access (public REST vs file-only), dan regulatory enforcement. EDINET adalah reference model terbaik untuk Indonesia karena kesamaan geography dan regulatory maturity.

---

## Overview Matrix

| Dimension | SEC (US) | ESEF (EU) | EDINET (Japan) | IDX (Indonesia) |
|-----------|----------|-----------|----------------|-----------------|
| **Format** | iXBRL (mandatory) | iXBRL (mandatory) | Plain XBRL | Plain XBRL |
| **Taxonomy** | US GAAP | IFRS | J-GAAP + IFRS | PSAK-based |
| **Scale** | ~20,000 concepts | ~5,000 concepts | ~15,000 concepts | ~500 concepts |
| **Entry Points** | Industry + custom | Single IFRS | Multiple | 8 industries |
| **API Access** | Full REST/JSON API | File download only | Public JSON API | None (manual upload) |
| **Viewer** | IX Viewer (sec.gov) | ESMA tools | EDINET viewer | IDX viewer |
| **Formula** | EFM rules (~500+) | ESEF rules | Advanced | IDX Asersi (15+ sheets) |
| **Dimensions** | Extensive | Moderate | Extensive | Minimal |
| **Digital Signature** | None | XAdES-A mandatory | None | None |
| **Filing Frequency** | Quarterly + annual | Annual only | Quarterly + annual | Quarterly + annual |
| **Start Year** | 2009 (phased) | 2020 | 2008 | 2012/2015 |
| **ESG Taxonomy** | SEC climate disclosure | ESRS (IFRS-S) | Listed disclosures | Text only (SEOJK 16/2025) |

---

## Format: Inline XBRL vs Plain XBRL

### Why iXBRL Matters

Inline XBRL embeds XBRL tags directly into HTML — both human-readable (in browser) dan machine-readable (for extraction):

```html
<!-- iXBRL: tags embedded in HTML -->
<span id="fakt-KeuntunganDespuésPajak"
      xmlns:ix="http://www.xbrl.org/2008/inlineXBRL"
      ix:format="ixt-sec:numwordsEn">
  The Company reported net income of
  <ix:nonFraction id="f_1" name="idx:NetIncome" scale="6" sign="(">
    1,234
  </ix:nonFraction>
  million rupiah...
</span>
```

### Jurisdiction Breakdown

| Jurisdiction | iXBRL Status | Since |
|--------------|-------------|-------|
| **SEC (US)** | Mandatory for 10-K/10-Q | 2009 |
| **ESEF (EU)** | Mandatory for all EU listed | 2020 |
| **UK** | Mandatory | 2023 |
| **Singapore (SGX)** | Exploring | Pilot |
| **Japan (EDINET)** | Plain XBRL only | — |
| **Indonesia (IDX)** | Plain XBRL only | — |

**Indonesia implication:** No iXBRL announcement dari IDX. Unless regulatory change, companies harus maintain dual format (plain XBRL for submission + HTML for human-readable publication).

---

## Taxonomy Scale Comparison

```
TAXONOMY SCALE COMPARISON
│
├── SEC US GAAP Taxonomy
│   └── ~20,000+ concepts (largest globally)
│       ├── US-GAAP core
│       ├── Industry-specific modules (100+)
│       ├── SRT (Securities)
│       └── DEI extensions
│
├── EDINET J-GAAP + IFRS
│   └── ~15,000 concepts
│       ├── Japanese GAAP concepts
│       ├── IFRS-converged concepts
│       └── Industry extensions
│
├── ESEF IFRS Taxonomy
│   └── ~5,000 concepts
│       ├── IFRS full standards
│       ├── ESRS (Sustainability)
│       └── Industry extensions
│
└── IDX Taxonomy 2020
    └── ~500 concepts (smallest)
        ├── PSAK-IFRS aligned
        ├── 8 entry point modules
        └── 29 CALK accounts
```

### Concept Density by Jurisdiction

| Jurisdiction | Concepts | Annual Updates | Extension Allowed |
|--------------|----------|---------------|-------------------|
| SEC | ~20,000 | Annual (Oct release) | Yes (very common) |
| EDINET | ~15,000 | Annual | Yes (common) |
| ESEF | ~5,000 | Annual (IFRS) | Limited |
| IDX | ~500 | Irregular (2014→2020) | No |

**Indonesia gap:** IDX taxonomy relative smallness reflects PSAK basis (not full IFRS). As PSAK converges to IFRS fully, taxonomy may expand. Formula Asersi helps compensate for smaller taxonomy.

---

## API Access Comparison

### SEC EDGAR — Full Public API

```bash
# No authentication required
# Rate limit: 10 req/sec

# Get company facts in JSON
curl "https://data.sec.gov/api/xbrl/companyfacts/CIK0000012345.json" \
  -H "User-Agent: MyBot/1.0" \
  -o company_facts.json

# Get submissions list
curl "https://data.sec.gov/api/xbrl/company-submissions/CIK0000012345.json" \
  -H "User-Agent: MyBot/1.0"

# Get taxonomy concept
curl "https://data.sec.gov/api/xbrl/taxonomy" \
  -H "User-Agent: MyBot/1.0"
```

**Output:** Structured JSON, no HTML parsing needed.

### EDINET API — JSON API with Key

```python
import requests

# Get API key from: https://api.edinet-jsws.afg.jp/
API_KEY = "your-api-key"

# Search for documents
url = "https://api.edinet-jsws.afg.jp/api/v2/documents.json"
params = {
    "date": "2024-01-01",
    "publisher": "TSE",
    "form": "020000",  # Annual financial reports
}
headers = {"X-Api-Key": API_KEY}

response = requests.get(url, params=params, headers=headers)
documents = response.json()["results"]
```

**Output:** JSON document metadata + XBRL/JP4/Gyoseisho downloads.

### IDX — No API

| IDX | SEC |
|-----|-----|
| Manual upload via IDXnet portal | Programmatic REST API |
| No XBRL data download | Full JSON facts API |
| Stock Screener (web only) | Company Facts API |
| No third-party ecosystem | 100+ third-party tools |

**This is Indonesia's CRITICAL gap.** Without API:
- No automated data pipelines
- Third-party analytics market cannot develop
- No AI/ML ingestion without manual scraping
- No real-time market monitoring

---

## Filing Workflow Comparison

### SEC Filing Flow

```
1. Prepare filing (Workiva or internal)
2. Tag facts with US GAAP taxonomy
3. Generate iXBRL instance
4. Run EFM validation (~500 rules)
5. Sign filing (no digital sig required)
6. Submit via EDGAR (EFW/EFS systems)
7. SEC auto-validates
8. Public in ~1 hour via EDGAR API
9. Available in IX Viewer immediately
```

### ESEF Filing Flow

```
1. Prepare IFRS consolidated statements
2. Tag facts with IFRS Taxonomy
3. Generate iXBRL (XHTML with ix: elements)
4. Run ESEF validation (ESMA plugin)
5. Apply XAdES-A digital signature (mandatory)
6. Package as ZIP (single doc)
7. Submit via national regulator portal
8. ESMA validates (DPM validation)
9. Published in ESMA database
10. Consumed via xBRL-JSON or database
```

### IDX Filing Flow

```
1. Download IDX Taxonomy 2020
2. Select entry point (8 industries)
3. Generate schema (.xsd)
4. Tag facts from financial statements
5. Run formula asersi validation
6. Package ZIP (.xbrl + .xsd)
7. Login to IDXnet portal (manual)
8. Upload ZIP file (manual)
9. BEI validates (Arelle + formula asersi)
10. Published on IDX XBRL Viewer
11. Available in Stock Screener
```

**Key difference:** SEC/EDINET are automated/programmatic; IDX is manual/web-based.

---

## Validation Complexity Comparison

### Validation Rules by Jurisdiction

| Jurisdiction | Rules | Type | Enforcement |
|--------------|-------|------|-------------|
| **SEC (EFM)** | ~500+ | XBRL 2.1 + EFM-specific | Automatic (rejection) |
| **ESEF** | ~100+ | XBRL 2.1 + ESEF-specific | Automatic (rejection) |
| **EDINET** | ~200+ | XBRL 2.1 + J-GAAP rules | Automatic (rejection) |
| **IDX** | ~50+ | XBRL 2.1 + Formula Asersi | Automatic + manual review |

### Formula Assertion Coverage

| Jurisdiction | Consistency | Existence | Value |
|--------------|------------|-----------|-------|
| **SEC (EFM)** | Yes | Yes | Yes (limited) |
| **ESEF** | Yes | Yes | Yes (limited) |
| **EDINET** | Yes | Yes | Yes |
| **IDX** | Yes (calculation link) | Yes (asersi) | Yes (asersi, extensive) |

**IDX Formula Asersi strength:** Despite smaller taxonomy, IDX formula asersi is more extensive than SEC/ESEF for financial ratios and cross-statement checks (15+ validation sheets).

---

## Regulatory Timeline

```
XBRL ADOPTION TIMELINE
│
├── 2005 — XBRL 2.1 Specification finalized
├── 2008 — Japan (EDINET) launches plain XBRL
├── 2009 — SEC pilot program (iXBRL)
├── 2011 — SEC: all filers mandatory
├── 2012 — Indonesia (IDX): pilot program
├── 2014 — IDX Taxonomy 2014 released
├── 2015 — Indonesia: 95% compliance mandatory
├── 2019 — ESEF regulation adopted (EU)
├── 2020 — ESEF mandatory (EU listed, annual only)
├── 2020 — IDX Taxonomy 2020 (PSAK-IFRS convergence)
├── 2021 — UK Companies House iXBRL mandate
├── 2023 — UK mandatory iXBRL for all
├── 2024 — OIM (xBRL-JSON) becomes REC
└── 2026 — Indonesia: still plain XBRL, no API
```

---

## EDINET as Reference Model for Indonesia

EDINET adalah reference model terbaik untuk Indonesia karena:

### Why EDINET > SEC for Indonesia

| Factor | SEC | EDINET | IDX |
|--------|-----|--------|-----|
| **Geography** | US (far) | Asia-Pacific (near) | Target |
| **Taxonomy basis** | US GAAP (unique) | J-GAAP + IFRS (closer to PSAK) | PSAK-based |
| **Regulatory maturity** | High | High | Medium |
| **API model** | REST/JSON | REST/JSON | None |
| **Format** | iXBRL | Plain XBRL | Plain XBRL |
| **Similarity to IDX** | Medium | High | — |

### EDINET Key Features Indonesia Should Adopt

```
EDINET BEST PRACTICES FOR INDONESIA:
│
├── 1. Public XBRL API
│   ├── Document metadata API (free)
│   ├── XBRL instance download API
│   └── Real-time search and filter
│
├── 2. Structured Taxonomy
│   ├── Regular annual updates
│   ├── Industry-specific modules
│   └── IFRS-converged concepts
│
├── 3. Advanced Validation
│   ├── Real-time formula checking
│   ├── Pre-submission validation API
│   └── Clear error messages
│
├── 4. Multi-format Output
│   ├── Plain XBRL (submission)
│   ├── HTML viewer
│   └── JSON facts (for consumption)
│
└── 5. Developer Ecosystem
    ├── API documentation (public)
    ├── Sandbox environment
    └── Third-party tool support
```

---

## Indonesia-Specific Recommendations

Based on gap analysis, Indonesia should prioritize:

```
INDONESIA XBRL MODERNIZATION PRIORITY MATRIX
│
├── CRITICAL (implement immediately):
│   ├── 1. Public XBRL API (based on EDINET model)
│   ├── 2. OIM JSON export for API responses
│   └── 3. Pre-filing validation API (programmatic)
│
├── HIGH (implement within 2 years):
│   ├── 4. iXBRL pilot (large-cap companies)
│   ├── 5. Annual taxonomy versioning cycle
│   └── 6. Digital signature readiness
│
├── MEDIUM (implement within 5 years):
│   ├── 7. Full ESEF-equivalent validation
│   ├── 8. ESG XBRL taxonomy (SEOJK 16/2025)
│   └── 9. Third-party developer portal
│
└── LOW (long-term):
    ├── 10. Blockchain anchoring pilot
    └── 11. Cross-border ASEAN harmonization
```

---

## Related

- [[SEC-XBRL]] — US SEC XBRL detail
- [[ESEF]] — EU Single Electronic Format
- [[EDINET]] — Japan EDINET detail
- [[Indonesia-Stock-Exchange-IDX]] — Indonesia context
- [[XBRL-Global-Taxonomy]] — Global taxonomy comparison
- [[XBRL-Data-Consumption]] — How data is consumed
- [[XBRL-Pipeline-Synthesis]] — Strategic pipeline recommendations

## Sources

- [SEC EDGAR API](https://www.sec.gov/developer)
- [EDINET API Documentation](https://api.edinet-jsws.afg.jp/)
- [ESEF Regulation](https://www.esma.europa.eu/)
- [IDX XBRL](https://www.idx.co.id/)
