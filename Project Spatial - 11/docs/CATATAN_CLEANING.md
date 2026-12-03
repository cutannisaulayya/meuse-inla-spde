# Catatan Cleaning dan Provenance

## Sumber
- Dataset `meuse` (155 titik sampel) dan `meuse.grid` (3.103 sel prediksi) dari paket R `sp`.
- URL: https://rspatial.github.io/sp/ ; survei Rikken dan Van Rijn (1993).
- Versi paket `sp` dan tanggal akses dicatat otomatis oleh skrip di `data/raw/sumber_data.csv`.
- Lisensi paket: GPL (>= 2). Data publik, tidak ada pembatasan lisensi.

## Unit dan koordinat
- Unit observasi: titik sampel tanah lapisan atas (komposit area sekitar 15 m x 15 m).
- Sistem koordinat: RD New (EPSG:28992), satuan meter.

## Audit data (dijalankan skrip, bagian 2.1)
- Nilai hilang: tidak ada pada variabel yang dipakai (x, y, zinc, dist, dist.m). NA hanya pada `om` (2 titik) dan `landuse` (1 titik), yang tidak dipakai.
- Koordinat ganda: 0.
- Validasi: zinc > 0 dan dist dalam [0, 1] (dicek dengan `stopifnot`).
- Seluruh 155 titik dipakai; tidak ada imputasi dan tidak ada data yang dikeluarkan.

## Transformasi
- `log_zinc = log(zinc)` sebagai respons model (kemencengan zinc 1.47 turun menjadi 0.33).
- Kolom yang disimpan pada data analitik: x, y, zinc, dist, dist.m, log_zinc.
- Kovariat model: `dist` (tersedia di titik dan grid). `dist.m` hanya dipakai untuk menerjemahkan efek ke meter melalui regresi kalibrasi `dist.m ~ dist` (kemiringan sekitar 1.128,8 m per satuan dist, R2 = 0,968).

## Penyimpanan
- Data mentah: `data/raw/meuse_raw.csv` (tidak diubah).
- Data analitik: `data/processed/meuse_clean_155.csv` dan `.rds`.
- Semua transformasi dilakukan lewat skrip; tidak ada penyuntingan manual.

## Catatan
- 35 dari 3.103 sel grid memiliki `dist` di atas maksimum data (0.88), sehingga prediksi di sana merupakan ekstrapolasi kovariat.
