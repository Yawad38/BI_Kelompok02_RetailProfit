# Measure Catalog — UAS BI Kelompok 02
**Disusun oleh:** Mhd. Abdi Al Zikra (NIM 2924037)
**Tanggal:** 13 Desember 2026
**Home Table:** `_measure` / `_MeasureAudit` / `Fact Sales`

---

## A. Measure Inti (Digunakan di Dashboard)
| Measure | Deskripsi | Rumus DAX | Format |
|---|---|---|---|
| Total Sales | Total pendapatan | `SUM('Fact Sales'[Revenue])` | Currency Rp |
| Gross Profit | Total laba kotor | `SUM('Fact Sales'[Profit])` | Currency Rp |
| Profit Margin % | Persentase margin | `DIVIDE([Gross Profit],[Total Sales])` | Percentage 2 |
| Jumlah Transaksi | Jumlah transaksi unik | `COUNTROWS('Fact Sales')` | Whole Number |
| Jumlah Pelanggan | Pelanggan unik | `DISTINCTCOUNT('Fact Sales'[Customer_ID])` | Whole Number |
| Average Satisfaction | Rata-rata kepuasan | `AVERAGE('Fact Sales'[Satisfaction_Score])` | Decimal 2 |
| Return Rate | Persentase retur | `DIVIDE(COUNTROWS(FILTER('Fact Sales','Fact Sales'[Return_Flag]="Ya")), [Jumlah Transaksi])` | Percentage 2 |
| Sales Target | Total target | `SUM('Fact Target'[Sales_Target])` | Currency Rp |
| Target Achievement% | Pencapaian target | `DIVIDE([Total Sales],[Sales Target])` | Percentage 2 |
| Sales YTD | Pendapatan tahun berjalan | Time intelligence (Dim Date) | Currency Rp |
| Sales YoY% | Pertumbuhan tahunan | Time intelligence | Percentage 2 |

## B. Measure UAS (Ditambahkan Orang 1 — Prefix `UAS_`)
| Measure | Deskripsi | Rumus DAX | Format |
|---|---|---|---|
| UAS Avg Basket Value | Rata-rata nilai 1 transaksi (KPI Eksekutif) | `DIVIDE([Total Sales],[Jumlah Transaksi],0)` | Currency Rp |
| UAS Revenue per Customer | Rata-rata revenue per pelanggan | `DIVIDE([Total Sales],[Jumlah Pelanggan],0)` | Currency Rp |
| UAS Discount Impact % | Dampak diskon terhadap revenue | `DIVIDE(SUMX('Fact Sales','Fact Sales'[Revenue]*'Fact Sales'[Discount_Pct]),[Total Sales],0)` | Percentage 2 |
| UAS Branch Rank | Ranking cabang (untuk Drillthrough) | `RANKX(ALL('Dim Branch'[Branch_Name]),[Total Sales],,DESC)` | Whole Number |
| UAS Product Rank | Ranking produk (untuk Drillthrough) | `RANKX(ALL('Dim Product'[Product_Name]),[Total Sales],,DESC)` | Whole Number |
| UAS Target Gap | Selisih realisasi vs target | `[Total Sales]-[Sales Target]` | Currency Rp |
| Jumlah Produk | Jumlah produk unik | `DISTINCTCOUNT('Dim Product'[Product_ID])` | Whole Number |

---

## C. Angka Kunci Final (Untuk Artikel Orang 2)
| Metrik | Nilai (All-Time 2024–2026) | Nilai (2024) |
|---|---|---|
| Total Revenue | Rp1,44 M | Rp508,62 M |
| Gross Profit | Rp457,64 M | Rp162,67 M |
| Profit Margin | 31,88% | 31,81% |
| Total Transaksi | 15.713 | 5.540 |
| Total Pelanggan | 1.001 | 998 |
| Avg Satisfaction | 4,26 | 4,26 |
| Kategori Terlaris | Makanan (26,14%) | — |
| Cabang Terbaik | Khatib Sulaiman | — |
| Target Achievement | 13,06% (semua Below) | — |

> ⚠️ **PENTING:** Bedakan angka **All-Time (Rp1,44 M)** vs **per-tahun (Rp508,62 M untuk 2024)**. Gunakan label periode saat menulis artikel agar tidak tertukar.