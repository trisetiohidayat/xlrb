---
title: IDXnet — Sistem Pelaporan Elektronik Emiten BEI
date: 2026-04-12
tags: [indonesia, idxnet, laporan-keuangan, emiten, bursa-efek, sistem-informasi]
sources: [idx-xbrl-perusahaan-tercatat]
links: [[Indonesia-Stock-Exchange-IDX], [XBRL]]
---

# IDXnet — Sistem Pelaporan Elektronik Emiten BEI

**Summary:** IDXnet adalah sistem portal pelaporan elektronik yang digunakan Emiten untuk menyampaikan keterbukaan informasi kepada BEI, menjadi platform utama sebelum integrasi XBRL dan tetap beroperasi sebagai lapisan distribusi setelah XBRL diterapkan.

## Apa Itu IDXnet

**IDXnet** adalah sistem/infrastruktur portal pelaporan milik Bursa Efek Indonesia yang digunakan oleh Emiten untuk:
- Menyampaikan informasi dan keterbukaan informasi kepada BEI
- Upload dokumen pelaporan (laporan keuangan, annual report, keterbukaan informasi material)
- Beroperasi sebagai infrastruktur dasar sebelum dan sesudah implementasi XBRL

## Peran dalam Ekosistem BEI

```
┌─────────────────────┐
│   EMITEN / PERUSAHAAN TERCATAT
│   (958 perusahaan)            │
└──────────┬──────────┘
           │
    ┌──────▼──────────┐
    │    IDXnet        │  ← Sistem portal pelaporan
    │  (portalsistem)  │    untuk upload dokumen
    └──────┬──────────┘
           │
    ┌──────▼──────────┐
    │       BEI       │
    │  (validasi &    │
    │   distribusi)   │
    └──────┬──────────┘
           │
    ┌──────▼──────────┐
    │  INVESTOR &    │
    │  PUBLIK        │
    └─────────────────┘
```

## IDXnet vs XBRL: Perbedaan & Hubungan

| Aspek | IDXnet | XBRL |
|-------|--------|------|
| **Format** | PDF, lampiran dokumen | Instance document XML terstruktur |
| **Validasi** | Manual | Otomatis (formula asersi) |
| **Struktur data** | Tidak terstruktur | Terstruktur dengan tag per akun |
| **Standarisasi** | Berbeda antar emiten | Seragam (taksonomi IDX) |
| **Analisis komputer** | Sulit (butuh OCR/text extraction) | Mudah (data sudah tagged) |
| **Bahasa** | Bahasa lokal | Netral multibahasa |
| **Timeline** | Sejak awal BEI digital | Sejak 2015 (wajib) |

## Hubungan Operasional

IDXnet dan XBRL **bukan competing systems** — keduanya beroperasi bersama:

1. **Sebelum XBRL (sebelum 2015):** IDXnet menjadi satu-satunya channel penyampaian informasi emiten, menghasilkan keterbatasan: informasi dalam PDF + lampiran, struktur berbeda antar emiten, validasi manual.

2. **Setelah XBRL (2015–sekarang):** IDXnet tetap berfungsi sebagai portal upload fisik dokumen, tetapi BEI mewajibkan XBRL instance document untuk laporan keuangan. IDXnet menerima upload XBRL, lalu BEI memvalidasi dan mendistribusikan.

3. **Roadmap ke depan:** Pengembangan area _disclosure_ pada taksonomi XBRL akan memperluas cakupan XBRL dari laporan keuangan ke seluruh keterbukaan informasi yang saat ini disampaikan via IDXnet.

## Data yang Disampaikan via IDXnet

Emiten menyampaikan via IDXnet:
- Laporan keuangan berkala (triwulanan, tahunan)
- Laporan tahunan (annual report)
- Keterbukaan informasi material (aksi korporasi, perubahan manajemen, dll.)
- Laporan bulanan registrasi pemegang efek (PTPS)
- Dokumen prospektus (saat IPO)
-XBRL instance document (laporan keuangan format terstruktur)

## Keterbatasan IDXnet (Alasan XBRL Dikembangkan)

Dari perspektif pengguna data, IDXnet memiliki keterbatasan:
1. **Informasi detail hanya dalam PDF** — investor harus download lampiran satu per satu
2. **Struktur berbeda antar emiten** — perbandingan antar perusahaan sulit dilakukan
3. **Validasi manual** — BEI harus memeriksa setiap laporan secara manual

## Connections
- [[Indonesia-Stock-Exchange-IDX]] — pemilik dan operator
- [[XBRL]] — standar pelaporan yang melengkapi/menggantikan IDXnet untuk laporan keuangan
- [[IDXnet vs XBRL]] — perbandingan teknis
