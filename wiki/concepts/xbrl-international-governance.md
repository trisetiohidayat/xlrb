---
title: XBRL International Standards Governance — How Standards Are Made
date: 2026-04-12
tags: [xbrl, governance, standards, xbrl-international, development, process, versioning]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-International]], [[XBRL-Taxonomy-Versioning]], [[Arelle]], [[ESEF]]
---

# XBRL International Standards Governance — How Standards Are Made

**Summary:** XBRL International adalah organisasi nonprofit global yang mengelola spesifikasi XBRL melalui proses multi-stakeholder — XBRL Standards Board (XSB), working groups, dan jurisdiction members. Memahami bagaimana standar dibuat dan di-maintain penting untuk参与到 standardization process dan anticipating perubahan taxonomy.

---

## XBRL International Structure

```
XBRL International Organizational Structure
│
├── Board of Directors
│   ├── Chair + Vice-Chair
│   ├── Regional Representatives (Americas, EMEA, Asia-Pacific)
│   └── Industry Representatives (Big 4, regulators, software vendors)
│
├── XBRL Standards Board (XSB)
│   ├── Technical governance — approves all specifications
│   ├── Specification lifecycle management
│   └── International endorsement
│
├── Jurisdictional Members
│   ├── XBRL US, XBRL Europe, XBRL Japan, XBRL UK, etc.
│   ├── National regulators (SEC, ESMA, FSA Japan, IDX)
│   └── Implementers and software vendors
│
├── Working Groups (active)
│   ├── Formula Working Group — XPath expressions, assertions
│   ├── OIM Working Group — JSON/CSV formats
│   ├── Table Linkbase Working Group — Multi-dimensional tables
│   ├── iXBRL Working Group — Inline XBRL specification
│   └── ESG Taxonomy Working Group — Sustainability reporting
│
└── Staff
    ├── Executive Director
    ├── Technical Director
    └── Regional Coordinators
```

---

## Specification Lifecycle

### How a Spec Gets Made

```
Specification Development Lifecycle:
│
├── 1. Proposal
│   ├── Anyone can propose a spec enhancement
│   ├── Submitted to XSB via Jira (XBRLINTJira)
│   └── XSB assigns to relevant Working Group
│
├── 2. Working Draft
│   ├── Working Group develops technical spec
│   ├── Multiple revisions
│   ├── Public comment period (typically 60-90 days)
│   └── Implementations tested in parallel
│
├── 3. Candidate Recommendation
│   ├── Technical review by XSB
│   ├── Interoperability testing (plugfest)
│   └── At least 2 independent implementations required
│
├── 4. Recommendation
│   ├── XSB final approval
│   ├── Published at xbrl.org/specification/
│   └── Binding specification number assigned
│
└── 5. Maintenance
    ├── Errata corrections
    ├── Implementation notes
    └── Version increments (1.0 → 1.1)
```

### Current Active Specifications

```
XBRL International Specifications (as of 2024):
│
├── XBRL 2.1                    → REC (2003) — core instance/taxonomy
├── XBRL Dimensions 1.0         → REC (2006) — dimensional reporting
├── XBRL Formula 1.0            → REC (2012) — assertion/validation rules
├── XBRL Versioning 1.0          → REC (2012) — taxonomy change reports
├── Inline XBRL 1.1             → REC (2013) — HTML-embedded XBRL
├── XBRL Table Linkbase 1.0     → REC (2014) — multi-dimensional tables
├── Generic Linkbase 1.0        → REC (2013) — custom arcroles
├── OIM (xBRL-JSON) 1.0        → REC (2024) — JSON representation
├── xBRL-CSV 1.0              → Note (2024) — CSV representation
└── XBRL Dimensions 1.1        → Draft — updated dimensions spec
```

---

## How Taxonomies Are Created and Maintained

### Taxonomy Creation Process

```
Taxonomy Creation Process (per jurisdiction):
│
├── 1. Concept Identification
│   ├── Regulator identifies reporting requirements
│   ├── Industry consultation
│   └── Gap analysis vs existing taxonomies
│
├── 2. Taxonomy Design
│   ├── Concept definitions (type, period, balance)
│   ├── Calculation hierarchy (what sums to what)
│   ├── Presentation hierarchy (display order)
│   └── Dimensional model (segments, scenarios)
│
├── 3. Schema Authoring
│   ├── Entry point XSD (target namespace)
│   ├── Concept definitions
│   ├── Import base taxonomies (IFRS, US GAAP)
│   └── Linkbase XML files
│
├── 4. Review and Approval
│   ├── Public exposure period
│   ├── Industry comment
│   ├── Technical review (XBRL International review)
│   └── Regulator approval
│
└── 5. Publication and Maintenance
    ├── Published on regulator website
    ├── Version management
    └── Annual update cycle
```

### Indonesia Taxonomy Creation (IDX Taxonomy 2020)

```
IDX Taxonomy 2020 Creation Timeline:
│
├── 2018 → DSAK IAI proposes PSAK-IFRS 2018 convergence
│
├── 2019 → BEI initiates taxonomy update project
│          ├── Project team engaged (PSAK convergence)
│          ├── IDX internal review
│          └── Stakeholder consultation
│
├── Early 2020 → Technical development
│   ├── 616 XML files across 8 entry points
│   ├── 15+ formula asersi sheets
│   └── CALK expansion (29 accounts)
│
├── Apr 2020 → IDX Taxonomy 2020 published
│   ├── Entry point: https://www.idx.co.id/taxonomy/2020-04-01
│   ├── 8 industry entry points (GI, FB, MI, CS, RE, HE, TI, PM)
│   └── Mandatory effective: 1 Jan 2021
│
└── Ongoing → Maintenance and updates
    ├── Annual review cycle
    ├── Ad hoc corrections
    └── Industry feedback integration
```

---

## Jurisdiction Participation

### How Countries Join XBRL International

```python
# Jurisdiction membership requirements
JURISDICTION_MEMBERSHIP = {
    'eligibility': [
        'National regulator responsible for XBRL',
        'or National standards body',
        'or Industry consortium with government backing',
    ],
    'benefits': [
        'Vote in XBRL International elections',
        'Seat on XSB (regional representative)',
        'Access to working group discussions',
        'Early access to draft specifications',
        'Technical assistance from XBRL Intl staff',
    ],
    'obligations': [
        'Annual membership fee (based on GDP)',
        'Implement at least one XBRL regulation',
        'Participate in plugfest/events',
        'Submit annual implementation report',
        'Support international harmonization',
    ],
}
```

### Regional XBRL Organizations

```
Regional XBRL Organizations:
│
├── XBRL US
│   ├── Founded: 2008
│   ├── Members: Deloitte, KPMG, PwC, EY, SEC (advisory)
│   ├── Taxonomies: US GAAP (SEC mandated)
│   └── Active: EFM updates, iXBRL adoption
│
├── XBRL Europe
│   ├── Founded: 2009
│   ├── Members: EU national regulators, Big 4
│   ├── Taxonomies: ESEF/IFRS, EU bank reporting
│   └── Active: ESEF implementation support
│
├── XBRL Japan
│   ├── Founded: 2005
│   ├── Members: FSA, TSE, JASRAC, Big 4
│   ├── Taxonomies: J-GAAP, IFRS Japan
│   └── Active: EDINET API evolution
│
├── XBRL UK
│   ├── Founded: 2007
│   ├── Members: FRC, Companies House, ICAEW
│   ├── Taxonomies: UK IFRS, FRS 102
│   └── Active: Companies House iXBRL mandate
│
├── XBRL Indonesia (unofficial)
│   └── Status: No formal membership
│       ├── BEI implements XBRL without formal XBRL Intl membership
│       └── Potential future formalization
```

---

## Participating in XBRL Standardization

### How to Engage

```python
# Ways to participate in XBRL standardization

PARTICIPATION_PATHS = {
    'individual': [
        'Follow XBRL International blog (xbrl.org/blog)',
        'Join XBRL Intl mailing lists (public)',
        'Attend XBRL International Conference (annual)',
        'Participate in public comment periods',
        'Submit errata reports via Jira',
    ],
    'organization': [
        'Become XBRL International member',
        'Join relevant Working Group',
        'Participate in plugfest testing',
        'Host jurisdiction plugfest events',
        'Contribute reference implementations',
    ],
    'regulator': [
        'Formal jurisdiction membership',
        'XSB seat for large jurisdictions',
        'Working group leadership',
        'Early implementation coordination',
        'Harmonization consultation',
    ],
}
```

### Contributing to Arelle (Open Source)

Arelle is the primary open-source XBRL implementation, and contributions directly support standardization:

```python
# Contributing to Arelle XBRL implementation

ARELLE_CONTRIBUTION_PATHS = {
    'bug_fixes': [
        'File GitHub issue with test case',
        'Submit pull request with fix',
        'Add regression test',
    ],
    'spec_implementations': [
        'Implement new XBRL spec',
        'Add conformance suite test cases',
        'Document spec behavior',
    ],
    'plugin_development': [
        'Create plugin for new taxonomy',
        'Package as installable plugin',
        'Contribute to plugin registry',
    ],
    'testing': [
        'Run conformance suites',
        'Report interoperability issues',
        'Test on new platforms',
    ],
}
```

### Public Comment Process

```
XBRL International Public Comment Periods:
│
├── How to find them:
│   ├── xbrl.org/specification/upcoming — upcoming public reviews
│   ├── XBRL Intl blog announcements
│   └── Mailing list: xbrl-announce@lists.xbrl.org
│
├── How to comment:
│   ├── Read draft specification
│   ├── Focus on: clarity, implementability, completeness
│   ├── Submit via online form or email
│   └── Be specific: cite section numbers
│
├── What makes good comments:
│   ├── Implementability concerns
│   ├── Ambiguous language
│   ├── Missing use cases
│   ├── Conflicts with existing specs
│   └── Compatibility issues
│
└── After submission:
    ├── Working Group reviews all comments
    ├── Responses published (anonymized)
    ├── Commenters notified of resolution
    └── Spec updated based on feedback
```

---

## Versioning and Evolution

### Why Taxonomies Change

```
Taxonomy Versioning Drivers:
│
├── 1. Accounting Standard Changes
│   ├── IFRS/GAAP updates → new concepts
│   ├── IDX: PSAK convergence → concept changes
│   └── SEC: US GAAP taxonomy updates (annual)
│
├── 2. Regulatory Requirements
│   ├── New disclosure requirements
│   ├── New asset classes (crypto, ESG)
│   └── New industries/markets
│
├── 3. Technical Improvements
│   ├── Better dimensional modeling
│   ├── New linkbase types
│   └── Calculation improvements
│
└── 4. Interoperability
    ├── Cross-border harmonization
    ├── Multi-taxonomy compatibility
    └── API format changes
```

### IDX Taxonomy Versioning Approach

```
IDX Taxonomy Versioning Strategy:
│
├── Major versions (2014 → 2020):
│   ├── Breaking changes allowed
│   ├── New entry points
│   ├── Significant concept changes
│   └── Long deprecation period for old version
│
├── Minor versions (2020 → 2021):
│   ├── Additive only (new concepts)
│   ├── No breaking changes
│   └── Compatible with prior version
│
├── Hotfixes:
│   ├── Label corrections
│   ├── Documentation changes
│   └── Schema errors
│
└── Coordination with DSAK IAI:
    ├── PSAK updates trigger taxonomy review
    ├── Annual coordination meeting
    └── Shared version numbering where possible
```

---

## Related

- [[XBRL-International]] — Global XBRL governance organization
- [[XBRL-Taxonomy-Versioning]] — Taxonomy change management
- [[Indonesia-Stock-Exchange-IDX]] — IDX implementation history
- [[Arelle]] — Open-source XBRL implementation
- [[PSAK-IFRS-Convergence]] — PSAK/IFRS changes driving taxonomy updates
- [[XBRL-Pipeline-End-to-End]] — Pipeline affected by versioning

## Sources

- [XBRL International](https://www.xbrl.org/)
- [XBRL Specification Process](https://www.xbrl.org/specification/process/)
- [XBRL Standards Board](https://www.xbrl.org/standards-board/)
- [XBRL Specifications](https://www.xbrl.org/specification/)
