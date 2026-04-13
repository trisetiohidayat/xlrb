---
title: XBRL International Web Sources
date: 2026-04-12
tags: [xbrl, source, global, international]
sources: []
links: [[XBRL]], [[XBRL-International]], [[Arelle]], [[Inline-XBRL]], [[OIM]], [[EDINET]], [[ESEF]], [[SEC-XBRL]]
---

# XBRL International Web Sources

**Summary:** Kumpulan sumber web yang dikumpulkan saat sesi autoresearch L4 Expert Session 1, mencakup XBRL International, Inline XBRL, Arelle, OIM, dan perbandingan global taxonomy.

## Sumber yang Dikumpulkan

### XBRL International (xbrl.org)
- **URL:** https://www.xbrl.org/
- **Status:** Sukses dicrawl via WebFetch
- **Konten:** Organisasi global nirlaba yang purpose-nya adalah meningkatkan accountability dan transparency melalui open data standard untuk business reporting.
- **Governance:** Board of Directors, Member Assembly, XBRL Standards Board, Best Practices Board, Working Groups
- **Sustaining Partners:** Fujitsu, PwC, Toppan Merrill, Workiva, AICPA, Lucanet
- **Spesifikasi terkini:** XBRL 2.1, Formula, Dimensions, Table Constraints 1.0 (Proposed Recommendation), OIM Taxonomy

### Arelle (arelle.org + readthedocs)
- **URL:** https://arelle.org/, https://arelle.readthedocs.io/
- **Status:** Sukses dicrawl
- **Konten:** Free, open-source XBRL platform sejak 2010. Digunakan oleh 50+ regulator, bank, dan perusahaan teknologi globally.
- **Mendukung:** XBRL 2.1 Base Spec, Dimensions, Inline XBRL, Generic Linkbases, Unit Types Registry, EFM, IFRS GFM, HMRC, CIPC, ESMA Filing Checks
- **Formula validation:** Completeness assertions, existence assertions, value assertions, sequence partitioning, fallback value processing
- **Python API:** Full API via `from arelle import CntlrCmdLine`, `ModelXbrl`, dll
- **Database:** PostgreSQL, MySQL, MS SQL, Oracle, graph databases (Titan/Cassandra via Rexter)

### Inline XBRL Specification (xbrl.org)
- **URL:** https://www.xbrl.org/SPECIFICATION/inline-xbrl/
- **Konten:** iXBRL Spec 1.1 (approved September 23, 2013)
- **3 fitur baru di v1.1:**
  1. `ix:continuation` — mekanisme extended untuk split text content
  2. Nesting support — addition of nested `ix:nonFraction` dan `ix:fraction` elements
  3. `ix:relationship` — menggantikan existing footnote structuring mechanism

### OIM / xBRL-CSV (xbrl.org)
- **URL:** https://www.xbrl.org/the-standard/future/
- **Konten:** OIM (Open Information Model) — strategic initiative untuk modernisasi taxonomy layer, membuat XBRL lebih sederhana dan powerful untuk AI-driven analysis
- **xBRL-CSV:** referenced dalam spesifikasi sebagai alternatif JSON representation

### Arelle iXBRL Viewer Plugin
- **URL:** https://arelle.readthedocs.io/en/latest/plugins/popular/arelle_ixbrl_viewer.html
- **Mendukung:** Inline XBRL document set rendering, ixbrl document viewer plugin
- **Part of:** Popular plugins suite bersama ESEF validation, EDGAR, Fact Deduplication

### Arelle ESEF Plugin
- **URL:** https://arelle.readthedocs.io/en/latest/esef.html
- **Mendukung:** European Single Electronic Format validation untuk EU listed companies
- **Validation checks:** Attachment requirements, document reference, marking unrecognised content

## Files Crawled
- `/raw/xbrl_session1/crawl_results.json` — batch 1 (mixed)
- `/raw/xbrl_session1/crawl_results2.json` — batch 2 (5/9 berhasil)
- `/raw/xbrl_session1/crawl_results3.json` — batch 3 (JS pages)
- `/raw/xbrl_session1/crawl_results4.json` — batch 4 (readthedocs, 4/5 berhasil)
