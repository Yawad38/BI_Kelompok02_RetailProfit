# Data Dictionary — UAS BI Kelompok 02
**Proyek:** Sistem Informasi BI Retail Profit (SumbarMart 360)
**Disusun oleh:** Mhd. Abdi Al Zikra (NIM 2924037)
**Tanggal:** 13 Desember 2026
**Sumber Data:** `01_data_raw/Dataset_Praktikum_BI_Raw.xlsx`
**Model:** `03_pbix/UAS_BI_Kelompok02_Final.pbix`

---

## 1. Dim Branch (Tabel Dimensi)
| Kolom | Tipe Data | Deskripsi | Sumber |
|---|---|---|---|
| Branch_ID | Text | Kode unik cabang (B001–B006) | Raw |
| Branch_Name | Text | Nama lengkap cabang | Raw |
| City | Text | Kota lokasi cabang | Raw |
| Region | Text | Region (Sumatera Barat) | Raw |
| Open_Date | Date | Tanggal cabang dibuka | Raw |
| Floor_Area_m2 | Whole Number | Luas area (m²) | Raw |
| Employee_Count | Whole Number | Jumlah karyawan | Raw |

## 2. Dim Customer (Tabel Dimensi)
| Kolom | Tipe Data | Deskripsi | Sumber |
|---|---|---|---|
| Customer_ID | Text | Kode unik pelanggan | Raw (dedup) |
| City | Text | Kota domisili | Raw |
| Age_Group | Text | Kelompok usia (<20, 20-29, dst.) | Raw |
| Customer_Segment | Text | Segmen (Reguler/Loyal/Premium/Baru) | Raw |
| Gender | Text | Jenis kelamin | Raw |

## 3. Dim Product (Tabel Dimensi)
| Kolom | Tipe Data | Deskripsi | Sumber |
|---|---|---|---|
| Product_ID | Text | Kode unik produk (P001–P060) | Raw (dedup) |
| Product_Name | Text | Nama produk | Raw |
| Category | Text | Kategori mentah | Raw |
| Subcategory | Text | Subkategori (typo "Rignan"→"Ringan" diperbaiki) | Raw |
| Supplier_Type | Text | Jenis pemasok ("UMKM lokal"→"UMKM Lokal") | Raw |
| Unit_Cost | Decimal | Harga modal per unit | Raw |
| List_Price | Decimal | Harga jual per unit | Raw |
| Category_Final | Text | Kategori hasil normalisasi (Text.Proper + Trim) | **Computed** |

## 4. Fact Sales (Tabel Fakta — Granularitas: 1 baris = 1 transaksi)
| Kolom | Tipe Data | Deskripsi | Sumber |
|---|---|---|---|
| Transaction_ID | Text | ID transaksi unik (dedup) | Raw |
| Transaction_Date | Date | Tanggal transaksi | Raw |
| Date_Key | Whole Number | Kunci tanggal (YYYYMMDD) | Raw |
| Branch_ID | Text | FK → Dim Branch | Raw |
| Product_ID | Text | FK → Dim Product | Raw |
| Customer_ID | Text | FK → Dim Customer | Raw |
| Channel | Text | Saluran (Toko/Online/WhatsApp, ternormalisasi) | **Computed** |
| Payment_Method | Text | Metode bayar (QRIS/Tunai/Debit/Transfer) | Raw |
| Quantity | Whole Number | Jumlah unit | Raw |
| Unit_Price | Decimal | Harga satuan (dibersihkan dari "Rp") | **Computed** |
| Discount_Pct | Decimal | Diskon desimal (dibersihkan dari "%") | **Computed** |
| Revenue | Decimal | Pendapatan | Raw |
| Cost | Decimal | Biaya (tipe diperbaiki Int64→Decimal) | Raw |
| Profit | Decimal | Laba | Raw |
| Return_Flag | Text | Pengembalian (Ya/Tidak, null→"Tidak") | **Computed** |
| Satisfaction_Score | Whole Number | Skor 1–5 (null→3) | **Computed** |
| Campaign | Text | Nama kampanye | Raw |
| Discount Band | Text | Pengelompokan diskon (0-5%/5-10%/>10%) | **Computed** |

## 5. Fact Operation (Tabel Fakta — Granularitas: 1 baris = 1 bulan × cabang)
| Kolom | Tipe Data | Deskripsi |
|---|---|---|
| Month_Start | Date | Awal bulan |
| Month_Key | Whole Number | Kunci bulan (YYYYMM) |
| Branch_ID | Text | FK → Dim Branch |
| Avg_Fulfillment_Hours | Decimal | Rata-rata jam pemenuhan |
| Complaint_Count | Whole Number | Jumlah komplain |
| Training_Hours | Decimal | Jam pelatihan |
| Employee_Engagement_Score | Decimal | Skor keterlibatan |
| Marketing_Spend | Decimal | Belanja pemasaran |

## 6. Fact Target (Tabel Fakta — Granularitas: 1 baris = 1 bulan × cabang)
| Kolom | Tipe Data | Deskripsi |
|---|---|---|
| Month_Start | Date | Awal bulan |
| Month_Key | Whole Number | Kunci bulan |
| Branch_ID | Text | FK → Dim Branch |
| Sales_Target | Decimal | Target penjualan |
| Profit_Target | Decimal | Target laba |
| Satisfaction_Target | Decimal | Target kepuasan |

## 7. Dim Date (Tabel Kalender — Dibuat via DAX)
| Kolom | Tipe Data | Deskripsi |
|---|---|---|
| Date | Date | Tanggal harian (2024-01-01 s/d 2026-08-31) |
| Date_Key | Whole Number | Kunci YYYYMMDD |
| Year | Whole Number | Tahun |
| Quarter | Text | Kuartal (Q1–Q4) |
| Month_Number | Whole Number | Bulan 1–12 |
| Month_Name | Text | Nama bulan (id-ID) |
| Month_Year | Text | Format yyyy-MM |
| Month_Index | Whole Number | Urutan bulan absolut |
| Week_Number | Whole Number | Nomor minggu |
| Day_Name | Text | Nama hari (id-ID) |
| Is_Weekend | Boolean | Akhir pekan? |

> ⚙️ **Catatan:** `Dim Date` telah di-**Mark as date table** agar time intelligence (YTD, PY, YoY) berfungsi.

## 8. Relasi (Star Schema)
- `Dim Date[Date]` → `Fact Sales[Transaction_Date]` (1:*)
- `Dim Branch[Branch_ID]` → `Fact Sales[Branch_ID]` (1:*)
- `Dim Product[Product_ID]` → `Fact Sales[Product_ID]` (1:*)
- `Dim Customer[Customer_ID]` → `Fact Sales[Customer_ID]` (1:*)