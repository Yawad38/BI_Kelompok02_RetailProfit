# Cleaning Log — UAS BI Kelompok 02
**Disusun oleh:** Mhd. Abdi Al Zikra (NIM 2924037)
**Tanggal:** 13 Desember 2026
**Tools:** Power Query (M) + DAX + DAX Studio

---

## Ringkasan Volume
| Tabel | Baris Raw | Baris Clean | Perubahan |
|---|---|---|---|
| Fact Sales | 15.734 | 15.713 | −21 (duplikat Transaction_ID) |
| Dim Product | 65 | 60 | −5 (duplikat Product_ID) |
| Dim Customer | 1.010 | 1.000 | −10 (duplikat Customer_ID) |
| Dim Branch | 6 | 6 | 0 |
| Dim Date | — | 974 | Dibuat (DAX CALENDAR) |

---

## Log Cleaning per Tabel

### Fact Sales
1. **Promote Headers** — baris 1 jadi header.
2. **Set Tipe Data** — `Cost` & `Revenue` & `Profit` → Decimal Number (perbaikan dari `Int64.Type` yang memotong desimal).
3. **Hapus Duplikat** — `Table.Distinct` pada `Transaction_ID` → hilangkan 21 transaksi ganda.
4. **Hapus Kolom Sampah** — `Column21`, `Column22` (kolom kosong artefak Excel).
5. **Normalisasi Channel** — `Text.Lower + Trim + Clean`, mapping: toko→Toko, online→Online, whatsapp→WhatsApp.
6. **Bersihkan Unit_Price** — hapus "Rp" & spasi, konversi format ribuan → Decimal Number.
7. **Bersihkan Discount_Pct** — hapus "%", ganti koma→titik, bagi 100 → Decimal.
8. **Imputasi Null** — `Satisfaction_Score` null→3 (median); `Return_Flag` null→"Tidak".
9. **Buat Discount Band** — kategorisasi 0-5% / 5-10% / >10%.

### Dim Product
1. **Promote Headers** + set tipe (Unit_Cost, List_Price → Decimal).
2. **Hapus Duplikat** `Product_ID` (−5).
3. **Capitalization** — `Text.Proper` pada `Category`.
4. **Buat Category_Final** — `Text.Trim(Text.Proper([Category]))`.
5. **Fix Typo** — "Makanan Rignan"→"Makanan Ringan"; "UMKM lokal"→"UMKM Lokal".

### Dim Customer
1. **Hapus Duplikat** `Customer_ID` (−10) via `Table.Distinct`.
2. **Promote Headers** + set tipe.

### Dim Date (Pembuatan Baru)
1. Dibuat via DAX `CALENDAR(DATE(2024,1,1), DATE(2026,8,31))`.
2. Ditambah kolom turunan (Year, Quarter, Month, Day, Is_Weekend) via `ADDCOLUMNS`.
3. Di-**Mark as date table**.

---

## 🔎 Temuan Kualitas Data (Data Quality Findings)

### T1. Orphan Key (Kunci Yatim)
Beberapa baris `Fact Sales` memiliki `Branch_ID` / `Date_Key` yang **tidak ada padanannya** di tabel dimensi → tampil sebagai **"(Blank)"** pada visual.
- **Tindakan:** Dibiarkan sebagai baris tak-terfilter (tidak memengaruhi agregasi cabang valid), **didokumentasikan** sebagai catatan kualitas data.
- **Rekomendasi:** Pada iterasi berikutnya, tambahkan langkah `LEFT OUTER JOIN` ke Dim Branch untuk menandai orphan secara eksplisit.

### T2. Anomali Nilai Ekstrem pada Discount_Pct
Terdeteksi nilai `Discount_Pct` tidak wajar (mis. `827000000000000.0`, `1002.00%`) yang lolos dari cleaning karena berasal dari input rusak di sumber.
- **Tindakan:** Cleaning saat ini menangani format ("%"/koma) tetapi **tidak melakukan clipping** nilai ekstrem.
- **Rekomendasi:** Tambahkan guard `if [Discount_Pct] > 1 then null else [Discount_Pct]` untuk membatasi diskon pada rentang logis 0–100%.

### T3. Konsistensi Angka
Total Sales all-time = **Rp1,44 M**; tahun 2024 = **Rp508,62 M** (cocok dengan halaman P12). Margin konsisten ±31,8–31,9% di semua granularitas → **validasi silang lolos**.

---

## 🛠️ Tools & Metode
- **Power Query (M):** cleaning struktural (dedup, tipe, normalisasi, imputasi).
- **DAX:** pembuatan Dim Date + measure.
- **DAX Studio:** ekspor tabel bersih ke `02_data_clean/` (4 file CSV).