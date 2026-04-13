---
title: Formula Asersi XBRL — Validasi Konsistensi Laporan Keuangan
date: 2026-04-12
tags: [xbrl, formula, asersi, validasi, id-x, laporan-keuangan]
sources: [idx-xbrl-2020-files]
links: [[XBRL], [IDX-Taxonomy-2020]]
---

# Formula Asersi XBRL — Validasi Konsistensi Laporan Keuangan

**Summary:** Formula asersi adalah aturan validasi otomatis yang memastikan konsistensi antar akun dalam instance document XBRL — menjamin bahwa nilai di laporan posisi keuangan cocok dengan nilai di catatan atas laporan keuangan (CALK), dan semua akun yang wajib diisi memang terisi.

> **Source:** `raw/assets/07_compile-asersi.xlsx` — Formula Asersi IDX Taxonomy 2020
> **15 sheet** — satu per jenis akun CALK

## Apa Itu Asersi?

Dalam konteks XBRL, **asersi** adalah pernyataan/kondisi yang **harus benar** dalam laporan keuangan. BEI menyediakan formula dalam format XBRL untuk memvalidasi dua jenis asersi:

| Jenis | Penjelasan | Contoh |
|-------|-----------|--------|
| **Asersi Nilai** | Nilai di Neraca/Laba Rugi harus konsisten dengan nilai di CALK | Total piutang usaha di Neraca = Total piutang usaha di CALK |
| **Asersi Keberadaan** | Akun yang wajib diisi harus terisi | Total piutang usaha harus diisi |

## Sheet: Notes for Receivables (Piutang Usaha)

**Asersi Nilai (konsistensi Neraca ↔ CALK):**

| # | Asersi |
|---|--------|
| 1 | Piutang usaha pihak berelasi di Laporan Posisi Keuangan = CALK piutang usaha |
| 2 | Piutang usaha pihak ketiga di Laporan Posisi Keuangan = CALK piutang usaha |
| 3 | Total piutang usaha = Piutang berelasi + Piutang pihak ketiga |

**Asersi Keberadaan (wajib diisi):**

| # | Asersi |
|---|--------|
| 1 | Total piutang usaha pihak berelasi berdasarkan mata uang harus diisi |
| 2 | Total piutang usaha pihak ketiga berdasarkan mata uang harus diisi |
| 3 | Total piutang usaha sudah jatuh tempo harus diisi |
| 4 | Total piutang usaha berdasarkan pihak berelasi harus diisi |
| 5 | Total piutang usaha pihak ketiga berdasarkan pihak harus diisi |
| 6 | Total piutang usaha berdasarkan lokal dan internasional harus diisi |

## Sheet: Notes for Payables (Utang Usaha)

**Asersi Nilai:**

| # | Asersi |
|---|--------|
| 1 | Utang usaha pihak berelasi di Neraca = CALK utang usaha |
| 2 | Utang usaha pihak ketiga di Neraca = CALK utang usaha |
| 3 | Total utang usaha = Utang berelasi + Utang pihak ketiga |

**Asersi Keberadaan:**

| # | Asersi |
|---|--------|
| 1 | Total utang usaha berdasarkan mata uang harus diisi |
| 2 | Total utang usaha sudah jatuh tempo harus diisi |
| 3 | Total utang usaha berdasarkan pihak berelasi/ketiga harus diisi |

## Sheet: Notes for Inventory (Persediaan)

**Asersi Nilai:**

| # | Asersi |
|---|--------|
| 1 | Persediaan lancar di Neraca = CALK persediaan lancar |
| 2 | Persediaan tidak lancar di Neraca = CALK persediaan tidak lancar |
| 3 | Aset real estat lancar/tidak lancar di Neraca = CALK |

**Asersi Keberadaan:**

| # | Asersi |
|---|--------|
| 1 | Persediaan kotor harus diisi |
| 2 | Total persediaan harus diisi |
| 3 | Saldo akhir penyisihan penurunan nilai persediaan harus diisi |
| 4 | Aset real estat kotor/total/lancar/tidak lancar harus diisi |
| 5 | Persediaan hewan ternak harus diisi |

## Sheet: Notes for Bonds (Obligasi)

**Asersi Nilai:**

| # | Asersi |
|---|--------|
| 1 | Liabilitas jangka panjang yang jatuh tempo dalam 1 tahun = Bagian jatuh tempo di CALK |
| 2 | Liabilitas jangka panjang atas utang obligasi di Neraca = Total obligasi di CALK |

**Asersi Keberadaan:**

| # | Asersi |
|---|--------|
| 1 | Total Obligasi kotor harus diisi |
| 2 | Total Obligasi bersih harus diisi |
| 3 | Bagian Obligasi yang jatuh tempo < 1 tahun harus diisi |
| 4 | Bagian Obligasi jangka panjang harus diisi |

## Sheet: Notes for Sukuk

Validasi serupa dengan Bonds — memastikan liabilitas sukuk di Neraca konsisten dengan detail di CALK sukuk (jumlah, jatuh tempo, tingkat bagi hasil).

## Sheet: Notes for Long/Short Term Bank Loans

| # | Asersi |
|---|--------|
| 1 | Utang bank jangka panjang/pendek di Neraca = Total di CALK bank loans |
| 2 | Per bank (Bank Artha Graha, Bank Artos, dll.) harus diisi per mata uang |
| 3 | Mata uang: IDR, AUD, CAD, CNY, EUR, HKD, GBP, JPY, SGD, THB, USD |

**18+ bank** ditagihkan dalam CALK — termasuk Bank Artha Graha Internasional, Bank Artos Indonesia, dan bank-bank lainnya.

## Sheet: Notes for Fixed Assets (Aset Tetap)

| # | Asersi Keberadaan |
|---|-------------------|
| 1 | Tanah, Building, Machinery, Heavy Equipment harus diisi |
| 2 | Akumulasi penyusutan harus diisi |
| 3 | Nilai buku neto harus konsisten |

## Sheet: Notes for Revenue & COGS

| # | Asersi |
|---|--------|
| 1 | Pendapatan di Laba Rugi = Detail CALK pendapatan (berdasarkan pihak, tipe, sumber) |
| 2 | COGS di Laba Rugi = Detail CALK HPP |
| 3 | Total harus terisi breakdown-nya |

## Sheet: Sharia-specific (Notes for Sharia Financing, ThirdPartyFund, TemporarySyirkahFund)

| # | Asersi |
|---|--------|
| 1 | Pinjaman/Pembiayaan Syariah = Total di CALK |
| 2 | Giro Wadiah, Tabungan Wadiah, Deposito Wakalah harus ter-breakdown |
| 3 | Dana Syirkah Temporer harus terisi |
| 4 | Pendapatan/Beban Bunga & Syariah harus terpisah |

## Ringkasan Asersi per Sheet

| Sheet (CALK) | Asersi Nilai | Asersi Keberadaan |
|-------------|-------------|-----------------|
| Receivables | 3 | 12 |
| Payables | 5 | 6 |
| Inventory | 4 | 15 |
| Bonds | 2 | 4 |
| Sukuk | 2 | 4 |
| Long Term Bank Loan | 2 | 18+ bank |
| Short Term Bank Loan | 2 | 18+ bank |
| Fixed Assets | — | 3+ |
| Revenue | 1 | 3+ |
| COGS | 1 | 3+ |
| Sharia Financing | 2 | 4+ |
| Third Party Fund | 2 | 4+ |
| Temporary Syirkah Fund | 2 | 2+ |

## Connections
- [[XBRL]] — formula asersi adalah bagian dari XBRL specification
- [[IDX-Taxonomy-2020]] — formula tersimpan dalam `formula_1611000.xsd`
- [[Notasi-Khusus]] — tidak patuh asersi bisa memicu notasi L (belum lapkeu)
