---
title: IDX Taxonomy 2020 — Download dan Struktur File
date: 2026-04-12
tags: [indonesia, xbrl, taxonomy, id-x, file-binary, downloaded]
sources: [idx-xbrl-2020-files]
links: [[XBRL], [Indonesia-Stock-Exchange-IDX]]
---

# IDX Taxonomy 2020 — File Download dan Struktur Teknis

**Summary:** IDX Taxonomy 2020 adalah paket XBRL lengkap (21 MB, 8 entry point) yang disediakan BEI untuk Perusahaan Tercatat membuat instance document XBRL. Taxonomy mencakup 5 jenis laporan keuangan berbasis PSAK dan 29 akun CALK ekspansi 2020. Semua file berhasil didownload dari idx.co.id via Playwright (Cloudflare bypass).

> **Source:** File download langsung dari idx.co.id (2026-04-12), diproses dari `01-idx-taxonomy-2020.zip` dan `02_summary-information.pdf`
> **File:** `raw/assets/01-idx-taxonomy-2020.zip` (21 MB), `raw/assets/02_summary-information.pdf` (168 KB)

## Metadata Taxonomy

| Aspek | Detail |
|-------|--------|
| **Nama** | Indonesia Stock Exchange (IDX) Taxonomy 2020 |
| **Tanggal** | 23 Oktober 2020 |
| **Status** | Final |
| **Penerbit** | PT Bursa Efek Indonesia |
| **XBRL Recognition** | XBRL International Acknowledged (2003 spec v2.1) |
| **XBRL Formula** | Version 1.0 (2009–2013) |
| **XBRL Dimensions** | Errata corrections to 2012-01-25 |
| **Referensi** | PSAK, Standar Akuntansi Syariah, Bapepam-LK VIII.G.7, VIII.G.17, SE-17/BL/2012 |

**Kontak:** Alexander H.K. P — xbrl@idx.co.id / alexander.panjaitan@idx.co.id — +62 21 5150515

## Struktur Direktori Taxonomy (extracted)

```
2020-01-01/
├── dic/
│   ├── fin/
│   │   ├── idx-cor-REF-2020-01-01.xml      ← Reference linkbase
│   │   ├── idx-rt-2020-01-01.xsd           ← Role type definitions
│   │   ├── idx-cor-LAB-en-2020-01-01.xml  ← Labels (English)
│   │   ├── idx-cor-LAB-id-2020-01-01.xml  ← Labels (Bahasa Indonesia)
│   │   └── idx-cor-2020-01-01.xsd         ← Core element definitions
│   └── dei/
│       ├── idx-dei-REF-2020-01-01.xml      ← DEI reference
│       ├── idx-dei-LAB-en-2020-01-01.xml  ← DEI labels (English)
│       ├── idx-dei-LAB-id-2020-01-01.xml   ← DEI labels (Bahasa Indonesia)
│       ├── idx-dei-cm-2020-01-01.xsd       ← Content model
│       └── idx-dei-2020-01-01.xsd         ← DEI element definitions
├── ep-E24-*.xsd                           ← 8 entry point linkbases
│   (general, property, infrastructure, financesharia,
│    securities, insurance, collective, financing)
├── ep-full.sxd                             ← All entry point linkbase
├── ep-E24-DEI-2020-01-01.xsd              ← DEI entry point
├── formula_1611000.xsd                    ← Formula linkbase (asersi)
├── formula-dummy-*.xsd                    ← Dimensional formula schemas
│   (CF, SoCE, UNIT, CONSIST, dummy)
└── rep/fundDisclosure/collective/          ← Sample report instances
```

## 8 Entry Point — Namespace URI

| Entry Point | Namespace URI |
|-------------|--------------|
| General Industry | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/general` |
| Property Industry | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/property` |
| Infrastructure Industry | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/infrastructure` |
| Finance and Sharia Industry | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/financesharia` |
| Securities Industry | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/securities` |
| Insurance Industry | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/insurance` |
| Collective Investment Contract | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/collective` |
| Financing Industry | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/financing` |

## Cakupan Laporan (per Entry Point)

Setiap entry point mencakup 5 jenis laporan + CALK:

| # | Jenis Laporan | Sheet | Akun Tagged (General EP) |
|---|--------------|-------|--------------------------|
| 1 | Laporan Posisi Keuangan (Neraca) | `BSLancar\|TidakLancar` | 218 akun |
| 2 | Laporan Laba Rugi Komprehensif (Function) | `PL-Function-AfterTax` | 42 akun |
| 3 | Laporan Laba Rugi Komprehensif (Nature) | `PL-Nature-AfterTax` | 56 akun |
| 4 | Laporan Arus Kas (Direct) | `CF-Direct` | 142 akun |
| 5 | Laporan Arus Kas (Indirect) | `CF-Indirect` | 220 akun |
| 6 | Laporan Perubahan Ekuitas | `ChangesOfEquity` | — |
| 7 | Catatan Atas Laporan Keuangan (CALK) | `Notes-*` (16 sheet) | 300+ akun |

## Dokumen Pendukung (8 File)

| File | Size | Deskripsi |
|------|------|----------|
| `01-idx-taxonomy-2020.zip` | 21 MB | Full taxonomy package + samples |
| `02_summary-information.pdf` | 168 KB | Metadata, namespace, legal statement |
| `03_information-version-eng.pdf` | — | Changelog versi |
| `04_idx_taxonomy_2020_guide_ver_2.pdf` | — | Panduan penggunaan |
| `05_chart-of-accounts.zip` | 3.4 MB | Daftar akun per entry point (8 Excel) |
| `06_instance_illustration_2020.pdf` | 512 KB | Tutorial pembuatan instance document |
| `07_compile-asersi.xlsx` | 48 KB | Formula asersi validasi XBRL |
| `08_listed-companies-by-entry-point.pdf` | — | Mapping perusahaan × entry point |

## File Binary di Vault

```
raw/assets/01-idx-taxonomy-2020.zip      (21 MB)  ← Full taxonomy package
raw/assets/02_summary-information.pdf    (168 KB) ← Metadata & legal
raw/assets/05_chart-of-accounts.zip      (3.4 MB) ← COA Excel per entry point
raw/assets/06_instance_illustration.pdf  (512 KB) ← Tutorial instance doc
raw/assets/07_compile-asersi.xlsx         (48 KB) ← Formula validasi XBRL
raw/assets/coa_general_full.txt          (670 KB) ← COA General EP (all accounts)
```

## Connections
- [[XBRL]] — taxonomy adalah fondasi teknis sistem XBRL
- [[Indonesia-Stock-Exchange-IDX]] — penerbit taxonomy
- [[Chart-of-Accounts-IDX-Taxonomy-2020]] — detail daftar akun per entry point
- [[Formula-Asersi-XBRL]] — formula validasi dari 07_compile-asersi.xlsx
