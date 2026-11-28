# Analisis Penjualan & Profit Superstore — Microsoft Excel

Proyek portofolio analisis data di **Microsoft Excel**: memulihkan data transaksi yang rusak akibat perbedaan format regional, menyusun pemeriksaan kualitas data otomatis, lalu membangun dashboard dengan filter dinamis untuk menjawab pertanyaan bisnis tentang penjualan dan profit.

![Dashboard Superstore](images/dashboard_superstore.png)

---

## Pertanyaan bisnis

1. Bagaimana tren penjualan dan profit tahun 2014–2017?
2. Kategori, sub-kategori, dan region mana yang paling menguntungkan atau justru merugi?
3. Bagaimana pengaruh tingkat diskon terhadap profit?

## Data

- **Sumber:** dataset *Sample – Superstore* (data contoh ritel Amerika Serikat yang umum dipakai untuk latihan analisis)
- **Ukuran:** 9.994 baris transaksi, periode 2014–2017
- **Isi:** tanggal order dan pengiriman, pelanggan dan segmen, wilayah, produk dan kategori, serta sales, quantity, discount, dan profit

## Tools

Microsoft Excel: Excel Table, SUMIFS, COUNTIFS, AVERAGEIFS, IF/IFERROR, COUNTBLANK, data validation (dropdown filter), named range, dan grafik.

## Struktur workbook

| Sheet | Isi |
|---|---|
| `raw_data` | Data asli, dibiarkan apa adanya sebagai pembanding |
| `cleaned_data` | Data yang sudah dipulihkan, ditambah kolom bantu (tabel `tblSuperStore`) |
| `cleaning_log` | Daftar 9 masalah data, penyebab, jumlah baris terdampak, dan tindakan |
| `pivot_analysis` | Pemeriksaan kualitas data otomatis dan tabel analisis berbasis rumus SUMIFS/COUNTIFS (bukan PivotTable), mengikuti filter dashboard |
| `dashboard` | 8 grafik dengan filter **Tahun** dan **Region** melalui dropdown |

## Proses: masalah data dan perbaikannya

File CSV (format bulan/hari/tahun, titik sebagai desimal) dibuka dengan pengaturan regional Indonesia, sehingga banyak nilai terbaca salah. Semua baris dipulihkan, tidak ada yang dihapus.

| No | Masalah | Baris terdampak | Tindakan |
|---|---|---|---|
| 1 | Order Date dan Ship Date tercampur: hari-bulan tertukar dan sebagian berupa teks | 9.994 | Dipulihkan; dicek bahwa Ship Date − Order Date selalu 0–7 hari |
| 2 | Sales terbaca sebagai teks, angka 100–10.000× terlalu besar, atau jam | 9.988 | Dipulihkan ke desimal asli |
| 3 | Discount terbaca sebagai jam (0:02, 0:15) | 5.191 | Dipulihkan ke 0%–80% |
| 4 | Profit terbaca 1.000–10.000× terlalu besar, teks, atau jam | 9.988 | Dipulihkan ke desimal asli |
| 5 | 6 baris kosong karena nama produk mengandung titik koma | 6 | Dipulihkan, total baris tetap 9.994 |
| 6 | Spasi non-breaking dan spasi ganda di Product Name | 273 | Dirapikan |
| 7 | Kode pos kehilangan angka 0 di depan | Wilayah New England | Diformat 5 digit |
| 8 | Satu pasang transaksi identik | 2 | Dipertahankan dan ditandai (bisa jadi pembelian ganda yang sah) |
| 9 | Kolom bantu untuk analisis | Semua | Order Year, Order Month, Ship Days, Profit Margin, Discount Band, dan lainnya |

**Pemeriksaan kualitas data otomatis** (sheet `pivot_analysis`): total baris 9.994, serta 0 nilai kosong pada Order ID, Customer ID, Sales, Profit, dan Category, 0 Row ID ganda, 0 Ship Date yang lebih awal dari Order Date, 0 Sales non-angka, dan 0 Discount di luar 0–100%.

## Temuan utama

1. **Penjualan tumbuh ±51% dari 2014 ke 2017** (484 ribu → 733 ribu USD). Profit naik setiap tahun dan mencapai 93 ribu USD pada 2017.
2. **Total 2014–2017:** sales 2,30 juta USD, profit 286 ribu USD, margin 12,5%.
3. **Diskon di atas 20% membuat transaksi merugi.** Margin per kelompok diskon:
   | Diskon | Margin |
   |---|---|
   | 0% | 29,5% |
   | 1–20% | 11,9% |
   | 21–40% | −15,3% |
   | > 40% | −77,4% |
4. **Furniture paling lemah.** Sales-nya setara kategori lain (742 ribu USD), tetapi marginnya hanya ±2,5%. Penyebab utamanya sub-kategori **Tables** (rugi 17,7 ribu USD) dan **Bookcases** (rugi 3,5 ribu USD).
5. **Region Central punya margin terendah (±7,9%)**, dibanding West (±14,9%). Beberapa negara bagian dengan sales besar justru merugi, yaitu Texas, Ohio, Pennsylvania, dan Illinois.
6. **Penjualan cenderung memuncak di akhir tahun**, terutama September, November, dan Desember.

## Rekomendasi

1. **Batasi diskon maksimal 20%**, atau wajibkan persetujuan khusus untuk diskon di atas itu.
2. **Tinjau harga dan diskon untuk Tables dan Bookcases** sebelum menambah volume penjualannya.
3. **Telusuri penyebab rugi di Texas, Ohio, Pennsylvania, dan Illinois.** Mulai dari tingkat diskon di wilayah tersebut.
4. **Siapkan stok dan kampanye untuk puncak penjualan September–Desember.**

## Keterbatasan

- Dataset contoh, bukan data perusahaan nyata.
- Analisis bersifat deskriptif. Hubungan diskon dan profit adalah korelasi, bukan bukti sebab-akibat.

## Cara membuka

Unduh `Analysis_Superstore.xlsx`, buka di Microsoft Excel, lalu pilih Tahun dan Region di sel berwarna kuning pada sheet `dashboard`.
