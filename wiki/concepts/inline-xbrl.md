---
title: Inline XBRL (iXBRL)
date: 2026-04-12
tags: [xbrl, ixbrl, inline, html, european, reporting]
sources: [xbrl-international-web]
links: [[XBRL]], [[XBRL-International]], [[ESEF]], [[SEC-XBRL]], [[Arelle]], [[Indonesia-Stock-Exchange-IDX]], [[OIM]]
---

# Inline XBRL (iXBRL)

**Summary:** Inline XBRL (iXBRL) adalah spesifikasi yang memungkinkan data XBRL di-embed langsung di dalam dokumen HTML, sehingga laporan keuangan bisa dibaca manusia (human-readable) sekaligus dibaca mesin (machine-readable) dalam satu file yang sama.

## Apa Itu Inline XBRL?

Berbeda dengan **plain XBRL instance document** (file XML murni), iXBRL:

- **Menyimpan XBRL facts di dalam HTML** menggunakan namespace `ix:` prefix
- **HTML bisa dirender browser** secara normal — user melihat laporan keuangan yang bagus
- **XBRL facts bisa di-ekstrak** oleh software validator seperti [[Arelle]]
- **Single document** menggantikan kebutuhan 2 file terpisah (HTML + XML)

### Contoh Konsep

Plain XBRL (2 file):
```
laporan-keuangan.html  → Human-readable (tanpa XBRL tags)
laporan-keuangan.xml   → XBRL instance (machine-readable, tidak readable manusia)
```

Inline XBRL (1 file):
```
laporan-keuangan.html  → Human-readable (dengan ix: tags) + machine-readable
```

---

## Inline XBRL Spec 1.1

**Approved:** September 23, 2013, by XBRL Standards Board

### Fitur Baru di Versi 1.1

| Fitur | Tag | Deskripsi |
|-------|-----|-----------|
| **Continuation** | `ix:continuation` | Mekanisme extended untuk split text content yang panjang ke multiple elements |
| **Nesting** | `ix:nonFraction`, `ix:fraction` | Mendukung nested fraction dan non-fraction elements |
| **Relationship** | `ix:relationship` | Menggantikan mekanisme lama untuk structuring footnotes; mendukung fact-explanatory links |

### ix: namespace Elements

Namespace: `http://www.xbrl.org/2008/inlineXBRL`

Elemen utama:

| Element | Fungsi |
|---------|--------|
| `ix:nonNumeric` | Facts yang bukan angka (text, tanggal) |
| `ix:nonFraction` | Facts numerik tanpa desimal/fraksi |
| `ix:fraction` | Facts dalam bentuk pecahan |
| `ix:resources` | Bagian di akhir dokumen untuk XBRL metadata |
| `ix:continuation` | Split long text across elements |
| `ix:relationship` | Footnote relationships |
| `ix:tuple` | Repeating structured data |

---

## Global Adoption

### ESEF (European Single Electronic Format) — **Mandatory**
- EU listed companies wajib submit annual financial reports dalam **Inline XBRL**
- Berlaku untuk semua negara EU/EEA sejak tahun pelaporan tertentu
- **ESMA** (European Securities and Markets Authority) mengelola spesifikasi
- [[Arelle]] menyediakan ESEF plugin untuk validasi

### SEC (US) — **Inline XBRL untuk GRF**
- SEC mandatkan inline XBRL untuk **Generally Recognized Financials (GRF)**
- Viewer: SEC IX Viewer (sec.gov/ixviewer)
- Menggunakan US GAAP Taxonomy

### IDX Indonesia — **Plain XBRL (belum iXBRL)**
- [[Indonesia-Stock-Exchange-IDX]] saat ini menggunakan **plain XBRL instance documents**
- Submit via [[IDXnet]] portal
- iXBRL belum di-adopsi

### UK (Companies House) — **iXBRL**
- UK companies wajib submit accounts dalam iXBRL format
- Menggunakan HMRC/Companies House taxonomy

---

## Perbandingan: Plain XBRL vs Inline XBRL

| Aspek | Plain XBRL | Inline XBRL |
|-------|-----------|-------------|
| **File format** | XML only | HTML + ix: namespace |
| **Human readability** | Tidak (raw XML) | Ya (rendered HTML) |
| **Machine readability** | Ya | Ya |
| **Files needed** | 2 (XML + HTML/PDF) | 1 (HTML dengan XBRL embedded) |
| **File size** | Lebih kecil | Lebih besar |
| **SEO friendly** | Tidak | Ya |
| **Browser native** | Tidak | Ya |
| **Global adoption** | Asia (IDX, EDINET) | Europe (ESEF), UK |

---

## Arelle iXBRL Viewer

[[Arelle]] menyediakan **Arelle iXBRL Viewer plugin** (https://arelle.readthedocs.io/en/latest/plugins/popular/arelle_ixbrl_viewer.html):

- **Render inline XBRL documents** di browser
- **Validate iXBRL documents** against XBRL 2.1 dan Inline XBRL spec
- **Extract XBRL facts** dari dokumen iXBRL
- **Part of popular plugins** suite: ESEF, EDGAR, Fact Deduplication, Inline XBRL Document Set

---

## Technical Notes

### XBRL Instance vs iXBRL Structure

Plain XBRL instance document structure:
```xml
<xbrli:xbrl xmlns:xbrli="...">
  <xbrli:context id="ctx-1">...</xbrli:context>
  <xbrli:unit id="u-USD">...</xbrli:unit>
  <eg:Revenue contextRef="ctx-1" unitRef="u-USD" decimals="-3">1000000</eg:Revenue>
</xbrli:xbrl>
```

Inline XBRL dalam HTML:
```html
<html>
  <body>
    <ix:nonFraction name="eg:Revenue" contextRef="ctx-1" unitRef="u-USD" scale="3">1000</ix:nonFraction>
  </body>
</html>
```

---

## Related

- [[XBRL]] — Core XBRL concept
- [[XBRL-International]] — Standards organization
- [[ESEF]] — European mandate yang menggunakan iXBRL
- [[OIM]] — Future initiative untuk modernisasi XBRL
- [[Arelle]] — Tool untuk parse dan validate iXBRL
- [[Indonesia-Stock-Exchange-IDX]] — Plain XBRL adoption di Indonesia

## Sources

- [Inline XBRL Specification 1.1](https://www.xbrl.org/SPECIFICATION/inline-xbrl/) — 3 fitur baru v1.1
- [Arelle iXBRL Viewer](https://arelle.readthedocs.io/en/latest/plugins/popular/arelle_ixbrl_viewer.html)
- [ESEF Reporting Manual](https://www.esma.europa.eu/document/esef-reporting-manual)
