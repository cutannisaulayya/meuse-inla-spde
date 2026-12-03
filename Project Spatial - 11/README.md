# Pemetaan Konsentrasi Zinc Sungai Meuse dengan INLA-SPDE

Proyek P30 (INLA-SPDE untuk *Continuous Spatial Field*), Kelompok 11, Statistika Spasial.
Model: log(zinc) \~ dist + medan Matern (SPDE), diestimasi dengan R-INLA; data `meuse` dan `meuse.grid` dari paket R `sp`.

## Cara menjalankan ulang

1. Pasang R (>= 4.4) dan RStudio. Pasang paket: `INLA` (dari https://inla.r-inla-download.org/R/stable), `fmesher`, `sp`, `gstat`, `ape`, `dplyr`, `ggplot2`, `knitr`, `rmarkdown`.
2. Taruh `Analisis\_Meuse.Rmd` di folder kerja (semua path relatif).
3. Buka di RStudio lalu klik **Knit** (HTML). Waktu proses beberapa menit karena ada puluhan estimasi INLA (validasi silang dan sensitivitas).
4. Seluruh tabel, peta, diagnostik, dan kesimpulan dihitung ulang dari awal. Seed: `set.seed(123)`.

## Struktur folder

```
.
├── README.md
├── Analisis\_Meuse.Rmd          # skrip utama (urutan bab sama dengan paper)
├── Analisis\_Meuse.html         # hasil knit
├── sessionInfo.txt             # versi R dan paket (dibuat otomatis)
├── data/
│   ├── raw/                    # data mentah + sumber\_data.csv (provenance)
│   ├── processed/              # meuse\_clean\_155.csv / .rds
│   └── DATA\_DICTIONARY.csv
├── docs/
│   └── CATATAN\_CLEANING.md     # catatan cleaning dan provenance
├── output/
│   ├── tables/                 # Tabel 1-5 dan tabel pendukung (.csv)
│   └── figures/                # gambar hasil knit
└── dash\_data/                  # CSV untuk dashboard
```

## Data dan lisensi

Data berasal dari paket R `sp` (survei logam berat Rikken dan Van Rijn, 1993, dataran banjir Sungai Meuse dekat Stein, Belanda); lisensi paket GPL (>= 2). Data bersifat publik, tidak ada data berlisensi terbatas. Lihat `data/DATA\_DICTIONARY.csv` dan `docs/CATATAN\_CLEANING.md`.

## Reproduktibilitas

* Seed: 123 (pembagian lipatan acak dan k-means, uji permutasi Geary's C).
* Versi lingkungan yang dipakai: lihat `sessionInfo.txt` (dibuat otomatis oleh Rmd).
* Koordinat: RD New (EPSG:28992), satuan meter.

## Pernyataan penggunaan AI

Asisten AI (Claude, Anthropic) dipakai untuk membantu merapikan skrip, menelusuri galat, dan menyusun draf naskah. Seluruh analisis dijalankan oleh penulis, yang bertanggung jawab atas isi dan kesimpulan.

## Anggota

Kelompok 11: Cut Annisa Ulayya (140610240024), Lingga Azzahra(140610240016), Nana Puspita Huwaina (140610240070), Nur Tiara Azizah Anwar (140610240029).

