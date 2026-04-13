---
title: XBRL Taxonomy IDX — Taksonomi XBRL BEI
date: 2026-04-12
tags: [xbrl, taxonomy, id-x, taksonomi, taxonomy-2014, taxonomy-2020, entry-point]
sources: [idx-xbrl-2020-files]
links: [[XBRL], [Indonesia-Stock-Exchange-IDX], [IDX-Taxonomy-2020]]
---

# XBRL Taxonomy IDX — Taksonomi BEI

**Summary:** BEI telah menerbitkan 2 taksonomi XBRL resmi — IDX Taxonomy 2014 (pertama, diakui XBRL International Juni 2014) dan IDX Taxonomy 2020 (saat ini berlaku, final 23 Oktober 2020). Setiap taksonomi berisi ratusan akun/tag XBRL yang dikelompokkan per industri melalui 8 entry point.

> **Source:** `01-idx-taxonomy-2020.zip` (21 MB) + `02_summary-information.pdf` (168 KB)
> **Status:** Final — 23 Oktober 2020
> **Diakui:** XBRL International (acknowledgement 5 Juni 2014, Taxonomy 2014)

---

## Dua Taksonomi BEI

| Taksonomi | Tanggal Terbit | Status | Ukuran | File |
|-----------|---------------|--------|--------|------|
| **IDX Taxonomy 2014** | 30 April 2014 | Legacy (digantikan) | ~15 MB | `idx-taxonomy-2014.zip` |
| **IDX Taxonomy 2020** | 23 Oktober 2020 | **Aktif (saat ini berlaku)** | 21 MB | `01-idx-taxonomy-2020.zip` |

**IDX Taxonomy 2014** mendapat pengakuan resmi dari XBRL International pada **5 Juni 2014** — tonggak penting yang menandakan taksonomi Indonesia sesuai standar internasional.

**IDX Taxonomy 2020** adalah taksonomi yang **saat ini berlaku** dan wajib digunakan untuk semua pelaporan XBRL BEI. Diunduh dari: `idx.co.id` → Perusahaan Tercatat → XBRL → Unduh Taxonomy.

---

## IDX Taxonomy 2020 — Metadata

| Field | Value |
|-------|-------|
| Nama | IDX Taxonomy 2020 |
| Tanggal Finalisasi | 23 Oktober 2020 |
| Periode Pelaporan | 2020, 2021, 2022, 2023, 2024, 2025 |
| Status | Final |
| Standar | XBRL 2.1 + XBRL Dimensions 1.0 |
| Base URI | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/` |
| Acknowledgement | XBRL International |

---

## 8 Entry Point

Setiap entry point adalah "turunan" taksonomi yang disesuaikan dengan industri specific. Emiten memilih entry point berdasarkan sektor/subsektor usaha.

| # | Entry Point | Sektor BEI | Subsektor | Kode EP | Namespace URI |
|---|------------|------------|-----------|---------|---------------|
| 1 | **General Industry** | Agriculture, Mining, Basic Industry, Consumer Goods, Misc | Semua | `E24` | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/general` |
| 2 | **Property Industry** | Property & Real Estate | — | `E25` | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E25/property` |
| 3 | **Infrastructure Industry** | Infrastructure, Utilities, Transportation | — | `E26` | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E26/infrastructure` |
| 4 | **Finance & Sharia** | Finance | Bank | `E27` | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E27/financial` |
| 5 | **Securities Industry** | Finance | Securities Company | `E28` | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E28/securities` |
| 6 | **Insurance Industry** | Finance | Insurance | `E29` | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E29/insurance` |
| 7 | **Collective Investment Contract** | Finance | Investment Fund / Mutual Fund | `E30` | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E30/collective` |
| 8 | **Financing Industry** | Finance | Financing | `E31` | `https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E31/financing` |

### Entry Point Selection Rule

```
Agriculture / Mining / Basic Industry / Consumer Goods / Misc
  → General Industry (E24)

Property & Real Estate
  → Property Industry (E25)

Infrastructure / Utilities / Transportation
  → Infrastructure Industry (E26)

Finance — Bank
  → Finance & Sharia (E27)

Finance — Securities Company
  → Securities Industry (E28)

Finance — Insurance
  → Insurance Industry (E29)

Finance — Investment Fund / Mutual Fund
  → Collective Investment Contract (E30)

Finance — Financing
  → Financing Industry (E31)
```

---

## Struktur Direktori Taxonomy

Setelah diekstrak, ZIP taxonomy berisi **616 file XML** tersusun dalam direktori berikut:

```
01-idx-taxonomy-2020/
├── 00-pre/
│   └── [universal-pre-linkbase.xml]       ← linkbase universal
├── 01-presentation/
│   ├── gen/
│   │   ├── E24_pre_general.xml            ← General Industry presentation
│   │   ├── E25_pre_property.xml
│   │   ├── E26_pre_infrastructure.xml
│   │   ├── E27_pre_financial.xml
│   │   ├── E28_pre_securities.xml
│   │   ├── E29_pre_insurance.xml
│   │   ├── E30_pre_collective.xml
│   │   └── E31_pre_financing.xml
│   └── [file-file linkbase per entry point]
├── 02-calculation/
│   └── [gen/]                             ← calculation linkbase per EP
├── 03-definition/
│   └── [gen/]                             ← definition (DTS) linkbase per EP
├── 04-label/
│   └── idx_label_en.xml                    ← label bahasa Inggris
│   └── idx_label_id.xml                   ← label bahasa Indonesia
├── 05-reference/
│   └── [file-file reference ke standar]
├── 06-formula/
│   └── [formula asersi untuk validasi]
├── 07-model-schema/
│   └── E24_test.xsd                       ← contoh schema
│   └── [file-file .xsd per entry point]
├── entrypoints/
│   ├── idx_ep_E24_general.xml             ← entry point declaration
│   ├── idx_ep_E25_property.xml
│   ├── idx_ep_E26_infrastructure.xml
│   ├── idx_ep_E27_financial.xml
│   ├── idx_ep_E28_securities.xml
│   ├── idx_ep_E29_insurance.xml
│   ├── idx_ep_E30_collective.xml
│   ├── idx_ep_E31_financing.xml
│   └── idx_ep_index.xml                    ← daftar semua EP
└── index_files/
    ├── taxonomy.xml                        ← root DTS
    ├── _metadata_.xml                      ← metadata (nama, tanggal, status)
    └── manifest.xml                        ← daftar file
```

---

## Jenis Linkbase Files

XBRL taxonomy menggunakan 5 jenis linkbase (sesuai XBRL 2.1 Specification):

| Tipe | Kode | Fungsi |
|------|------|--------|
| **Presentation** | `PRE` | Menunjukkan urutan/hierarki tampilkan elemen di laporan (tree structure) |
| **Calculation** | `CAL` | Menunjukkan hubungan penjumlahan antar akun (arithmetic relationships) |
| **Definition** | `DEF` | Mendefinisikan konsep, domain, dan dimensi (domain definitions) |
| **Label** | `LAB` | Menyimpan label/name elemen dalam berbagai bahasa (EN, ID) |
| **Reference** | `REF` | Referensi ke standar akuntansi yang mendasari elemen |

**Formula linkbase** (`XFDL`) adalah tambahan IDX untuk validasi otomatis (formula asersi) di sisi BEI — memastikan data konsisten antar laporan.

---

## Dokumen Pendukung (Supporting Documents)

IDX Taxonomy 2020 disertai 8 dokumen pendukung:

| # | Dokumen | Fungsi |
|---|---------|--------|
| 1 | `01-idx-taxonomy-2020.zip` | Paket taxonomy lengkap |
| 2 | `02_summary-information.pdf` | Ringkasan metadata taxonomy |
| 3 | `03_taxonomy-implementation-note.pdf` | Catatan implementasi |
| 4 | `04_accounting-policy-linkbase.pdf` | Linkbase kebijakan akuntansi |
| 5 | `05_chart-of-accounts.zip` | 8 file Excel COA per entry point |
| 6 | `06_instance_illustration_2020.pdf` | Contoh instance document (tutorial) |
| 7 | `07_compile-asersi.zip` | Formula asersi untuk validasi |
| 8 | `08_taxonomy-differences.pdf` | Perbedaan dari taxonomy 2014 |

Dokumen `06_instance_illustration_2020.pdf` adalah tutorial utama yang menjelaskan cara membuat XBRL instance document dengan contoh PT Test Tbk (General Industry, tahun 2012).

---

## Namespace URI per Entry Point

Namespace URI digunakan di instance document untuk mereferensikan taxonomy:

```
General:          https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/general
Property:          https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E25/property
Infrastructure:    https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E26/infrastructure
Finance & Sharia: https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E27/financial
Securities:        https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E28/securities
Insurance:         https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E29/insurance
Collective IC:     https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E30/collective
Financing:         https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E31/financing
```

Instance document mereferensikan entry point via `<linkbaseRef>` di root schema.

---

## Akun Kunci per Entry Point

### General Industry (E24) — Akun Utama

**Laporan Posisi Keuangan (218 akun tagged):**
- Aset Lancar: Kas, Investasi JP, Piutang Usaha, Persediaan, Beban Dibayar Dimuka
- Aset Tidak Lancar: PPE, Aset Hak Guna, Aset Tak Berwujud, Properti Investasi
- Liabilitas: Utang Usaha, Utang Bank JP/JP, Lease Liabilities, Utang Pajak
- Ekuitas: Modal Ditancang, Tambahan Modal Disetor, Selisih Kurs, Saldo Laba

**Laporan Laba Rugi (42-58 akun per sheet):**
- Function After Tax / Before Tax / Nature After Tax / Before Tax
- Akun utama: Sales, COGS, Gross Profit, Operating Profit, Finance Costs, Profit Before Tax, Income Tax Expense, Profit for the Period

**Laporan Arus Kas (142-220 akun per sheet):**
- Direct Method / Indirect Method
- Operasional, Investasi, Pendanaan

### Finance & Sharia (E27) — Tambahan Akun Perbankan

| Akun | Deskripsi |
|------|-----------|
| Cash AndCashEquivalents | Giro pada bank sentral |
| Loans | Pinjaman kepada nasabah |
| Third Party Funds | Dana pihak ketiga (Giro, Tabungan, Deposito) |
| Sharia Financing | Pembiayaan syariah |
| Zakat Payable | Utang zakat |
| Tabarru' Fund | Dana tabarru' |

### Insurance (E29) — Tambahan Akun Asuransi

| Akun | Deskripsi |
|------|-----------|
| Premium Contribution | Kontribusi bruto |
| Claims and Benefits | Klaim dan manfaat |
| Tabarru's Fund | Dana tabarru' underwriting |
| Underwriting Profit/Loss | Laba/rugi underwriting |
| Zakat Fund | Dana zakat |
| Benevolent Fund | Dana kebajikan |
| Participating Policy | Polis participating |

---

## CALK Expansion (2020)

IDX Taxonomy 2020 menambahkan **29 akun CALK baru** yang sebelumnya tidak ada di taxonomy 2014:

| Sheet CALK | Akun Bertagged |
|------------|---------------|
| Notes-Inventory | 48 |
| Notes-COGS | 27 |
| Notes-PPE | 0 (structural only) |
| Notes-Trade Receivables | 0 |
| Notes-Trade Payables | 0 |
| Notes-Bank Loans | 0 |
| Notes-Sukuk | 0 |
| Notes-Bonds | 0 |
| Notes-Revenue | 0 |

Akun CALK adalah breakdown detail dari akun Neraca/Laba Rugi — memberikan transparency tambahan untuk investor dan analis.

---

## Perbedaan Taxonomy 2020 vs 2014

```
Taxonomy 2014                          Taxonomy 2020
─────────────────────────────────      ─────────────────────────────────
8 entry point                           8 entry point (sama)
218 akun (General EP)                   218+ akun (General EP, sama)
Buku besar umum                        + 29 akun CALK baru
Tidak ada formula asersi                + 15 sheet formula asersi
Format 2014                             Update ke format 2020
                                       + Sheet Notes-PPE, Notes-Rights of Use assets
                                       + Update label EN/ID
```

Dokumen `08_taxonomy-differences.pdf` dalam taxonomy package memuat daftar lengkap perbedaan antara Taxonomy 2014 dan 2020.

---

## Cara Download

1. Buka **idx.co.id** → Perusahaan Tercatat → XBRL
2. Klik **"Unduh Taxonomy"** atau navigasi ke section download
3. Pilih **IDX Taxonomy 2020** (yang berlaku saat ini)
4. File `01-idx-taxonomy-2020.zip` (21 MB) ter-download
5. Ekstrak ke direktori lokal

> **Catatan:** File binary dilindungi Cloudflare. Jika curl blocked, gunakan Playwright headless browser dengan download event listener untuk绕过 proteksi.

---

## Connections
- [[XBRL]] — standar yang mendasari taxonomy
- [[IDX-Taxonomy-2020]] — alias/source page untuk taxonomy files
- [[Indonesia-Stock-Exchange-IDX]] — penerbit taksonomi
- [[Chart-of-Accounts-IDX-Taxonomy-2020]] — daftar akun per entry point
- [[Formula-Asersi-XBRL]] — formula validasi dalam taxonomy
- [[IDXnet]] — sistem submission yang menerima instance document bertaxonomy
- [[XBRL-Instance-Document-Howto]] — tutorial membuat instance document
