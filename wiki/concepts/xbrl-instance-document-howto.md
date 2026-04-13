---
title: XBRL Instance Document — Panduan Pembuatan dan Contoh Lengkap
date: 2026-04-12
tags: [xbrl, instance-document, tutorial, bagaimana-membuat, id-x, contoh]
sources: [idx-xbrl-2020-files]
links: [[XBRL], [IDX-Taxonomy-2020], [Chart-of-Accounts-IDX-Taxonomy-2020], [Formula-Asersi-XBRL]]
---

# XBRL Instance Document — Panduan Pembuatan dan Contoh Lengkap

**Summary:** Panduan step-by-step membuat XBRL instance document untuk BEI — mulai dari pilih entry point, pilih linkbase, buat schema, isi data, validasi, sampai kirim via IDXnet. Dilengkapi contoh lengkap XML instance document untuk PT Test Tbk.

> **Source:** `06_instance_illustration_2020.pdf` (IDX Taxonomy 2020 Handbook) + `idx-taxonomy-2020.zip` (linkbase files)

---

## Apa Itu Instance Document?

Instance document adalah **file XML** yang berisi data keuangan aktual perusahaan, di-tag menggunakan elemen dari taxonomy. File ini yang dikirim ke BEI.

```
Laporan Keuangan (PDF/Excel)
        │
        ▼ mapping / tagging
Instance Document (XML) ──── kirim ke BEI via IDXnet
        │
        ▼ baca / konsumsi
Investor, Analis, DJP, OJK
```

---

## Langkah 1: Pilih Entry Point

Berdasarkan sektor/subsektor perusahaan Anda:

| Sektor BEI | Subsektor | Entry Point |
|-----------|-----------|-------------|
| Agriculture, Mining, Basic Industry, Consumer Goods, Misc | Semua subsektor | **General Industry** |
| Property & Real Estate | — | **Property Industry** |
| Infrastructure, Utilities, Transportation | — | **Infrastructure Industry** |
| Finance | Bank | **Financial & Sharia** |
| Finance | Securities Company | **Securities Industry** |
| Finance | Insurance | **Insurance Industry** |
| Finance | Investment Fund / Mutual Fund | **Collective Investment Contract** |
| Finance | Financing | **Financing Industry** |

**Contoh:** PT Test Tbk bergerak di Basic Industry — sektor Pulp & Paper → Entry Point = **General Industry**

---

## Langkah 2: Pilih Linkbase (Form/Laporan)

Setelah tahu entry point, pilih **6 form pelaporan**:

| # | Form | Linkbase Code (General) | Sheet di COA |
|---|------|--------------------------|--------------|
| 1 | DEI (Document Entity Information) | `[100000]` | `DEI` |
| 2 | Laporan Posisi Keuangan (Neraca) | `[1210000]` atau `[1220000]` | `BSLancar\|TidakLancar` atau `BSLikuiditas` |
| 3 | Laporan Laba Rugi Komprehensif | `[1311000]` / `[1321000]` / `[1312000]` / `[1322000]` | `PL-Function/PL-Nature-AfterTax/BeforeTax` |
| 4 | Laporan Perubahan Ekuitas | `[1410000]` | `ChangesOfEquity` |
| 5 | Laporan Arus Kas | `[1510000]` (direct) atau `[1520000]` (indirect) | `CF-Direct` / `CF-Indirect` |
| 6 | Catatan Atas Laporan Keuangan (CALK) | Berbagai kode (1620100, 1630000, dll.) | `Notes-*` |

---

## Langkah 3: Buat Taxonomy Schema (XSD)

Dari linkbase yang dipilih, generate file `.xsd` (XML Schema). Schema mendefinisikan **role** dan **struktur hierarki** laporan untuk instance document spesifik perusahaan.

Schema naming convention:
```
{CompanyCode}{PeriodEndDate}.xsd
Contoh: TEST2012-12-31.xsd
```

Schema reference di instance document pointing ke:
```
https://www.idx.co.id/xbrl/taxonomy/2020-01-01/ep/E24/general
```

---

## Langkah 4: Buat Instance Document (XML)

Isi data keuangan perusahaan ke dalam template XML. Proses ini disebut **tagging** — setiap angka di laporan keuangan dipetakan ke tag XBRL yang sesuai di taxonomy.

### Struktur Instance Document

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!--
  Instance Document PT Test Tbk
  Taxonomy: IDX Taxonomy 2020, General Industry Entry Point
  Laporan: Tahun 2012
-->
<xbrl xmlns="http://www.xbrl.org/2003/instance"
       xmlns:xlink="http://www.w3.org/1999/xlink"
       xmlns:idx="https://www.idx.co.id/xbrl/taxonomy/2020-01-01"
       xmlns:iso4217="http://www.xbrl.org/2003/iso4217"
       xmlns:xbrli="http://www.xbrl.org/2003/instance">

  <!-- Context: laporan periode berjalan -->
  <context id="current">
    <entity>
      <identifier scheme="http://www.idx.co.id/entity">TEST</identifier>
    </entity>
    <period>
      <instant>2012-12-31</instant>
    </period>
  </context>

  <!-- Context: laporan periode sebelumnya -->
  <context id="prior">
    <entity>
      <identifier scheme="http://www.idx.co.id/entity">TEST</identifier>
    </entity>
    <period>
      <instant>2011-12-31</instant>
    </period>
  </context>

  <!-- Unit: Rupiah Indonesia -->
  <unit id="U-IDR">
    <measure>iso4217:IDR</measure>
  </unit>

  <!-- ========== DATA DEI ========== -->
  <!-- Entity Name -->
  <idx:EntityName contextRef="current">PT Test Tbk</idx:EntityName>
  <idx:EntityName contextRef="prior">PT Test Tbk</idx:EntityName>

  <!-- Entity Code -->
  <idx:EntityCode contextRef="current">TEST</idx:EntityCode>
  <idx:EntityIdentificationNumber contextRef="current">111</idx:EntityIdentificationNumber>

  <!-- Industry -->
  <idx:EntityMainIndustry contextRef="current">Umum / General</idx:EntityMainIndustry>
  <idx:Sector contextRef="current">3. Basic Industry And Chemicals</idx:Sector>
  <idx:Subsector contextRef="current">38. Pulp & Paper</idx:Subsector>

  <!-- Entity Type -->
  <idx:TypeOfEntity contextRef="current">Local Company - Indonesia Jurisdiction</idx:TypeOfEntity>
  <idx:TypeOfListedSecurities contextRef="current">Saham / Stock</idx:TypeOfListedSecurities>
  <idx:TypeOfBoardOnWhichEntityIsListed contextRef="current">Utama / Main</idx:TypeOfBoardOnWhichEntityIsListed>

  <!-- Financial Statements Type -->
  <idx:WhetherFinancialStatementsOfAnIndividualEntityOrAGroupOfEntities contextRef="current">
    Entitas grup / Group entity
  </idx:WhetherFinancialStatementsOfAnIndividualEntityOrAGroupOfEntities>
  <idx:PeriodOfFinancialStatementsSubmissions contextRef="current">Tahunan / Annual</idx:PeriodOfFinancialStatementsSubmissions>

  <!-- Reporting Period -->
  <idx:CurrentPeriodStartDate contextRef="current">2012-01-01</idx:CurrentPeriodStartDate>
  <idx:CurrentPeriodEndDate contextRef="current">2012-12-31</idx:CurrentPeriodEndDate>
  <idx:PriorYearEndDate contextRef="current">2011-12-31</idx:PriorYearEndDate>
  <idx:PriorPeriodStartDate contextRef="current">2011-01-01</idx:PriorPeriodStartDate>
  <idx:PriorPeriodEndDate contextRef="current">2011-12-31</idx:PriorPeriodEndDate>

  <!-- Currency & Rounding -->
  <idx:DescriptionOfPresentationCurrency contextRef="current">Rupiah / IDR</idx:DescriptionOfPresentationCurrency>
  <idx:LevelOfRoundingUsedInFinancialStatements contextRef="current">Satuan Penuh / Full Amount</idx:LevelOfRoundingUsedInFinancialStatements>

  <!-- Audit -->
  <idx:TypeOfReportOnFinancialStatements contextRef="current">Diaudit / Audited</idx:TypeOfReportOnFinancialStatements>
  <idx:TypeOfAuditorsOpinion contextRef="current">Wajar Tanpa Pengecualian / Unqualified</idx:TypeOfAuditorsOpinion>
  <idx:DateOfAuditorsOpinionOrResultOfReviewReport contextRef="current">2013-03-25</idx:DateOfAuditorsOpinionOrResultOfReviewReport>
  <idx:CurrentYearAuditor contextRef="current">Public Accountant A</idx:CurrentYearAuditor>
  <idx:NameOfCurrentYearAuditSigningPartner contextRef="current">John Doe</idx:NameOfCurrentYearAuditSigningPartner>
  <idx:PriorYearAuditor contextRef="current">Public Accountant B</idx:PriorYearAuditor>
  <idx:NameOfPriorYearAuditSigningPartner contextRef="current">Alice and Bob</idx:NameOfPriorYearAuditSigningPartner>

  <!-- Compliance -->
  <idx:WhetherInComplianceWithBAPEPAMLKVIIIAG11Rules
       contextRef="current">Ya / Yes</idx:WhetherInComplianceWithBAPEPAMLKVIIIAG11Rules>
  <idx:WhetherInComplianceWithBAPEPAMLKVIIIATwoRules
       contextRef="current">Ya / Yes</idx:WhetherInComplianceWithBAPEPAMLKVIIIATwoRules>

  <!-- ========== NERACA — LAPORAN POSISI KEUANGAN ========== -->
  <!-- Aset Lancar -->
  <idx:CashAndCashEquivalents
       contextRef="current"
       unitRef="U-IDR"
       decimals="0"
       sign="+">3337357407919</idx:CashAndCashEquivalents>
  <idx:CashAndCashEquivalents
       contextRef="prior"
       unitRef="U-IDR"
       decimals="0"
       sign="+">2174560697339</idx:CashAndCashEquivalents>

  <idx:CurrentRestrictedFundsAndCurrentFinancialAssets
       contextRef="current"
       unitRef="U-IDR"
       decimals="0"
       sign="+">500000000000</idx:CurrentRestrictedFundsAndCurrentFinancialAssets>
  <idx:CurrentRestrictedFundsAndCurrentFinancialAssets
       contextRef="prior"
       unitRef="U-IDR"
       decimals="0"
       sign="+">500000000000</idx:CurrentRestrictedFundsAndCurrentFinancialAssets>

  <idx:OtherCurrentFinancialAssets
       contextRef="current"
       unitRef="U-IDR"
       decimals="0"
       sign="+">3603435991596</idx:OtherCurrentFinancialAssets>
  <idx:OtherCurrentFinancialAssets
       contextRef="prior"
       unitRef="U-IDR"
       decimals="0"
       sign="+">1671821100562</idx:OtherCurrentFinancialAssets>

  <!-- Piutang Usaha — Pihak Ketiga -->
  <idx:TradeReceivablesThirdParties
       contextRef="current"
       unitRef="U-IDR"
       decimals="0"
       sign="+">591205993335</idx:TradeReceivablesThirdParties>
  <idx:TradeReceivablesThirdParties
       contextRef="prior"
       unitRef="U-IDR"
       decimals="0"
       sign="+">561856099019</idx:TradeReceivablesThirdParties>

  <!-- Piutang Usaha — Pihak Berelasi -->
  <idx:TradeReceivablesRelatedParties
       contextRef="current"
       unitRef="U-IDR"
       decimals="0"
       sign="+">3171020453</idx:TradeReceivablesRelatedParties>
  <idx:TradeReceivablesRelatedParties
       contextRef="prior"
       unitRef="U-IDR"
       decimals="0"
       sign="+">2779461708</idx:TradeReceivablesRelatedParties>

  <!-- Piutang Lease Lancar -->
  <idx:CurrentFinanceLeaseReceivables
       contextRef="current"
       unitRef="U-IDR"
       decimals="0"
       sign="+">500000000000</idx:CurrentFinanceLeaseReceivables>
  <idx:CurrentFinanceLeaseReceivables
       contextRef="prior"
       unitRef="U-IDR"
       decimals="0"
       sign="+">500000000000</idx:CurrentFinanceLeaseReceivables>

</xbrl>
```

> **File contoh lengkap** (`wiki/outputs/PT-Test-Tbk-2012-Instance-Document.xml`) tersedia di direktori outputs.

---

## Langkah 5: Validasi Data

### A. Calculation Link (kalkulasi otomatis)

XBRL viewer/software mengecek hubungan aritmatika antar akun:
- Total Aset = Aset Lancar + Aset Tidak Lancar ✓
- Total Kewajiban + Ekuitas = Total Aset ✓

### B. Formula Asersi (validasi BEI)

Gunakan `07_compile-asersi.xlsx` untuk validasi:
- **Asersi Nilai:** Total piutang usaha di Neraca = Total di CALK
- **Asersi Keberadaan:** Semua field wajib terisi

### Contoh Error yang Dideteksi

```
SEBELUM PERBAIKAN:
  Gross Profit (Laba Kotor): Rp 591.205.993.335  ← SALAH (sama dengan piutang!)

SESUDAH PERBAIKAN:
  Gross Profit (Laba Kotor): Rp XXXXXXXXXXXXXXXX  ← BENAR
```

---

## Langkah 6: Kirim ke BEI via IDXnet

```
File yang harus dikirim (.zip):
├── TEST2012-12-31.xbrl    ← Instance document (WAJIB)
├── TEST2012-12-31.xsd     ← Schema (WAJIB)
└── formula.xfdl            ← Formula link (opsional, tapi direkomendasikan)
```

### Submit via IDXnet

1. Buka **IDXnet** → https://idxnet.idx.co.id
2. Login dengan user perusahaan (emiten)
3. Pilih menu: **Pelaporan XBRL / XBRL Filing**
4. Upload file ZIP instance document
5. Pilih **periode pelaporan** dan **entry point**
6. Klik **Submit / Kirim**
7. Sistem BEI akan otomatis menjalankan validasi:
   - ✅ Lolos → status "Diterima" + notifikasi email
   - ❌ Gagal → error message per akun + harus perbaiki & resubmit

### Kepatuhan & Sanksi

| Kondisi | Konsekuensi |
|---------|------------|
| Lolos validasi | Data langsung dipublikasikan di idx.co.id |
| Tidak kirim tepat waktu | Notasi **L** (belum lapkeu) |
| Gagal validasi asersi | Request perbaikan dari BEI |
| Terlambat > 6 bulan | Notasi **Y** (belum RUPST) + sanksi OJK |

---

## Tool untuk Membuat XBRL

| Tool | Jenis | Keterangan |
|------|-------|-----------|
| **ABF Java Client** | Software BEI | Disediakan gratis oleh BEI via idx.co.id |
| **Fujitsu Interstage XWand** | Software | XBRL authoring tool berlisensi |
| **CoreFiling Seahorse** | Software | XBRL instance viewer & editor |
| **Arelle** | Open source | XBRL validation dan viewing (free) |
| **Excel to XBRL converter** | Plugin | Beberapa vendor menyediakan |

> **ABF Java Client** bisa didownload gratis dari idx.co.id (juga termasuk di taxonomy package).

---

## Contoh Alur Tagging

```
Laporan Keuangan PT Test Tbk (PDF/Excel)
──────────────────────────────────────────────────
Kas dan setara kas:
  2012: Rp 3.337.357.407.919
  2011: Rp 2.174.560.697.339

  ↓ mapping ke taxonomy tag
  ↓
  idx:CashAndCashEquivalents
    contextRef="current"   → instant = 2012-12-31
    unitRef="U-IDR"        → mata uang IDR
    sign="+"              → debit balance
    → 3337357407919       ← angka tanpa pemisah

Piutang usaha pihak ketiga:
  2012: Rp 591.205.993.335
  2011: Rp 561.856.099.019

  ↓ mapping
  ↓
  idx:TradeReceivablesThirdParties
    contextRef="current"
    → 591205993335

Piutang usaha pihak berelasi:
  2012: Rp 3.171.020.453
  2011: Rp 2.779.461.708

  ↓ mapping
  ↓
  idx:TradeReceivablesRelatedParties
    contextRef="current"
    → 3171020453
```

---

## Ringkasan Workflow

```
┌──────────────────────────────────────────────┐
│ 1. Download IDX Taxonomy 2020               │
│    (01-idx-taxonomy-2020.zip)               │
└────────────────────┬───────────────────────┘
                     │
┌────────────────────▼───────────────────────┐
│ 2. Pilih Entry Point sesuai sektor          │
│    General / Property / Infrastructure /   │
│    Financial & Sharia / Securities /        │
│    Insurance / Collective IC / Financing     │
└────────────────────┬───────────────────────┘
                     │
┌────────────────────▼───────────────────────┐
│ 3. Pilih Linkbase (6 form laporan)         │
│    DEI + Neraca + Laba Rugi +             │
│    Perubahan Ekuitas + Arus Kas + CALK     │
└────────────────────┬───────────────────────┘
                     │
┌────────────────────▼───────────────────────┐
│ 4. Generate Schema (.xsd)                  │
│    sesuai kombinasi entry point + linkbase │
└────────────────────┬───────────────────────┘
                     │
┌────────────────────▼───────────────────────┐
│ 5. Tagging: isi data ke template XML      │
│    (semua angka dari laporan keuangan)    │
└────────────────────┬───────────────────────┘
                     │
┌────────────────────▼───────────────────────┐
│ 6. Validasi (calculation + formula)        │
│    Perbaiki jika ada error                 │
└────────────────────┬───────────────────────┘
                     │
┌────────────────────▼───────────────────────┐
│ 7. Submit via IDXnet                      │
│    idxnet.idx.co.id                       │
└────────────────────┬───────────────────────┘
                     │
         ┌───────────▼───────────┐
         │  ✅ Diterima BEI      │
         │  Dipublikasikan       │
         │  Masuk Stock Screener │
         └─────────────────────┘
```

## Connections
- [[XBRL]] — standar yang mendasari instance document
- [[IDX-Taxonomy-2020]] — taxonomy tempat tag berasal
- [[Chart-of-Accounts-IDX-Taxonomy-2020]] — daftar akun/tag yang digunakan
- [[Formula-Asersi-XBRL]] — validasi yang harus dilewati
- [[IDXnet]] — platform submission ke BEI
- [[Notasi-Khusus]] — sanksi jika tidak patuh
