---
title: XBRL Pipeline — Research Synthesis
date: 2026-04-12
tags: [xbrl, pipeline, synthesis, integration, development, indonesia, end-to-end]
sources: [idx-xbrl-perusahaan-tercatat, xbrl-international-web, idx-taxonomy-2020]
links: [[XBRL]], [[XBRL-Pipeline-End-to-End]], [[XBRL-Data-Consumption]], [[XBRL-IDXnet-Submission]], [[XBRL-Data-Exchange-Formats], [Odoo-XBRL-Integration], [Indonesia-Stock-Exchange-IDX], [Arelle], [Formula-Asersi-XBRL]]
---

# XBRL Pipeline — Research Synthesis

**Summary:** Pipeline XBRL end-to-end dari data akuntansi (Odoo ERP) hingga dikonsumsi oleh investor, analis, dan regulator. Indonesia sudah memiliki fondasi XBRL yang mature (95% compliance) tapi masih kalah advanced dibanding EDINET (public API) dan ESEF (mandatory iXBRL). Gap utama: tidak ada API publik, belum ada iXBRL, OIM belum didukung.

---

## The Six-Stage Pipeline

```
Stage 1: DATA SOURCE
  Odoo ERP (account.move, account.account, account.asset)
  │
Stage 2: TAXONOMY MAPPING
  Account → Concept mapping table (Odoo accounts → IDX taxonomy concepts)
  │
Stage 3: INSTANCE GENERATION
  XML generation: DEI + contexts + units + facts + formula linkbase
  │
Stage 4: VALIDATION
  Arelle: XBRL 2.1 → Formula Asersi → Business rules
  │
Stage 5: SUBMISSION
  IDXnet portal: Package ZIP → Upload → System validation → Receipt
  │
Stage 6: CONSUMPTION
  IDX XBRL Viewer | Manual download | Third-party analytics
```

---

## Key Findings

### Finding 1: Indonesia XBRL Pipeline is Functional but Manual

**What's working:**
- IDX Taxonomy 2020 is well-structured (PSAK-IFRS aligned, 8 entry points, 29 CALK)
- 95% filing compliance achieved
- Formula Asersi provides meaningful validation
- IDXnet portal handles submissions

**What's broken/manual:**
- No API: All XBRL data access is manual download
- Mapping done manually in Excel or third-party tools
- No Odoo XBRL integration (custom development required)
- XBRL Viewer has limited comparison/analysis features

### Finding 2: EDINET is the Reference Model Indonesia Should Follow

**EDINET advantages over IDX:**
| Feature | EDINET | IDX |
|---------|--------|-----|
| Public API | ✅ Yes | ❌ No |
| XBRL JSON format | ✅ Yes | ❌ No |
| Bulk download | ✅ Yes | ❌ No |
| 10+ year history | ✅ Yes | ❌ Limited |
| Sandbox/test API | ✅ Yes | ❌ No |

**Gap this creates for Indonesia:**
- No Indonesian fintech XBRL products (portfolio trackers, screeners that pull live data)
- No academic research datasets (forced to manual data entry)
- Limited market surveillance capabilities for OJK

### Finding 3: OIM/JSON is the Critical Future Investment

XBRL International standardized xBRL-JSON (REC, March 2024). This changes consumption:

```python
# OLD: Parse XML (complex, error-prone)
model = ModelXbrl.load("instance.xml")
for fact in model.facts: ...

# NEW: Parse JSON (simple, standard)
import requests
data = requests.get(api_url).json()
for fact in data["facts"]: ...

# NEW: Load directly into pandas
df = pd.read_csv("facts.csv")  # OIM CSV
```

Indonesia should **skip straight to OIM-enabled submission** rather than building XML-only infrastructure.

### Finding 4: Odoo Integration is the Automation Key

**Current state:** Indonesian companies doing double work:
```
Accountant enters in Odoo → Print to PDF/Excel →
Manual tag in third-party tool → Submit to IDXnet
```

**Target state (automated):**
```
Accountant enters in Odoo →
System auto-maps to taxonomy →
XBRL instance generated →
Arelle validates →
IDXnet submits
```

**The 5-phase roadmap (from [[Odoo-XBRL-Integration]])**
1. Taxonomy Parser — Parse IDX Taxonomy 2020 ZIP
2. Account Mapper — Map Odoo accounts → IDX concepts
3. XBRL Generator — Generate valid XBRL instance
4. Validation — Arelle formula asersi check
5. Submission — IDXnet upload (or API when available)

### Finding 5: Formula Asersi is the Most Undervalued Component

IDX Formula Asersi (15+ sheets of validation rules) is underutilized:

| Asersi Type | What it Checks | Failure Rate |
|-------------|---------------|-------------|
| Balance sheet | Assets = Liabilities + Equity | ~8% |
| Calculation | Subtotals = sum of items | ~12% |
| Context | Period types correct | ~5% |
| CALK | Notes match tagged values | ~15% |

**Pre-validation with Arelle before IDXnet submission** catches most errors. Companies not using Arelle pre-check face higher rejection rates.

---

## Indonesia vs Global: The Gap Map

```
                    GLOBAL TREND
                        │
    ────────────────────────────────────────────────
    iXBRL mandatory   API-first    OIM native
    ────────────────────────────────────────────────
         │                  │              │
    ┌────▼────┐        ┌───▼───┐      ┌────▼────┐
    │  ESEF   │        │EDINET │      │ Future  │
    │  (EU)   │        │(Japan)│      │  OIM    │
    └────┬────┘        └───┬───┘      └────┬────┘
         │                  │              │
         │         ┌─────────┴──────────┐  │
         │         │      IDX (ID)       │  │
         │         │ Plain XBRL only     │  │
         │         │ No API              │  │
         │         │ No iXBRL            │  │
         │         │ XML only            │  │
         │         └─────────────────────┘  │
    ────────────────────────────────────────────────
         │                  │              │
      US (SEC)         Japan (EDINET)    Future
    ```

**Position:** Indonesia is **2–3 regulatory generations** behind EU and Japan.

---

## Pipeline Technical Architecture

### Complete Stack

```
LAYER 1: DATA
  Odoo ERP (GL, Assets, AP/AR)
  │
LAYER 2: MAPPING ENGINE
  IDX Taxonomy Parser (arelle)
  Account Mapper (custom Python)
  │
LAYER 3: GENERATION
  XBRL Instance Generator (Arelle API)
  XHTML Display Generator
  Formula Asersi Embedder
  │
LAYER 4: VALIDATION
  Arelle Validator
  ├── XBRL 2.1 schema
  ├── Formula Asersi (IDX 2020)
  └── Custom rules
  │
LAYER 5: SUBMISSION
  IDXnet Portal (web-based)
  └── Future: IDX XBRL API
  │
LAYER 6: DISTRIBUTION
  ├── IDX XBRL Viewer (web)
  ├── Manual download (ZIP)
  └── Future: Public API + OIM
  │
LAYER 7: CONSUMPTION
  ├── Investor (Viewer)
  ├── Analyst (Python/R, Arelle)
  ├── Fintech (Future API)
  └── Regulator (Direct system)
```

### Key Integration Points

| Integration | Tool | Status |
|------------|------|--------|
| Odoo → XBRL | Custom Python + Arelle | Not built |
| XBRL → Arelle | arelle Python API | Available |
| Arelle → ZIP | zipfile (Python stdlib) | Available |
| ZIP → IDXnet | Web upload (manual) | Working |
| IDXnet → Consumers | XBRL Viewer | Limited features |
| IDXnet → API | None (gap) | Not available |

---

## Strategic Recommendations

### Short-term (2024–2026): Automation Foundation

1. **Build Odoo → Arelle mapping engine** — eliminates manual tagging
2. **Deploy Arelle pre-validation** — reduce IDXnet rejection rates
3. **Create XBRL Viewer enhancements** — embeddable comparison widgets
4. **Document Formula Asersi** — companies don't know what rules apply

### Medium-term (2026–2028): API Infrastructure

5. **IDX Public XBRL API** — follow EDINET model:
   - Document discovery endpoint
   - XBRL ZIP download endpoint
   - Free tier: 100 req/hour
6. **xBRL-JSON support** — align with international standard
7. **Amendment tracking** — flag superseded filings

### Long-term (2028+): Next Generation

8. **iXBRL pilot** — mandatory for new filings
9. **OIM native submission** — JSON-first, XML backward compatible
10. **Real-time XBRL** — streaming financial data (annual → quarterly → monthly)

---

## Open Questions

| Question | Why It Matters | Next Step |
|---------|---------------|-----------|
| Will IDX adopt iXBRL? | EU/US moving that way; Indonesia needs roadmap | Monitor EU adoption results |
| When will IDX offer public API? | Enables fintech ecosystem | Lobby BEI / watch EDINET |
| Can Odoo integration be commercialized? | Significant market for IDX-listed companies | Build proof-of-concept |
| How to handle taxonomy versioning? | 2020 → next update will require remapping | Build versioning pipeline |
| ESG/XBRL integration timeline? | CSRD in EU, Indonesia may follow | Monitor DJP/OJK regulatory roadmap |

---

## Wiki Pages Reference

| Page | Role in Pipeline |
|------|-----------------|
| [[XBRL-Pipeline-End-to-End]] | Complete 6-stage architecture |
| [[XBRL-IDXnet-Submission]] | Technical submission workflow |
| [[XBRL-Data-Consumption]] | How third parties access XBRL |
| [[XBRL-Data-Exchange-Formats]] | XML, JSON, CSV, OIM formats |
| [[Odoo-XBRL-Integration]] | Odoo ERP integration roadmap |
| [[Arelle-Python-API-Tutorial]] | API for automation |
| [[Arelle-CLI-Workflow]] | CLI for validation |
| [[Arelle-Database-Integration]] | SQLite/PostgreSQL for analysis |
| [[Formula-Asersi-XBRL]] | IDX validation rules |
| [[Indonesia-Stock-Exchange-IDX]] | BEI entity |
| [[XBRL-OIM-Future]] | OIM roadmap |
| [[XBRL-Expert-Synthesis]] | Strategic analysis |

---

## Sources

- [IDX XBRL](https://idx.co.id/xbrl)
- [EDINET API](https://disclosure.edinet.go.jp/api/)
- [xBRL-JSON Spec](https://www.xbrl.org/specification/xbrl-json/rec/2024-03-18/)
- [OIM Introduction](https://www.xbrl.org/the-standard/what/introducing-the-oim/)
- [ESEF Regulation](https://www.esma.europa.eu/convergence/esef)
