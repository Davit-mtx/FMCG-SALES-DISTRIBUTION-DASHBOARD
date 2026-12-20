# FMCG Sales & Distribution Dashboard

Dashboard Excel untuk memantau penjualan, stok, distribusi, dan promosi produk FMCG periode Januari 2022 - Desember 2024, dengan pemeriksaan kualitas data di Python.

![Dashboard FMCG Sales & Distribution](FMCG_Sales_Dashboard.png)

## Pertanyaan analisis

- Bagaimana tren penjualan bulanan, dan kategori mana yang paling banyak terjual?
- Seberapa besar selisih unit terjual antara transaksi promosi dan non-promosi?
- Apakah ada perbedaan penjualan dan lama pengiriman antar channel dan wilayah?
- Bagaimana stok tersedia dibandingkan unit terjual per kategori?

## Temuan utama

| Temuan | Hasil |
|---|---|
| Total unit terjual | 3.799.824 |
| Total unit terkirim | 34.209.150 |
| Rata-rata lama pengiriman | 3,005 hari |
| SKU yang tercatat | 30 SKU di 5 kategori |
| Kategori terbesar | Yogurt: 1.566.582 unit (41,2%) |
| Kategori terkecil | Juice: 124.349 unit (3,3%) |
| Kontribusi promosi | 25,5% unit dari 14,9% baris transaksi |
| Rata-rata unit per baris | 34,06 (promosi) vs 17,44 (non-promosi) |
| Puncak penjualan bulanan | Juli 2023: 170.658 unit |
| Unit terjual per tahun | 604.945 (2022), 1.605.008 (2023), 1.589.871 (2024; -0,9%) |

Beberapa temuan perlu dibaca dengan hati-hati:

- **Jumlah SKU berubah.** SKU yang tercatat naik dari 2 (Januari 2022) menjadi 30 (sejak Mei 2023). Kenaikan penjualan 2022 ke 2023 mengikuti penambahan SKU, bukan bukti pertumbuhan permintaan. Keunggulan Yogurt juga sebagian berasal dari jumlah SKU-nya (11 SKU, dibanding 1 SKU pada Juice).
- **Promosi bersifat deskriptif.** Data tidak menjelaskan bagaimana transaksi promosi dipilih, sehingga selisih unit terjual tidak dapat disimpulkan sebagai dampak promosi.
- **Channel, wilayah, dan lama pengiriman nyaris seragam.** Unit terjual antar channel dan antar wilayah berselisih kurang dari 1%; lama pengiriman antar wilayah 3,001-3,010 hari.

## Data

Data berasal dari Kaggle. Setiap baris mewakili satu kombinasi tanggal, SKU, channel, dan wilayah.

| Kolom | Keterangan |
|---|---|
| `date` | Tanggal transaksi |
| `sku` | Kode SKU |
| `brand` | Merek |
| `segment` | Segmen produk |
| `category` | Kategori (Juice, Milk, ReadyMeal, SnackBar, Yogurt) |
| `channel` | Saluran penjualan (Retail, Discount, E-commerce) |
| `region` | Wilayah (PL-Central, PL-North, PL-South) |
| `pack_type` | Jenis kemasan (Single, Multipack, Carton) |
| `price_unit` | Harga per unit |
| `promotion_flag` | Promosi (1 = ya, 0 = tidak) |
| `delivery_days` | Lama pengiriman (hari) |
| `stock_available` | Stok tersedia |
| `delivered_qty` | Jumlah unit terkirim |
| `units_sold` | Jumlah unit terjual (target analisis) |

## Tahapan

1. **Data understanding (Python):** data berisi 190.757 baris dan 14 kolom, periode 21 Januari 2022 - 31 Desember 2024, tanpa nilai kosong.
2. **Pemeriksaan kualitas (Python):** tidak ada baris duplikat. Ada 3 baris dengan nilai negatif pada `stock_available`, `delivered_qty`, dan `units_sold`. Baris ini dipertahankan karena dampaknya kecil (total `units_sold` negatif: -36 dari sekitar 3,8 juta unit).
3. **Persiapan data (Excel):** data diubah menjadi tabel `FMCG_dataset` dengan kolom bantu `Day` (`DAY`) dan label promosi (`IF`). Profil data dibuat di sheet *Unique Value* (`UNIQUE`, `COUNTIF`) dan *Data Overview* (`COUNTBLANK`, `COUNT`, `MIN`, `MAX`).
4. **Analisis (Excel):** pivot table dengan Data Model dan perhitungan KPI (`GETPIVOTDATA`) di sheet *Pivot Analyst*.
5. **Visualisasi:** dashboard di sheet *Dashboard* yang dikendalikan slicer.

## Isi dashboard

- KPI: total unit terjual (3.799.824), rata-rata lama pengiriman (3,005 hari), total unit terkirim (34.209.150), dan SKU aktif (30).
- Filter: slicer Day, Month, Year, dan category.
- Visual: tren penjualan bulanan, dampak promosi (porsi unit), performa per produk, stok vs penjualan, promosi vs non-promosi, penjualan per wilayah dan channel, stok per kategori, dan lama pengiriman per wilayah.

## Struktur folder

```
Data/                       data mentah (CSV)
FMCG_2022_2024.xlsx         workbook Excel: data, pivot table, dashboard
FMCG_Processing.ipynb       pemeriksaan data (Python)
FMCG_Sales_Dashboard.png    screenshot dashboard
```

## Cara menjalankan

```bash
pip install pandas numpy jupyter
```

1. Buka `FMCG_Processing.ipynb` dari folder utama repo, lalu jalankan semua sel. Data dibaca dari `Data/FMCG_2022_2024.csv`.
2. Buka `FMCG_2022_2024.xlsx` dengan Microsoft 365 atau Excel 2021 ke atas (workbook memakai fungsi `UNIQUE`). Dashboard ada di sheet *Dashboard*.

## Keterbatasan

- Pola data sangat seragam (misalnya rata-rata stok 157,6-158,0 unit di semua kategori), sehingga data kemungkinan sintetis dan temuan tidak mewakili bisnis nyata.
- Satuan harga dan arti `delivered_qty` terhadap `units_sold` tidak dijelaskan di sumber data (unit terjual hanya 11,1% dari unit terkirim), sehingga rasio keduanya tidak ditafsirkan.
- Perbandingan promosi dan non-promosi tidak membuktikan hubungan sebab-akibat.
- Jumlah SKU yang berubah membuat tren bulanan dan perbandingan antar kategori tidak dapat dibaca sebagai performa murni.

## Tools

Excel (Pivot Table, Slicer, Data Model, `UNIQUE`, `COUNTIF`, `COUNTBLANK`, `GETPIVOTDATA`) dan Python (pandas, NumPy).
