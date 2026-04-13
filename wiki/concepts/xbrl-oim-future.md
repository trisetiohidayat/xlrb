---
title: XBRL OIM — Open Information Model & Future of XBRL
date: 2026-04-12
tags: [xbrl, oim, future, xbrl-csv, json, open-data, modernization]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-International]], [[Inline-XBRL]], [[Arelle]], [[Indonesia-Stock-Exchange-IDX]]
---

# XBRL OIM — Open Information Model & Future of XBRL

**Summary:** OIM (Open Information Model) adalah strategic initiative dari XBRL International untuk modernisasi taxonomy layer menggunakan JSON dan CSV representation, menjadikan XBRL lebih sederhana, lebih powerful, dan lebih kompatibel dengan AI-driven analysis dan modern data tools.

## The Problem with Traditional XBRL

XBRL 2.1 (dirilis 2003) menggunakan **XML sebagai basis format**. Meskipun powerful, XML memiliki keterbatasan:

| Problem | Impact |
|---------|--------|
| **Verbose** | File size besar, parsing overhead |
| **Schema complexity** | DTS (Discoverable Taxonomy Set) rumit untuk dipahami |
| **Developer experience** | XML parsing libraries tidak intuitif untuk developer modern |
| **AI/ML integration** | XML trees tidak ideal untuk vector embeddings |
| **Versioning** | Taxonomy versioning sulit di-manage |
| **JSON-first ecosystem** | Banyak modern tools tidak support XML natively |

XBRL International mengakui bahwa **"XBRL was designed in 1998 and formalized in 2003 — it's time to modernize."**

---

## OIM — Open Information Model

### Apa itu OIM?

OIM adalah **specification** yang mendefinisikan bagaimana XBRL facts direpresentasikan dalam **format non-XML**:

1. **xBRL-JSON** — XBRL data dalam JSON format
2. **xBRL-CSV** — XBRL data dalam CSV format (untuk facts tabular)
3. **xBRL-Linkset** — Relationships dalam format yang lebih sederhana

### Design Goals

| Goal | Description |
|------|-------------|
| **Simplicity** | Kurangi complexity, lebih mudah dipahami |
| **Modern tooling** | Native support untuk JSON, CSV, modern parsers |
| **AI-ready** | Data format yang kompatibel dengan ML pipelines |
| **Interoperable** | Bisa dikonversi back ke XML XBRL |
| **Backward compatible** | Exist alongside XML XBRL, tidak replace |

### xBRL-JSON Example

Traditional XML XBRL:
```xml
<xbrli:xbrl>
  <xbrli:context id="ctx-2023">
    <xbrli:entity>
      <xbrli:identifier scheme="https://example.com">PT-Test-Tbk</xbrli:identifier>
    </xbrli:entity>
    <xbrli:period>
      <xbrli:instant>2023-12-31</xbrli:instant>
    </xbrli:period>
  </xbrli:context>
  <eg:Revenue contextRef="ctx-2023" unitRef="u-IDR" decimals="-3">1000000000</eg:Revenue>
</xbrli:xbrl>
```

xBRL-JSON equivalent:
```json
{
  "facts": [
    {
      "concept": "Revenue",
      "value": 1000000000,
      "unit": "IDR",
      "decimals": -3,
      "period": { "instant": "2023-12-31" },
      "entity": { "identifier": "PT-Test-Tbk" }
    }
  ]
}
```

---

## xBRL-CSV

xBRL-CSV adalah **tabular representation** dari XBRL facts — ideal untuk:

- **Data analysis** (load langsung ke pandas, Excel)
- **Bulk data processing**
- **Audit trail** — CSV diff lebih readable
- **Integration** dengan data warehouses

Format:
```csv
entity,period,concept,unit,value,decimals
PT-Test-Tbk,2023-12-31,Assets,IDR,5000000000,-3
PT-Test-Tbk,2023-12-31,Revenue,IDR,1000000000,-3
PT-Test-Tbk,2023-12-31,NetIncome,IDR,100000000,-3
```

### vs Inline XBRL

| Aspek | Inline XBRL | xBRL-CSV | xBRL-JSON |
|-------|------------|----------|-----------|
| **Format** | HTML + ix: | CSV | JSON |
| **Human readable** | Ya (rendered HTML) | Parsial (CSV) | Parsial |
| **Machine readable** | Ya | Ya | Ya |
| **Tabular data** | Tidak ideal | Excellent | Moderate |
| **Nested data** | Limited | No | Yes |
| **Adoption** | EU mandatory | Emerging | Emerging |
| **Status** | REC | REC | REC |

---

## Table Linkbase 1.0

**Status:** Recently approved as **Proposed Recommendation**

Table Linkbase mendefinisikan bagaimana XBRL facts di-render sebagai **formatted tables/lists**. Ini penting untuk:

- **Financial statements** rendering
- **Disclosure tables** — perbandingan antar periode
- **Custom reports** beyond standard financial statements

Arelle mendukung Table Linkbase:
- Instance creation dari Eurofiling table forms
- Table definitions per Table Linkbase 1.0 spec

---

## XBRL Versioning Report

XBRL Versioning Report adalah **standardized report** yang mendokumentasikan perubahan antara 2 versi taxonomy. Fitur yang sudah ada di [[Arelle]]:

- Compare two DTSes
- Generate versioning report
- Validate versioning reports

Ini membantu:
- **Regulators** melacak perubahan taxonomy
- **Companies** memahami impact perubahan terhadap pelaporan
- **Analysts** memahami metadata versioning

---

## Implications for IDX Indonesia

### What Changes for IDX?

| Aspek | Current (XML XBRL) | Future (OIM-enabled) |
|-------|-------------------|---------------------|
| **Format** | XML only | XML + JSON/CSV options |
| **Parser** | XML-based | Any JSON/CSV parser |
| **Data analysis** | Indirect (XML → tools) | Direct (CSV → pandas) |
| **AI integration** | Complex | Simplified |
| **File sizes** | Large | Smaller (CSV/JSON) |

### Timeline Uncertainty

- OIM specs sudah **REC** (Recommended)
- [[Arelle]] sudah mendukung **OIM save/load** (plugin: Save Loadable OIM)
- Tapi adoption regulator masih **early stage**
- [[Indonesia-Stock-Exchange-IDX]] belum announce OIM adoption timeline

### Indonesia Considerations

1. **PSAK convergence** dengan IFRS sudah dilakukan di IDX Taxonomy 2020 — ini alignment yang sama dengan ESEF
2. **Infrastructure upgrade** diperlukan untuk support JSON/CSV submission
3. **Validator upgrade** diperlukan untuk [[Arelle]] atau tools lain
4. **Education** bagi emiten dan akuntan tentang OIM formats

---

## Arelle & OIM

[[Arelle]] sudah mendukung OIM:

- **Plugin: Save Loadable OIM** — save dan load OIM formats
- **Python API** — `ModelXbrl` bisa export ke JSON/CSV
- **Database integration** — OIM data bisa di-load ke PostgreSQL, MySQL, dll

---

## Future Trends

### 1. AI-Driven XBRL Analysis
- OIM JSON format ideal untuk **LLM processing**
- Embed XBRL facts langsung ke vector databases
- Automated financial analysis dan comparison

### 2. API-First Reporting
- Beberapa pasar sudah menyediakan **XBRL APIs**
- SEC menyediakan XBRL JSON API
- EDINET menyediakan API
- IDX masih file-based (XBRL upload via portal)

### 3. Real-Time XBRL
- Concept: **Dynamic XBRL** untuk real-time financial data
- Tidak lagi batch (quarterly) tapi **continuous reporting**
- Requires different architecture

### 4. Sustainability/ESG XBRL
- **CSRD (EU)** — sustainability reporting dalam XBRL
- **EFRAG** mengembangkan ESRS taxonomy
- [[XBRL-International]] expanding beyond financial to ESG

---

## Related

- [[XBRL]] — Core concept
- [[XBRL-International]] — Standards organization
- [[Inline-XBRL]] — Current leading format
- [[Arelle]] — Open source platform dengan OIM support
- [[Indonesia-Stock-Exchange-IDX]] — Local context

## Sources

- [XBRL International - The Standard Future](https://www.xbrl.org/the-standard/future/)
- [Introducing the OIM](https://www.xbrl.org/the-standard/what/introducing-the-oim/)
- [Arelle OIM Plugin](https://arelle.readthedocs.io/en/latest/plugins/popular/save_loadable_oim.html)
