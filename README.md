# fuzzy-vs-rf-imdb-rating

Kode dan hasil eksperimen untuk naskah **"Akurasi dan Interpretabilitas Prediksi Rating IMDb: Sistem Inferensi Fuzzy versus Random Forest"** (Johanes Kevin Agustahadi, School of Computing, Telkom University).

Repositori ini memuat protokol perbandingan yang adil antara sistem inferensi fuzzy (Mamdani dan Sugeno, dibangun dari awal) dan Random Forest untuk memprediksi rating pengguna IMDb pada judul-judul Netflix. Perbandingan mencakup akurasi, keterbacaan (jumlah dan panjang aturan), dan kesesuaian penjelasan terhadap SHAP.

## Ringkasan

- **Masukan (5 atribut):** `imdbNumRatings`, `totalHoursWatched`, `directorCount`, `castCount`, `writerCount`. **Keluaran:** `imdbUserRating` (skala 1-10).
- **Model:** baseline rata-rata, Mamdani dan Sugeno (versi awal dan terkalibrasi, 20 aturan), pohon keputusan dangkal (kedalaman 3), Random Forest, dan aturan ringkas hasil ekstraksi Random Forest.
- **Protokol:** validasi silang 10-lipatan diulang 5 kali (50 evaluasi per model) pada lipatan yang identik untuk semua model, dibagi per judul (`imdbLink`) dan berstrata menurut interval rating. Semua parameter yang dipelajari (persentil fungsi keanggotaan, kalibrasi, hiperparameter) dihitung hanya dari data latih tiap lipatan.
- **Data:** 6.746 baris mentah, 6.410 baris setelah praproses, 6.263 judul IMDb unik.

## Ringkasan Visual

Beberapa visualisasi utama dari keluaran eksperimen (`results/figures/`):

### 1. Rating Aktual vs. Prediksi Luar-Lipatan
![Rating Aktual vs Prediksi](results/figures/aktual_vs_prediksi.png)

### 2. Kompromi Akurasi (Galat) vs. Kompleksitas Aturan
![Galat vs Jumlah Aturan](results/figures/galat_vs_aturan.png)

### 3. Porsi Kepentingan Atribut dan Kesesuaian terhadap SHAP
![Kepentingan Atribut](results/figures/kepentingan_atribut_paper.png)

## Struktur

```
.
├── notebook_eksperimen.ipynb   # seluruh eksperimen (jalankan dari atas ke bawah)
├── requirements.txt
├── data/
│   └── cleanDataFilmFlat.csv   # data masukan
└── results/                    # keluaran notebook (dibuat/ditimpa otomatis)
    ├── *.csv, *.json, *.tex
    └── figures/
```

Basis aturan fuzzy (20 aturan JIKA-MAKA), definisi fungsi keanggotaan, dan kalibrasi sisi keluaran ada di bagian "3. Sistem inferensi fuzzy dari awal" pada notebook.

## Cara menjalankan

Kebutuhan: Python 3.10 atau lebih baru. Hasil di naskah dijalankan dengan Python 3.13.

```bash
git clone https://github.com/kep1nZip/fuzzy-vs-rf-imdb-rating.git
cd fuzzy-vs-rf-imdb-rating
pip install -r requirements.txt
jupyter notebook notebook_eksperimen.ipynb
```

Lalu pilih **Run > Run All Cells**. Berkas data sudah tersedia di `data/cleanDataFilmFlat.csv`; folder `results/` dibuat otomatis.

**Waktu jalan (perkiraan, 1 inti CPU):** konfigurasi default (10-lipatan x 5 pengulangan + analisis sensitivitas) sekitar 10-15 menit; makin banyak inti CPU, makin cepat. Untuk uji cepat (sekitar 2 menit), atur variabel lingkungan sebelum membuka notebook:

```bash
# Mac/Linux
N_REPEATS=1 RUN_SENSITIVITY=0 jupyter notebook
# Windows (cmd)
set N_REPEATS=1 && set RUN_SENSITIVITY=0 && jupyter notebook
```

### Pengaturan

Dapat diubah lewat variabel lingkungan atau sel "0. Konfigurasi":

| Variabel | Default | Arti |
|---|---|---|
| `SEED` | 42 | biji acak |
| `K_FOLDS` | 10 | jumlah lipatan |
| `N_REPEATS` | 5 | pengulangan validasi silang |
| `N_BINS` | 5 | interval rating untuk stratifikasi |
| `RF_TUNE` | 1 | setel hiperparameter RF di dalam data latih |
| `RF_N_ESTIMATORS` | 200 | jumlah pohon RF akhir (100 saat penyetelan) |
| `INTERPRET_REPEATS` | 1 | pengulangan yang dipakai untuk SHAP dan ekstraksi aturan |
| `RUN_SENSITIVITY` | 1 | jalankan analisis sensitivitas (tanpa baris serial) |
| `SENS_REPEATS` | 1 | pengulangan untuk analisis sensitivitas |

Menjalankan dengan `N_REPEATS` atau `K_FOLDS` selain default akan menghasilkan angka yang berbeda dari naskah.

## Keluaran dan padanannya di naskah

| Berkas di `results/` | Isi | Di naskah |
|---|---|---|
| `ringkasan_akurasi.csv`, `tabel_akurasi.tex` | MAE, RMSE, R² (rata-rata ± SD, 50 evaluasi) | Tabel 1 |
| `uji_statistik.csv` | uji Wilcoxon dan uji-t terkoreksi, koreksi Holm, selisih MAE, persen menang | Tabel 2 |
| `kompleksitas.csv`, `aturan_ringkas_rf.csv`, `aktivasi_aturan.csv` | jumlah dan panjang aturan, aturan ringkas RF, frekuensi aturan aktif | Tabel 3, Bagian 4.3 |
| `kesesuaian_penjelasan.csv`, `kesesuaian_per_lipatan.csv`, `tabel_kesesuaian.tex` | Spearman dan kemiripan besaran terhadap SHAP | Tabel 4, Bagian 4.4 |
| `kepentingan_atribut.csv`, `selisih_kepentingan.csv` | porsi kepentingan atribut dan selisih terhadap SHAP | Gambar 2 |
| `kalibrasi.csv`, `kalibrasi_tanpa_urutan.csv` | konstanta label terkalibrasi dengan dan tanpa syarat urutan | Pembahasan (4.5.b) |
| `hiperparameter_rf.csv` | hiperparameter RF terpilih per lipatan | Bagian 4.1 |
| `metrik_per_lipatan.csv` | metrik tiap lipatan dan model | dasar Tabel 1-2 |
| `angka_pendukung.json` | angka lain yang dikutip di teks (statistik data, korelasi, sensitivitas, dll.) | teks |
| `figures/aktual_vs_prediksi.pdf` (`.png`) | rating aktual vs prediksi luar-lipatan | Gambar 1 |
| `figures/kepentingan_atribut.pdf`, `kepentingan_atribut_paper.png` | porsi kepentingan dan selisih terhadap SHAP | Gambar 2 |
| `figures/eda_*.png`, `fungsi_keanggotaan.png`, `galat_*.png`, `kalibrasi_konstanta.png` | gambar pendukung | tidak dimuat di naskah |

Angka di `results/` yang dibagikan di repositori adalah keluaran dari satu kali jalan dengan konfigurasi default dan `SEED=42`.

## Data

`data/cleanDataFilmFlat.csv` diturunkan dari dataset [NetFlix-Imdb-Engagements-Films](https://huggingface.co/datasets/mattrichmo/NetFlix-Imdb-Engagements-Films) (mattrichmo, Hugging Face). Praproses di notebook: nilai `imdbNumRatings` berakhiran K atau M diubah menjadi angka, lalu baris yang kosong pada kelima atribut atau target dibuang. Lisensi dan ketentuan penggunaan data mengikuti halaman dataset asli.

## Catatan reproduksibilitas

- Hasil bergantung pada versi pustaka (terutama scikit-learn dan SHAP). Versi tidak dikunci di `requirements.txt`; selisih kecil pada angka di digit terakhir mungkin muncul pada versi lain.
- Penjelasan (SHAP, oklusi, pemakaian aturan), ekstraksi aturan, dan kalibrasi tanpa syarat urutan dihitung pada pengulangan pertama saja (10 lipatan), sesuai naskah.
- Struktur 20 aturan fuzzy dirancang manual pada tugas besar awal dengan melihat seluruh data; hanya fungsi keanggotaan masukan, kalibrasi keluaran, dan hiperparameter yang dihitung dari data latih tiap lipatan.

## Sitasi

Naskah belum terbit. Sementara itu, silakan merujuk ke repositori ini:

```bibtex
@misc{agustahadi2026fuzzyrf,
  author = {Johanes Kevin Agustahadi},
  title  = {Akurasi dan Interpretabilitas Prediksi Rating IMDb: Sistem Inferensi Fuzzy versus Random Forest},
  year   = {2026},
  note   = {Kode dan hasil eksperimen},
  url    = {https://github.com/kep1nZip/fuzzy-vs-rf-imdb-rating}
}
```

## Lisensi

Kode: MIT (lihat `LICENSE`). Data mengikuti lisensi dataset asli (lihat bagian Data).

## Kontak

Johanes Kevin Agustahadi, johaneskevin@student.telkomuniversity.ac.id