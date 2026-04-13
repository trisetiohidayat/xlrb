---
title: IDX XBRL — Analisis Mendalam Sistem Pelaporan Elektronik BEI
date: 2026-04-12
tags: [synthesis, xbrl, indonesia, laporan-keuangan, pasar-modal, regulasi]
sources: [idx-xbrl-perusahaan-tercatat]
links: [[Indonesia-Stock-Exchange-IDX], [XBRL], [IDXnet]]
---

# IDX XBRL — Analisis Mendalam Sistem Pelaporan Elektronik BEI

**Summary:** IDX XBRL adalah sistem pelaporan berbasis standar XBRL yang digunakan oleh 958 Perusahaan Tercatat di BEI sejak 2015, memfasilitasi keterbukaan informasi kepada 24.959+ investor dengan taksonomi berbasis PSAK dan kerja sama strategis bersama DJP dan OJK.

## Gambaran Umum

XBRL (_eXtensible Business Reporting Language_) adalah standar komunikasi elektronik yang secara universal digunakan untuk transmisi dan pertukaran informasi bisnis di pasar modal Indonesia. BEI mengimplementasikan XBRL sebagai bagian dari transformasi digital keterbukaan informasi Perusahaan Tercatat.

### Angka Kunci

| Metrik | Nilai |
|--------|-------|
| Perusahaan Tercatat | 958 |
| Pengumuman Keterbukaan Informasi | 24.959+ |
| Kepatuhan Pelaporan XBRL (Q3 2019) | 95% |
| Tahun Penerapan Wajib | 2015 |
| Entry Point Taksonomi | 8 |
| Jumlah Peraturan BEI | 25 |

## Kronologi Implementasi

```
2012  ─── BEI mulai kembangkan XBRL
   │
2014  ─── IDX Taxonomy 2014 diterbitkan (30 Apr)
   │       ↳ Acknowledgement XBRL International (5 Jun)
   │
2015  ─── Kewajiban XBRL dimulai (2 Nov)
   │
2019  ─── Kerja sama DJP × BEI (25 Jan)
   │       ↳ Pemanfaatan data XBRL untuk perpajakan
   │
2020  ─── IDX Taxonomy 2020 (23 Okt) ← saat ini berlaku
```

## Ekosistem Institusi Pasar Modal Indonesia

XBRL IDX beroperasi dalam ekosistem multi-institusi yang saling terkait:

```
                    ┌──────────────────┐
                    │       OJK        │
                    │  Regulator Utama │
                    └────────┬─────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         ▼                   ▼                   ▼
┌────────────────┐  ┌────────────────┐  ┌────────────────┐
│      BEI       │  │     KSEI      │  │    IDClear    │
│  Pengembangan  │  │  Kustodian &  │  │   Kliring     │
│  XBRL/Taksonomi│  │   Settlement  │  │   Derivatif   │
└────────────────┘  └────────────────┘  └────────────────┘
         │
         ▼
┌────────────────┐  ┌────────────────┐  ┌────────────────┐
│  Perusahaan    │  │  DJP (Dirjen   │  │  Investor &    │
│  Tercatat      │  │  Pajak)        │  │  Analis       │
│  (958 emiten)  │  │  Data XBRL    │  │  Konsumsi Data│
└────────────────┘  └────────────────┘  └────────────────┘
```

### Peran Setiap Institusi

| Institusi | Akronim | Fungsi |
|----------|---------|--------|
| Otoritas Jasa Keuangan | OJK | Regulator utama pasar modal |
| PT Bursa Efek Indonesia | BEI/IDX | Pengembangan XBRL, pengelolaan taksonomi |
| PT Kustodian Sentral Efek Indonesia | KSEI | Penyimpanan efek, settlement |
| PT Indonesia Clearing House | IDClear | Kliring derivatif |
| PT Penjaminan Bijak Indonesia | IDScore/PBK | Penjaminan & penilaian efek |
| Perhimpunan Efek Indonesia | PEI | Asosiasi pelaku pasar modal |
| PT Pemeringkat Efek Indonesia | Pefindo | Credit rating obligasi |
| PT Indonesia SIPF | SIPF | Asuransi perlindungan investor |
| The Indonesian CM Institute | TICMI | Edukasi & pelatihan pasar modal |
| Directorate General of Taxes | DJP | Pemanfaatan data XBRL untuk perpajakan |

## Taksonomi IDX Taxonomy 2020

### Struktur Taksonomi

IDX Taxonomy 2020 merupakan pengembangan dari IDX Taxonomy 2014, dengan cakupan yang lebih luas:

**5 Jenis Laporan Keuangan:**
1. Laporan Posisi Keuangan (Neraca)
2. Laporan Laba Rugi Komprehensif
3. Laporan Perubahan Ekuitas
4. Laporan Arus Kas
5. Catatan Atas Laporan Keuangan (CALK)

**8 Entry Point Industri:**

| # | Entry Point | Deskripsi |
|---|-------------|-----------|
| 1 | Industri Umum | General Industry |
| 2 | Industri Properti | Property Industry |
| 3 | Industri Infrastruktur | Infrastructure Industry |
| 4 | Industri Keuangan & Syariah | Financial and Sharia Industry |
| 5 | Industri Sekuritas | Securities Industry |
| 6 | Industri Asuransi | Insurance Industry |
| 7 | Kontrak Investasi Kolektif | Collective Investment Contract |
| 8 | Industri Pembiayaan | Financing Industry |

### Ekspansi CALK 2020 (29 Akun Baru)

**Semua Entry Point:**
- Kebijakan Akuntansi, Persediaan, Aset Tetap, Aset Hak Guna
- Harga Pokok Penjualan, Wesel Bayar
- Utang Bank Jangka Panjang/Pendek, Obligasi, Sukuk
- Pendapatan & Piutang Usaha (berdasarkan pihak, mata uang, umur, wilayah)

**Entry Point Keuangan & Syariah:**
- Pinjaman/Pembiayaan Syariah, Giro Wadiah
- Tabungan Wadiah, Deposito Berjangka
- Dana Syirkah Temporer, Pendapatan/Beban Bunga & Syariah

**Entry Point Asuransi:**
- Laba Rugi Underwriting Dana Tabarru'
- Laporan Perubahan Dana Tabarru' dan Dana Tabungan

### Dokumen Pendukung

| Dokumen | Fungsi |
|---------|--------|
| `01-idx-taxonomy-2020.zip` | File taxonomy + instance document |
| `02_summary_information.pdf` | Dokumentasi struktur taksonomi |
| `03_information_version.pdf` | Changelog/perubahan versi |
| `04_idx_taxonomy_2020_guide.pdf` | Panduan penggunaan |
| `05_chart_of_accounts.zip` | Daftar akun lengkap |
| `06_instance_illustration.pdf` | Tutorial pembuatan instance |
| `07_compile_asersi.xlsx` | Formula validasi asersi |
| `08_listed_companies_by_entry_point.pdf` | Mapping emiten × entry point |

## Peraturan BEI Terkait XBRL

### Peraturan Utama

| Nomor | Judul | Relevansi XBRL |
|-------|-------|----------------|
| I-E | Kewajiban Penyampaian Informasi | **Langsung** — mengatur kewajiban XBRL |
| I-A | Pencatatan Saham & Efek Bersifat Ekuitas | Konteks pencatatan |
| I-N | Delisting dan Relisting | Implikasi pengakhiran XBRL |
| I-L | Suspensi Efek | Sanksi atas ketidakpatuhan |

### Sanksi atas Ketidakpatuhan XBRL

Perusahaan yang tidak memenuhi kewajiban XBRL dapat dikenakan:
- **Suspensi** perdagangan efek (Peraturan I-L)
- **Notasi Khusus** pada papan pemantauan
- Sanksi administratif lainnya sesuai peraturan BEI

## Alur Kerja Pelaporan XBRL

```
┌─────────────────────────────────────────────────────────────┐
│                 PERUSAHAAN TERCATAT                          │
│  1. Siapkan data dari sistem akuntansi internal              │
│  2. Mapping ke format XBRL sesuai taksonomi IDX              │
│  3. Generate instance document (.xml)                          │
│  4. Submit melalui IDXnet                                     │
└────────────────────┬────────────────────────────────────────┘
                     │ submit via IDXnet / e-Reporting Portal
                     ▼
┌─────────────────────────────────────────────────────────────┐
│               BURSA EFEK INDONESIA (BEI)                    │
│  1. Validasi format XBRL                                   │
│  2. Integrate ke sistem pelaporan                            │
│  3. Publikasi ke portal publik                               │
│  4. Distribusi ke stakeholder                               │
└────────────────────┬────────────────────────────────────────┘
                     │
          ┌──────────┼──────────┐
          ▼          ▼          ▼
    ┌──────────┐ ┌────────┐ ┌──────────┐
    │  INVESTOR │ │  DJP   │ │   OJK    │
    │& ANALIS  │ │(Pajak) │ │         │
    └──────────┘ └────────┘ └──────────┘
```

## Manfaat Multi-Pihak

### Bagi Perusahaan Tercatat
- Efisiensi penyampaian laporan
- Standarisasi format pelaporan
- Pengurangan risiko ketidakpatuhan regulasi

### Bagi Investor
- Akses data yang seragam dan comparable
- Analisis lintas perusahaan lebih mudah
- Validasi otomatis mengurangi kesalahan data

### Bagi Regulator (OJK & DJP)
- Pengumpulan data yang terstruktur dan otomatis
- Monitoring kepatuhan real-time
- Integrasi data untuk pengawasan dan perpajakan

### Bagi BEI
- Business Intelligence untuk evaluasi & monitoring
- Peningkatan daya saing produk data
- Keterbukaan informasi pasar modal

## Keterbukaan Informasi: Tipe Pengumuman

Portal keterbukaan informasi menampilkan 5 kategori utama pengumuman:

1. **Laporan Bulanan Registrasi Pemegang Efek (PTPS)** — perubahan struktur pemegang saham
2. **Laporan Tahunan & Keberlanjutan (ESG)** — annual report dan sustainability report
3. **Keterbukaan Informasi Material** — perubahan komite, alamat, NPWP, Corsec, Audit
4. **Delisting/Penghentian Pencatatan** — pengakhiran pencatatan saham
5. **Laporan Harian Reksa Dana** — NAV dan komposisi portofolio

## Notasi Khusus & Monitoring Emiten

BEI memantau 958 Perusahaan Tercatat melalui **sistem Notasi Khusus** — 16 jenis penanda otomatis:

**Kategori Pemicu:** Pailit (B), PKPU (M), Ekuitas Negatif (E), Opini Adverse/Disclaimer (A/D), Belum Lapkeu (L), Tidak Ada Pendapatan (S), Perkara Hukum Material (C), Pembatasan Regulator (Q), Belum RUPST (Y), Sanksi OJK (F/G/V), Hak Suara Multipel (N/K/I), Papan Pemantauan Khusus (X).

**Per April 2026:** 227 Perusahaan Tercatat memiliki minimal satu notasi khusus. Contoh: GOTO (K = Hak Suara Multipel), WSBP & CMPP (E+X = Ekuitas Negatif + Papan Pemantauan Khusus), SBAT (B,L,S,Y,G,X = 6 notasi sekaligus).**

## Ringkasan Regulatory Framework

XBRL IDX beroperasi di persimpangan tiga kerangka regulasi:

```
┌──────────────────────────────────────────────────────────────┐
│                    REGULATORY FRAMEWORK                      │
├──────────────────┬──────────────────┬───────────────────────┤
│     JASA KEUANGAN │   PERPAJAKAN     │    PASAR MODAL       │
│                  │                  │                       │
│  PSAK/SAK        │  DJP Work sama   │  BEI Regulations     │
│  IFRS Convergence│  XBRL for Tax    │  I-E: Kewajiban      │
│  OJK Oversight   │  E-Filing        │    Penyampaian Info   │
│                  │                  │  Listing Rules        │
└──────────────────┴──────────────────┴───────────────────────────┘
```

## Connections
- [[Indonesia-Stock-Exchange-IDX]] — entitas yang mengembangkan sistem
- [[XBRL]] — konsep dan standar teknis
- [[PSAK]] — standar akuntansi yang mendasari taksonomi
- [[Direktorat-Jenderal-Pajak]] — mitra pemanfaatan data XBRL
- [[OJK]] — regulator utama
- [[Notasi-Khusus]] — sistem monitoring 16 jenis yang memanfaatkan data XBRL
- [[IDX-Stock-Screener]] — consumption layer XBRL untuk investor
