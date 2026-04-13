---
title: XBRL Standards Evolution — 2020-2030 Roadmap & Future Trends
date: 2026-04-12
tags: [xbrl, future, trends, roadmap, development, blockchain, web3, api, oim]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-OIM-Future]], [[Arelle]], [[Indonesia-Stock-Exchange-IDX]], [[ESEF]], [[Inline-XBRL]]
---

# XBRL Standards Evolution — 2020-2030 Roadmap & Future Trends

**Summary:** XBRL sedang dalam fase transformasi signifikan — OIM (xBRL-JSON/CSV) menjadi REC (2024), Table Linkbase mature, iXBRL mandate global, dan ESG reporting taxonomy berkembang pesat. Indonesia stagner di plain XBRL tanpa API dan tanpa iXBRL, sementara global bergerak ke API-first, AI-ready disclosure. Ini adalah strategic analysis tentang dimana XBRL akan berada di 2030 dan implikasi untuk Indonesia.

---

## XBRL Specification Roadmap

```
XBRL Specification Roadmap 2020-2030
│
├── 2020 — Stabilization Phase
│   └── XBRL 2.1, Dimensions, Formula: mature, stable specs
│
├── 2021-2023 — OIM Development
│   ├── xBRL-JSON working draft
│   ├── xBRL-CSV working draft
│   └── Table Linkbase 1.0 finalized
│
├── 2024 — OIM REC (March 2024) ✅
│   ├── xBRL-JSON 1.0 REC published
│   ├── xBRL-CSV 1.0 Note published
│   └── Implementations begin
│
├── 2025-2026 — ESEF + iXBRL Expansion
│   ├── ESEF mandatory (EU listed companies)
│   ├── SEC iXBRL expansion
│   ├── UK Companies House iXBRL mandate
│   └── Asia-Pacific iXBRL adoption begins
│
├── 2027-2028 — API-First Disclosure
│   ├── SEC EDGAR API becomes primary
│   ├── EDINET API evolves
│   ├── IDX API (planned?) — critical gap
│   └── Real-time/scheduled filings
│
└── 2029-2030 — AI-Ready XBRL
    ├── AI-native formats (OIM-first)
    ├── Automated compliance checking
    ├── Continuous disclosure
    └── XBRL + Web3 integration experiments
```

---

## Key Trends

### Trend 1: OIM Displacing Plain XBRL for APIs

```
OIM (Open Information Model) is the future:
│
├── xBRL-JSON
│   ├── REC (March 2024) — official standard
│   ├── Direct ingestion by AI/ML pipelines
│   ├── Human-readable JSON
│   └── All Arelle plugins adding JSON export
│
├── xBRL-CSV
│   ├── Note (2024) — for large tabular datasets
│   ├── Efficient for fact tables
│   └── Complementary to JSON for dimensions
│
└── Plain XBRL XML
    ├── Still required for regulatory filing (submission)
    ├── But NOT for API consumption
    └── Transition to OIM for all downstream use
```

**Implication:** Indonesia's gap widens — no API means no OIM.

### Trend 2: iXBRL Mandates Spreading

```
iXBRL Global Adoption:
│
├── EU (ESEF) — Mandatory since 2020, expanded 2024
│   └── All EU listed companies must use iXBRL
│
├── UK — Companies House mandate (phased 2023-2025)
│   └── All UK filers required
│
├── US (SEC) — Mandatory for 10-K/10-Q (iXBRL since 2009)
│   └── Expanding to more form types
│
├── Singapore (SGX) — Exploring iXBRL
│   └── Reference to ESEF model
│
├── Japan (EDINET) — Plain XBRL only
│   └── No iXBRL mandate yet
│
└── Indonesia (IDX) — Plain XBRL only ❌
    └── No iXBRL announcement
```

**Implication:** Indonesia's plain XBRL approach becoming increasingly isolated. EU partners, UK partners all need iXBRL for cross-border filings.

### Trend 3: ESG Taxonomy Proliferation

```
ESG Taxonomies Emerging:
│
├── IFRS Sustainability Taxonomy
│   ├── ISSB S1/S2 (effective 2024)
│   ├── Based on SASB standards
│   ├── 700+ concepts
│   └── Global adoption (ISSB members)
│
├── ESRS (EU)
│   ├── 10 standards, 100+ data points
│   ├── Mandatory for EU listed companies
│   └── Linked to ESEF iXBRL
│
├── TCFD Taxonomy
│   └── Climate risk disclosure
│
├── GRI Universal Standards 2021
│   └── Modular, updateable
│
└── Indonesia ESG Taxonomy ❌
    ├── SEOJK 16/2025 — textual requirement only
    ├── No XBRL taxonomy yet
    └── Gap: ESG in XBRL not standardized for IDX
```

**Implication:** Indonesia akan menghadapi double burden — harus mengikuti both financial XBRL AND ESG XBRL taxonomy dalam waktu dekat.

### Trend 4: API-First Disclosure

```
Global Disclosure API Landscape:
│
├── SEC EDGAR API — REST/JSON, no auth
│   ├── Company facts API
│   ├── Submissions API
│   └── Taxonomy concept API
│   └── Most advanced public XBRL API
│
├── EDINET API — JSON, requires key
│   ├── Document metadata
│   ├── XBRL filing downloads
│   └── PDF downloads
│   └── Reference model for Asia
│
├── ESMA European Single Electronic Format
│   └── No public API yet
│
└── IDX — Nothing ❌
    ├── Manual web upload only
    ├── No programmatic access
    └── Major regulatory gap
```

**Implication:** Third-party ecosystem di Indonesia tidak bisa berkembang karena tidak ada programmatic access ke data XBRL.

### Trend 5: Blockchain/Web3 XBRL Experiments

```
XBRL + Blockchain Experiments:
│
├── XBRL International + W3C collaboration
│   └── Decentralized taxonomy registry
│
├── Immutable Filing Records (blockchain anchor)
│   ├── XBRL filing hash stored on blockchain
│   ├── Timestamped, immutable proof
│   └── For regulatory integrity
│
├── Smart Contract XBRL Validation
│   └── Formula assertions in smart contracts
│
├── DAO/Corporate Governance on-chain
│   └── XBRL data drives governance decisions
│
└── Indonesia — Not discussed ❌
    └── No experiments underway
```

---

## Indonesia Strategic Gap Analysis

### Gap Map: Indonesia vs Global 2025

```
Gap Analysis Matrix:
│
│                      Global (2025)    │ Indonesia (2025)  │ Gap Severity │
│                      ─────────────────────────────────────────────────── │
│ Format              │ iXBRL mandatory   │ Plain XBRL only   │ HIGH       │
│ API Access          │ REST/JSON APIs    │ None (manual)     │ CRITICAL   │
│ ESG XBRL            │ ESRS/SASB taxonomy│ Text-only        │ HIGH       │
│ OIM Support         │ REC (2024) JSON   │ Not adopted      │ HIGH       │
│ Digital Signature   │ XAdES-A required  │ None (account)    │ MEDIUM     │
│ Formula Validation  │ Advanced         │ Basic Asersi     │ LOW        │
│ Conformance Testing │ CI/CD mandatory  │ Ad hoc           │ MEDIUM     │
│ Public API          │ SEC/EDINET model │ No public API    │ CRITICAL   │
│ iXBRL Viewer        │ Multi-provider    │ IDX viewer only   │ LOW        │
└─────────────────────┴───────────────────┴──────────────────┴────────────┘
```

### What Indonesia Needs

```
Indonesia XBRL Modernization Roadmap:
│
├── Short Term (2024-2026):
│   ├── 1. Publish IDX Taxonomy public API
│   │   └── Based on EDGAR/EDINET reference model
│   ├── 2. Adopt OIM (xBRL-JSON) for API output
│   │   └── Convert existing viewer to API-first
│   ├── 3. Mandatory pre-filing validation CI/CD
│   │   └── Formula Asersi automated checks
│   └── 4. ESG XBRL taxonomy development
│       └── Based on SEOJK 16/2025 requirements
│
├── Medium Term (2026-2028):
│   ├── 1. iXBRL pilot for large-cap companies
│   │   └── Dual format (XML + iXBRL HTML)
│   ├── 2. Digital signature pilot
│   │   └── Based on ESEF XAdES model
│   ├── 3. XBRL API for third-party developers
│   │   └── Sandbox environment
│   └── 4. Real-time filing capability
│       └── Automated extraction from ERP
│
└── Long Term (2028-2030):
    ├── 1. Full iXBRL mandate
    ├── 2. AI-ready OIM as primary API format
    ├── 3. Blockchain anchoring (pilot)
    ├── 4. Continuous disclosure (near-real-time)
    └── 5. Cross-border harmonization with ASEAN markets
```

---

## Technology Disruption Timeline

### What Could Disrupt XBRL

```
Potential Disruptors:
│
├── 1. PDF-based structured data (EU experiment)
│   └── EU exploring PDF/A tagging as alternative
│
├── 2. Distributed ledger reporting
│   └── Blockchain-native reporting (not XBRL)
│
├── 3. Natural language generation + structured data
│   └── AI generates XBRL from narrative
│
├── 4. Semantic web / Knowledge graphs
│   └── XBRL as subset of larger knowledge graph
│
└── 5. Real-time accounting standards
    └── Blockchain accounting → real-time XBRL?
```

**Assessment:** XBRL akan remain the standard untuk regulatory reporting sampai 2035+. No credible replacement exists. OIM dan AI adalah evolution, bukan disruption.

---

## Actionable Recommendations

### For Companies (Listed in IDX)

1. **Establish XBRL CI/CD pipeline** — automate validation before submission
2. **Invest in ERP-XBRL integration** — reduce manual work
3. **Monitor ESG XBRL requirements** — plan for taxonomy when published
4. **Build internal expertise** — XBRL compliance is increasing complexity
5. **Participate in IDX consultation** — advocate for API access

### For IDX / Regulator

1. **Publish public XBRL API** — based on SEC EDGAR model
2. **Adopt OIM format** — JSON as primary API output
3. **Start iXBRL pilot** — with 2-3 large cap companies
4. **Develop ESG taxonomy** — based on SEOJK 16/2025
5. **Mandate digital signatures** — not required now but will be
6. **Join XBRL International** — formal jurisdiction membership

### For Software Vendors

1. **Build OIM export** — JSON output for AI/ML ingestion
2. **Develop API-first products** — consume IDX API when available
3. **Create ESG reporting module** — ahead of taxonomy publication
4. **Build XBRL viewer** — differentiated from IDX default
5. **Offer XBRL-as-a-Service** — subscription model for SMEs

---

## Related

- [[XBRL-OIM-Future]] — OIM xBRL-JSON/CSV details
- [[Inline-XBRL]] — iXBRL global adoption
- [[ESEF]] — ESEF regulatory requirements
- [[Indonesia-Stock-Exchange-IDX]] — Indonesia regulatory context
- [[XBRL-Pipeline-Synthesis]] — Strategic pipeline recommendations
- [[Arelle]] — Tool for OIM and iXBRL support
- [[XBRL-SEC-EDGAR-API]] — Reference API model

## Sources

- [XBRL International Roadmap](https://www.xbrl.org/)
- [IFRS Sustainability Standards](https://www.ifrs.org/sustainability/)
- [ESEF Regulation](https://www.esma.europa.eu/)
- [SEC EDGAR API](https://www.sec.gov/developer)
