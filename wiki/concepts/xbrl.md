---
title: XBRL
date: 2026-04-12
tags: [xbrl, pelaporan-keuangan, standar, bisnis]
sources: [idx-xbrl-perusahaan-tercatat, xbrl-international-web]
links: [[Indonesia-Stock-Exchange-IDX]], [[IDXnet]], [[XBRL-International]], [[Inline-XBRL]], [[Formula-Asersi-XBRL]], [[Arelle]], [[OIM]], [[XBRL-Global-Taxonomy]]
---

# XBRL — eXtensible Business Reporting Language

**Summary:** XBRL adalah standar pelaporan bisnis elektronik yang memungkinkan transmisi dan pertukaran informasi bisnis secara terstandarisasi, digunakan secara luas di pasar modal untuk pelaporan keuangan perusahaan tercatat.

## Definisi

**XBRL (_eXtensible Business Reporting Language_)** adalah bahasa komunikasi elektronik yang digunakan untuk transmisi dan pertukaran informasi bisnis. Dirancang khusus untuk mengkomunikasikan informasi antara pihak bisnis dan pengguna informasi keuangan seperti analis, investor, dan regulator.

## Poin Penting (Clarifikasi Umum)

XBRL sering disalahpahami. Berikut yang **BUKAN** dilakukan XBRL:

1. **Bukan software/aplikasi** — tidak menggantikan sistem yang sudah ada
2. **Bukan standar akuntansi baru** — tidak mengubah SAK/PSAK yang berlaku
3. **Bukan chart of accounts** — bukan alat penerjemah chart of accounts
4. **Tidak mengubah format pelaporan** — hanya mengubah cara informasi dilaporkan
5. **Bukan merek dagang** — merupakan standar terbuka (_open standard_)

XBRL hanya mengubah **cara** informasi dilaporkan, bukan isi informasinya.

## Struktur XBRL

### Taksonomi
Taksonomi XBRL adalah "kamus" yang berisi skema kategorisasi dengan tag khusus untuk setiap elemen data keuangan (misal: "laba bersih", "total aset"). Setiap yurisdiksi nasional dapat memiliki taksonomi sendiri karena perbedaan peraturan akuntansi.

### Instance Document
Laporan bisnis dalam format XBRL disebut _instance document_. Data di dalamnya dapat diakses, diekstrak, dan diproses secara elektronik secara interaktif.

### Tag Identifikasi
Tag pada elemen data memungkinkan pemrosesan efisien oleh perangkat lunak komputer. XBRL juga memperlihatkan hubungan antar elemen (perhitungan, pengelompokan).

### Document Entity Information (DEI)
Formulir **DEI (_Document Entity Information_)** adalah komponen wajib dalam setiap instance document XBRL di IDX. DEI berisi:
- **Informasi entitas pelapor** — nama perusahaan, kode emiten, sector/klasifikasi
- **Informasi dokumen yang dilaporkan** — jenis laporan, periode pelaporan, tanggal提交
- **Metadata tambahan** — mata uang pelaporan, satuan pengukuran, periode akuntansi

Tanpa DEI yang valid, instance document XBRL tidak akan diterima oleh sistem BEI.

## Alur Kerja XBRL

![Alur kerja XBRL IDX](http://www.idx.co.id/portals/0/StaticData/XBRL/XBRL_Flow_in_Indonesian.png)

Proses preparation laporan berbasis XBRL:
1. **Data Internal** → Perusahaan menyiapkan data dari sistem akuntansi internal
2. **Mapping** → Data dipetakan ke tag-tag taksonomi IDX yang relevan
3. **Instance Document** → Output file XML yang sesuai standar XBRL
4. **Submission** → Instance document dikirim via IDXnet ke BEI
5. **Validasi** → BEI memvalidasi formula asersi secara otomatis
6. **Distribusi** → Data XBRL tersedia untuk investor dan regulator

## Manfaat XBRL

![Manfaat XBRL](https://www.idx.co.id/StaticData/XBRL/Manfaat_XBRL.png)

1. **Standarisasi & Validasi Otomatis** — Format terstandarisasi menghasilkan data yang _comparable_; validasi otomatis meminimalisasi kesalahan input
2. **Fleksibilitas Konversi** — Dapat dikonversi ke PDF, HTML, Excel, TXT, dan format lainnya
3. **Akses Global** — Investor internasional dapat menganalisis dalam bahasa mereka sendiri
4. **Otomatisasi & Efisiensi Biaya** — Penghematan biaya, lebih cepat dan akurat; meningkatkan kualitas pengambilan keputusan
5. **Business Intelligence** — Mendukung evaluasi dan monitoring Perusahaan Tercatat oleh BEI

## Penggunaan Global

XBRL saat ini telah digunakan dalam proses pelaporan di berbagai sektor:
- Perbankan
- Asuransi
- Regulator sekuritas
- Data provider
- Perpajakan (DJP Indonesia bekerja sama dengan IDX sejak 2019)

## Di Indonesia (IDX)

- **2012:** BEI mulai mengembangkan XBRL (menggunakan IDXnet sebagai infrastruktur existing)
- **30 April 2014:** IDX Taxonomy 2014 diterbitkan, mendapat _acknowledgement_ XBRL International (5 Juni 2014)
- **2 November 2015:** Kewajiban pelaporan XBRL diterapkan — 78% kepatuhan tahun pertama
- **Q3 2019:** Kepatuhan XBRL mencapai **95%**
- **25 Januari 2019:** Kerja sama BEI dengan DJP tentang pemanfaatan data XBRL untuk perpajakan
- **23 Oktober 2020:** IDX Taxonomy 2020 diterbitkan (saat ini berlaku)

### Review Methodology
Taksonomi IDX dikembangkan dengan sample review terhadap **188 Emiten** (35% dari total populasi Perusahaan Tercatat) untuk memastikan akurasi dan kelengkapan cakupan.

### Public Review Process
Setiap taksonomi baru atau update undergo proses _public review_ — masukan dari industri dikumpulkan dan dipertimbangkan sebelum finalisasi. Ini memastikan taksonomi sesuai dengan praktik dan kebutuhan terkini.

## Roadmap: Pengembangan ke Area Disclosure

Pengembangan XBRL IDX tidak berhenti di laporan keuangan. Roadmap ke depan mencakup ekspansi ke area **_disclosure_** (pengungkapan), yang saat ini masih dalam tahap pembahasan:

| Area Disclosure | Status | Deskripsi |
|-----------------|--------|-----------|
| **Catatan Atas Laporan Keuangan (CALK)** | ✅ Sudah diimplementasikan (2020, 29 akun) | Akun-akun CALK ditambahkan bertahap ke taksonomi |
| **Kewajiban Keterbukaan Informasi Emiten** | 🔄 Dalam pembahasan | Keterbukaan informasi material (aksi korporasi, perubahan manajemen) |
| **Informasi Aksi Korporasi Emiten** | 🔄 Dalam pembahasan | Dividen, stock split, merger, dll. |
| **Disclosure tambahan lainnya** | 🔄 Dalam pembahasan | Item-item pengungkapan sesuai regulasi OJK |

Tujuan akhir: seluruh keterbukaan informasi yang saat ini disampaikan via IDXnet dalam format PDF, pada akhirnya akan terintegrasi ke dalam ekosistem XBRL.

## Technical Internals (L4 Expert)

### XBRL 2.1 Base Specification

XBRL 2.1 adalah fondasi teknis semua implementasi XBRL. Spec ini mendefinisikan:

**Core Elements:**

| Component | Fungsi |
|-----------|--------|
| `xbrli:xbrl` | Root element semua instance document |
| `xbrli:context` | Mendefinisikan entity, period, dan dimensions untuk sebuah fact |
| `xbrli:unit` | Mendefinisikan mata uang atau unit pengukuran |
| `xbrli:schemaRef` | Reference ke taxonomy schema (DTS entry point) |
| `xbrli:annotation` | Documentation/metadata |

**Context Structure:**
```xml
<xbrli:context id="ctx-2023">
  <xbrli:entity>
    <xbrli:identifier scheme="https://example.com">EMITEN-CODE</xbrli:identifier>
    <xbrli:segment>                    <!-- Dimensional only -->
      <xbrldi:explicitMember dimension="dim:IndustryAxis">ind:Manufacturing</xbrldi:explicitMember>
    </xbrli:segment>
  </xbrli:entity>
  <xbrli:period>
    <xbrli:instant>2023-12-31</xbrli:instant>   <!-- Point in time -->
    <!-- OR -->
    <xbrli:startDate>2023-01-01</xbrli:startDate>
    <xbrli:endDate>2023-12-31</xbrli:endDate>   <!-- Duration -->
  </xbrli:period>
</xbrli:context>
```

**Period Types:**
- `instant` — Balance sheet items (Aset, Liabilitas, Ekuitas) pada tanggal tertentu
- `duration` — Income/expense items (Pendapatan, Beban) untuk periode waktu

### Taxonomy Schema (DTS)

DTS (Discoverable Taxonomy Set) terdiri dari:

```
DTS
├── Schema (.xsd) — Definitions of concepts, labels, references
├── Calculation Linkbase (.xml) — Sum/total relationships (arcrole:sum)
├── Definition Linkbase (.xml) — Parent-child, dimension-member relationships
├── Presentation Linkbase (.xml) — Preferred label dan hierarki tampilan
├── Label Linkbase (.xml) — Human-readable names (dalam banyak bahasa)
└── Reference Linkbase (.xml) — Referensi ke standar/rules yang mendasari
```

### Dimensions (Dimensional Taxonomy)

XBRL Dimensions 1.0 spec memungkinkan reporting facts dengan **multiple dimensional axes**:

```xml
<!-- Non-dimensional (IDX-style) -->
<eg:Revenue contextRef="ctx-2023" unitRef="u-IDR">1000000</eg:Revenue>

<!-- Dimensional (SEC/US GAAP-style) -->
<us-gaap:RevenueBySegment contextRef="ctx-dim-2023" unitRef="u-USD">
  <us-gaap:RevenueBySegmentAxis>
    <us-gaap:RevenueAxis>
      <us-gaap:NorthAmericaMember>500000</us-gaap:NorthAmericaMember>
      <us-gaap:EuropeMember>300000</us-gaap:EuropeMember>
    </us-gaap:RevenueAxis>
  </us-gaap:RevenueBySegmentAxis>
</us-gaap:RevenueBySegment>
```

**Explicit vs Typed Dimensions:**
- **Explicit:** Member didefinisikan sebagai concept terpisah di taxonomy
- **Typed:** Member adalah typed value (string, integer) langsung di instance

### Formula Assertion Architecture

[[Formula-Asersi-XBRL]] di-define dalam formula linkbase:

```xml
<linkbase xmlns="http://www.xbrl.org/2006/linkbase"
          xmlns:cf="http://www.xbrl.org/2008/conformance-suite">
  <labelLink xlink:type="extended" xlink:role="...">
    <!-- Labels untuk concepts -->
  </labelLink>
  <formulaLink xlink:type="extended" xlink:role="...">
    <formula xlink:type="resource" xlink:label="asr-total-assets"
             id="asr-total-assets"
             xmlns:map="http://xbrl.org/2008/formula/conformance-suite">
      <!-- XBRL Formula 1.0 assertion -->
    </formula>
  </formulaLink>
</linkbase>
```

**Assertion Types:**

| Type | Cek | Contoh |
|------|-----|--------|
| **Existence assertion** | Fact MUST exist | "Revenue fact harus ada" |
| **Value assertion** | Fact harus dalam range | "Net Income >= 0 unless disclosed otherwise" |
| **Consistency assertion** | Relationship antar facts | "Total Assets = Current Assets + Non-Current Assets" |

**Formula Components:**
- `conceptFilter` — concept apa yang di-cek
- `valueFilter` — constraint pada value (equality, range, comparison)
- `variable` — fact lain yang di-reference
- `precondition` — kondisi kapan assertion aktif
- `aspect` — aspek apa yang di-cek (concept, unit, period, entity, etc.)

### IDX Specifics (L4)

**IDX Taxonomy vs SEC/US GAAP:**
- IDX mostly **non-dimensional** (lebih sederhana)
- SEC US GAAP heavily **dimensional** (segments, products, geography)
- IDX 2020 menggunakan **29 CALK accounts** (Catatan Atas Laporan Keuangan)
- Formula Asersi IDX fokus pada **Neraca ↔ CALK consistency**

**Dokumen DEI (Document Entity Information):**

DEI fields di IDX instance:

| Field | XBRL Tag | Notes |
|-------|----------|-------|
| Kode Emiten | dei:EntityCentralIndexKey | 4 huruf |
| Nama Perusahaan | dei:EntityRegistrantName | |
| Jenis Laporan | dei:DocumentType | Annual/Quarterly |
| Periode | xbrli:period | instant/duration |
| Mata Uang | xbrli:unit | IDR |
| Tanggal Submit | dei:SubmissionPresentationProgress | |

## Roadmap: Pengembangan ke Area Disclosure

Pengembangan XBRL IDX tidak berhenti di laporan keuangan. Roadmap ke depan mencakup ekspansi ke area **_disclosure_** (pengungkapan), yang saat ini masih dalam tahap pembahasan:

| Area Disclosure | Status | Deskripsi |
|-----------------|--------|-----------|
| **Catatan Atas Laporan Keuangan (CALK)** | ✅ Sudah diimplementasikan (2020, 29 akun) | Akun-akun CALK ditambahkan bertahap ke taksonomi |
| **Kewajiban Keterbukaan Informasi Emiten** | 🔄 Dalam pembahasan | Keterbukaan informasi material (aksi korporasi, perubahan manajemen) |
| **Informasi Aksi Korporasi Emiten** | 🔄 Dalam pembahasan | Dividen, stock split, merger, dll. |
| **Disclosure tambahan lainnya** | 🔄 Dalam pembahasan | Item-item pengungkapan sesuai regulasi OJK |

Tujuan akhir: seluruh keterbukaan informasi yang saat ini disampaikan via IDXnet dalam format PDF, pada akhirnya akan terintegrasi ke dalam ekosistem XBRL.

## Connections
- [[Indonesia-Stock-Exchange-IDX]] — penerbit taksonomi XBRL Indonesia
- [[IDXnet]] — sistem portal pelaporan yang menjadi infrastruktur submission XBRL
- [[XBRL-International]] — organisasi standar global
- [[Inline-XBRL]] — Inline XBRL vs plain XBRL
- [[Arelle]] — open source parser dan validator
- [[OIM]] — Open Information Model, future XBRL
- [[XBRL-Global-Taxonomy]] — perbandingan global taxonomy
- [[Formula-Asersi-XBRL]] — formula validasi Neraca ↔ CALK dalam instance document
- [[PSAK]] — standar akuntansi yang menjadi dasar taksonomi IDX
- [[Direktorat-Jenderal-Pajak]] — mitra pemanfaatan data XBRL
- [[Notasi-Khusus]] — notasi L dipicu oleh ketidakpatuhan pelaporan XBRL
- [[IDX-Stock-Screener]] — data keuangan screener berasal dari laporan XBRL
- [[IDX-Taxonomy-2020]] — taxonomy package (ZIP) yang di-download dari idx.co.id
- [[Chart-of-Accounts-IDX-Taxonomy-2020]] — daftar akun/tag XBRL per entry point
- [[XBRL-Parsers-Tools]] — tools dan software ekosistem XBRL
