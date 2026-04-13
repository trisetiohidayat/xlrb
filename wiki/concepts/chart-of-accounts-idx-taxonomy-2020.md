---
title: Chart of Accounts — IDX Taxonomy 2020 (Daftar Akun)
date: 2026-04-12
tags: [xbrl, chart-of-accounts, coa, id-x, taxonomy, laporan-keuangan, calk]
sources: [idx-xbrl-2020-files]
links: [[IDX-Taxonomy-2020], [XBRL]]
---

# Chart of Accounts — IDX Taxonomy 2020

**Summary:** Chart of Accounts (COA) adalah daftar lengkap semua akun/tag XBRL dalam IDX Taxonomy 2020 — tersusun per entry point dan per sheet laporan. Setiap akun memiliki label English, label Bahasa Indonesia, dan balance type (debit/credit). File COA tersimpan di `raw/assets/05_chart-of-accounts.zip` (3.4 MB, 8 Excel) dan `raw/assets/coa_general_full.txt` (670 KB, General EP).

> **Source:** `raw/assets/05_chart-of-accounts.zip` — 8 Excel file × 1 per entry point
> **File asli:** `1–8. Accounts in * Entry Point.xlsx` (22 Okt 2020)

## Struktur COA per Entry Point

| File Excel | Entry Point | Sheets | Sheet Kunci |
|-----------|-------------|--------|-------------|
| `1. Accounts in General Entry Point.xlsx` | General Industry | 26 | BS, PL, CF, AccountingPolicy, Notes-* |
| `2. Accounts in Property Entry Point.xlsx` | Property Industry | 26 | sama + Notes-Fixed Asset, Notes-Inventory |
| `3. Accounts in Infrastructure Entry Point.xlsx` | Infrastructure Industry | 26 | sama + Notes-Aset Tetap |
| `4. Accounts in Financial and Sharia Entry Point.xlsx` | Finance & Sharia | 20 | BS Liquidity, Notes-Loans, Notes-ShariaFinancing, Notes-ThirdPartyFund |
| `5. Accounts in Securities Entry Point.xlsx` | Securities Industry | 18 | BS Liquidity, Notes-Note Payables |
| `6. Accounts in Insurance Entry Point.xlsx` | Insurance Industry | 21 | Notes PL Tabarru's Funds, Notes Zakat Fund, Notes Benevolent Fund |
| `7. Accounts in Collective Entry Point.xls` | Collective IC | — | *(format lama, belum bisa dibaca)* |
| `8. Accounts in Financing Entry Point.xlsx` | Financing Industry | 16 | BS Liquidity, Notes-Borrowings |

## Sheet per Entry Point — General Industry (26 Sheets)

| # | Sheet | Akun Bertagged | Fungsi |
|---|-------|----------------|--------|
| 1 | `DEI` | 0 | Document Entity Information — 38 baris |
| 2 | `DEI-opsi` | 0 | DEI alternatif — 137 baris |
| 3 | `BSLancar\|TidakLancar` | 218 | Neraca (lancar/tidak lancar breakdown) |
| 4 | `BSLikuiditas` | 155 | Neraca liquidity-based breakdown |
| 5 | `PL-Function-AfterTax` | 42 | Laba Rugi by Function (after tax) |
| 6 | `PL-Nature-AfterTax` | 56 | Laba Rugi by Nature (after tax) |
| 7 | `PL-Function-BeforeTax` | 44 | Laba Rugi by Function (before tax) |
| 8 | `PL-Nature-BeforeTax` | 58 | Laba Rugi by Nature (before tax) |
| 9 | `CF-Direct` | 142 | Arus Kas metode langsung |
| 10 | `CF-Indirect` | 220 | Arus Kas metode tidak langsung |
| 11 | `ChangesOfEquity` | 0 | Laporan Perubahan Ekuitas |
| 12 | `AccountingPolicy` | 0 | Kebijakan Akuntansi |
| 13 | `Notes-Trade Receivables` | 0 | CALK Piutang Usaha |
| 14 | `Notes-Inventory` | 48 | CALK Persediaan |
| 15 | `Notes-PPE` | 0 | CALK Aset Tetap |
| 16 | `Notes - Rights of Used assets` | 0 | CALK Aset Hak Guna |
| 17 | `Notes-Trade Payables` | 0 | CALK Utang Usaha |
| 18 | `Notes-Notes Payables` | 0 | CALK Wesel Bayar |
| 19 | `Notes-Short-term Bank Loans` | 0 | CALK Utang Bank JP |
| 20 | `Notes-Long-term Bank Loans` | 0 | CALK Utang Bank Jangka Panjang |
| 21 | `Notes-Bank Loans` | 0 | CALK Utang Bank (konsolidasi) |
| 22 | `Notes-Sukuk` | 0 | CALK Sukuk |
| 23 | `Notes-Bonds` | 0 | CALK Obligasi |
| 24 | `Notes-Revenue` | 0 | CALK Pendapatan |
| 25 | `Notes-COGS` | 27 | CALK Harga Pokok Penjualan |
| 26 | *(Index)* | — | Navigasi sheet |

## Akun Kunci — DEI (Document Entity Information)

Setiap entry point memiliki 38 field DEI wajib:

```
Entity name                             | Nama entitas
Entity code                             | Kode entitas
Entity identification number            | Nomor identifikasi entitas
Entity main industry                    | Industri utama entitas
Selected accounting standards           | Standar Akuntansi yang digunakan
Sector                                  | Sektor
Subsector                               | Subsektor
Controlling shareholder information      | Pengendalian informasi pemegang saham
Type of entity                          | Jenis entitas
Type of listed securities               | Jenis efek yang dicatatkan
Type of board on which entity is listed  | Jenis papan perdagangan
Whether individual or consolidated FS  | Laporan keuangan individu/konsolidasi
```

## Akun Kunci — Laporan Posisi Keuangan (Balance Sheet)

**Aset Lancar (Current Assets):**
```
Kas dan setara kas                 | Kas dan setara kas                 | debit  | CashAndCashEquivalents
Investasi jangka pendek           | Investasi jangka pendek            | debit  | ShortTermInvestments
Notes receivable                 | Wesel tagih                       | debit  | NotesReceivable
Trade receivables                | Piutang usaha                    | debit  | TradeReceivables
Other current assets             | Aset lancar lainnya              | debit  | OtherCurrentAssets
Inventories                      | Persediaan                       | debit  | Inventories
Prepaid expenses                 | Beban dibayar dimuka             | debit  | PrepaidExpenses
```

**Aset Tidak Lancar (Non-Current Assets):**
```
Property, plant and equipment    | Aset tetap                      | debit  | PropertyPlantAndEquipment
Right of use assets             | Aset hak guna                   | debit  | RightOfUseAssets
Investment property             | Properti investasi             | debit  | InvestmentProperty
Intangible assets               | Aset tak berwujud              | debit  | IntangibleAssets
Long-term receivables           | Piutang jangka panjang         | debit  | LongTermReceivables
```

## Akun Kunci — Laporan Laba Rugi (Function After Tax)

```
Sales and revenue               | Penjualan dan pendapatan usaha    | credit | SalesAndRevenue
Cost of sales and revenue       | Beban pokok penjualan             | debit  | CostOfSalesAndRevenue
Gross profit                    | Laba bruto                       | credit | GrossProfit
Selling expenses               | Beban penjualan                  | debit  | SellingExpenses
Administrative expenses        | Beban umum dan administrasi       | debit  | AdministrativeExpenses
Operating profit               | Laba operasi                     | credit | OperatingProfit
Finance costs                  | Beban keuangan                   | debit  | FinanceCosts
Profit before tax             | Laba sebelum pajak              | credit | ProfitBeforeTax
Income tax expense             | Beban pajak penghasilan         | debit  | IncomeTaxExpense
Profit for the period         | Laba periode berjalan            | credit | ProfitForThePeriod
```

## Akun Kunci — Arus Kas (Direct Method)

```
Cash flows from operating activities [abstract]
  Receipts from customers            | Penerimaan dari pelanggan              | debit
  Receipts of subsidy                | Penerimaan subsidi                     | debit
  Payments to suppliers             | Pembayaran kepada pemasok             | credit
  Payments of employee costs         | Pembayaran beban karyawan              | credit
  Payments of income taxes          | Pembayaran pajak penghasilan           | credit
Cash flows from investing activities [abstract]
  Payments for property, plant and equipment | Pembelian aset tetap | credit
  Proceeds from disposal of PPE      | Hasil penjualan aset tetap             | debit
Cash flows from financing activities [abstract]
  Proceeds from borrowings          | Penerimaan dari pinjaman              | debit
  Payments of borrowings             | Pembayaran pinjaman                   | credit
  Payments of lease liabilities      | Pembayaran liabilitas sewa           | credit
```

## Akun Kunci — Entry Point Keuangan & Syariah

Berbeda dengan General EP, entry point ini punya sheet khusus:

| Sheet | Deskripsi |
|-------|-----------|
| `Notes-Loans` | Pinjaman dan piutang |
| `Notes-ShariaFinancing` | Pembiayaan Syariah |
| `Notes-ThirdPartyFund` | Dana pihak ketiga (Giro, Tabungan, Deposito) |
| `Notes-NonBankLoan` | Pinjaman non-bank |
| `Notes-TemporarySyirkahFund` | Dana Syirkah Temporer |
| `Notes-InterestRevenue` | Pendapatan bunga |
| `Notes-InterestExpense` | Beban bunga |

## Akun Kunci — Entry Point Asuransi

Entry point ini punya akun unik asuransi & الإسلامي (sharia):

| Akun | Inggris | Indonesia |
|------|---------|-----------|
| Dana Tabarru' | Tabarru's Funds Underwriting Profit (Loss) | Laba Rugi Underwriting Dana Tabarru' |
| Zakat | Source of Zakat Fund | Sumber Dana Zakat |
| Dana Kebajikan | Benevolent Funds | Dana Kebajikan |
| Tabungan Peserta | Receipt of Fund / Withdrawing of Fund | Penerimaan/Penarikan Dana Tabungan |

## Contoh: CALK Utang Bank (Insurance EP) — 1.672 Baris

Sheet `Notes-LT-Bank-Loan` dan `Notes-ST-Bank-Loan` masing-masing ~1.672 baris dengan breakdown per:
- **Kreditur** — setiap bank yang memberi pinjaman (Bank Artha Graha Internasional, Bank Artos, dll.)
- **Mata uang** — IDR, AUD, CAD, CNY, EUR, HKD, GBP, JPY, SGD, THB, USD, Others

Contoh struktur (per bank):
```
Creditor: Bank Artha Graha Internasional [member]
  Currency: IDR [member]       → Total (IDR)
  Currency: USD [member]       → Total (USD)
  Total Bank Artha Graha        → Total semua mata uang
Creditor: Bank Artos Indonesia [member]
  Currency: IDR [member]       → Total (IDR)
  Total Bank Artos              → Total
```

## Akun Kunci — Entry Point Sekuritas

Berbeda dengan General EP — menambahkan akun broker:

```
Receipts from brokerage commissions      | Penerimaan komisi perantara pedagang efek
Receipts from investment management fees   | Penerimaan jasa manajer investasi
Receipts from financial advisory fees      | Penerimaan jasa penasehat keuangan
Receipts from custodian fees               | Penerimaan jasa kustodian
Payments of brokerage commissions         | Pembayaran komisi perantara pedagang efek
```

## Balance Type Convention

| Balance Type | Arti | Contoh |
|-------------|------|--------|
| `debit` | Akun assets/expense — saldo normal di debit | Kas, Persediaan, Beban |
| `credit` | Akun liabilities/equity/revenue — saldo normal di kredit | Utang, Modal, Pendapatan |

## Connections
- [[IDX-Taxonomy-2020]] — COA adalah bagian dari taxonomy package
- [[XBRL]] — setiap akun COA = tag XBRL di instance document
- [[Formula-Asersi-XBRL]] — asersi validasi memastikan akun di-isi dan konsisten
