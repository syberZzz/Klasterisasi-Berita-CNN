# Pengelompokan Artikel Berita Politik CNN Indonesia Menggunakan TF-IDF dan DBSCAN

Repositori ini berisi kode eksperimen lengkap (dari pengolahan data hingga evaluasi dan visualisasi distribusi bulanan) untuk Tugas Besar Mata Kuliah Data Mining, Program Studi Teknik Komputer, Fakultas Teknik, Universitas Negeri Makassar.

**Anggota Kelompok:**
- M. Alfa Reza Irmanto
- Aditya Firgiawan Barata
- Risdayanti A. Adam

**Dosen Pengampu:**
- Dewi Fatmarani Surianto
- Asmaul Husna Nasrullah

## Deskripsi
Penelitian ini mengelompokkan **10.000 artikel berita politik CNN Indonesia** (periode 1 Juni 2021 – 21 Februari 2023) secara *unsupervised* menggunakan **TF-IDF** (500 fitur, 1–3 gram), **Truncated SVD** (`k = 100`), dan **DBSCAN** dengan jarak *cosine*.

Eksperimen membandingkan tiga skenario *preprocessing* secara bertingkat:
- **S0 (kontrol):** pembersihan dasar + 123 *stopword* umum Sastrawi.
- **S1:** S0 + 65 *stopword* khusus domain berita (identitas media, kata pelapor/kutipan, nama hari dan bulan).
- **S2:** S1 + penghapusan 8 pola segmen templat artikel berbasis *regex* (iklan, *dateline*, penanda video, tautan *Lihat Juga*/*Baca Juga*, inisial penulis, dan penanda tanggal).

Evaluasi menggunakan *silhouette coefficient*, *purity* (terhadap 30 tag redaksi teratas), jumlah klaster, persentase klaster terbesar, dan persentase *noise* pada 40 konfigurasi *grid* per skenario (120 total), dilanjutkan uji sensitivitas batas *noise* (40/50/60%) dan uji kestabilan 5 *seed* (`0–4`).

## Ringkasan Hasil
Konfigurasi terbaik: `eps = 0,15`, `min_samples = 10` (rata-rata ± simpangan baku 5 *seed*):

| Skenario | Klaster | Noise (%) | Silhouette | Purity |
|---|---|---|---|---|
| S0 | 39,6 ± 1,8 | 49,5 ± 0,2 | 0,106 ± 0,037 | 0,451 ± 0,015 |
| **S1** | **46,0 ± 1,2** | **48,0 ± 0,1** | **0,193 ± 0,011** | **0,490 ± 0,001** |
| S2 | 44,0 ± 2,0 | 49,5 ± 0,2 | 0,177 ± 0,012 | 0,475 ± 0,001 |

**S1** dipilih sebagai skenario terbaik karena memiliki rata-rata *silhouette* dan *purity* tertinggi. Peningkatan S0 → S1 melebihi variasi antar-*seed*, sedangkan selisih *silhouette* S1 dan S2 masih dalam rentang variasi *seed*. Profil 5 klaster terbesar S1 dan distribusi bulanannya divisualisasikan untuk melihat pola topik berkelanjutan dan episodik.

## Sumber Dataset
- **Nama Dataset:** Indonesian Fact and Hoax Political News (Kaggle)
- **Tautan:** https://www.kaggle.com/datasets/linkgish/indonesian-fact-and-hoax-political-news
- **Subset yang Digunakan:** berita fakta media arus utama **CNN Indonesia** (10.000 artikel, 1 Juni 2021 – 21 Februari 2023)
- **Format:** Microsoft Excel (`.xlsx`) dengan 6 kolom (`Title`, `Timestamp`, `FullText`, `Tags`, `Author`, `Url`)

> Dataset tidak disertakan dalam repositori ini. Unduh dari Kaggle, lalu simpan subset CNN Indonesia dengan nama `dataset_cnn_10k.xlsx` di folder yang sama dengan notebook (atau ubah variabel `DATA_PATH` di sel pertama notebook).

## Struktur Repositori
```
Klasterisasi-Berita-CNN/
├── klasterisasi_cnn_s1.ipynb   # notebook eksperimen utama
├── README.md
└── dataset_cnn_10k.xlsx        # diunduh terpisah dari Kaggle (tidak di-commit)
```

## Dependensi
Python 3.9+ dengan pustaka berikut:
- `pandas`
- `numpy`
- `scikit-learn`
- `Sastrawi`
- `matplotlib`
- `openpyxl` (untuk membaca berkas `.xlsx`)
- `jupyter` / `notebook`

## Cara Menjalankan
1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/syberZzz/Klasterisasi-Berita-CNN.git
   cd Klasterisasi-Berita-CNN
   ```
2. **Instal dependensi:**
   ```bash
   pip install pandas numpy scikit-learn Sastrawi matplotlib openpyxl notebook
   ```
3. **Siapkan dataset:** unduh dari tautan Kaggle di atas dan simpan sebagai `dataset_cnn_10k.xlsx` di folder repositori.
4. **Jalankan notebook:**
   ```bash
   jupyter notebook klasterisasi_cnn_s1.ipynb
   ```
   Lalu pilih **Kernel → Restart & Run All**. Seluruh hasil (tabel evaluasi, uji kestabilan, profil klaster, dan grafik distribusi bulanan) dapat direproduksi karena *seed* sudah ditetapkan (`SEED = 42` untuk seleksi *grid*, `0–4` untuk uji kestabilan).

## Catatan
- Notebook juga memuat analisis tambahan (opsional) yang menguji S1 dengan 3.000 fitur unigram sebagai pembanding terhadap konfigurasi 500 fitur.
- Label topik pada grafik dibuat otomatis dari 3 kata penciri teratas tiap klaster. Penamaan topik pada artikel (Tabel 4) merupakan penafsiran manual peneliti.