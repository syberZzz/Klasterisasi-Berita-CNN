# Pengelompokan Artikel Berita Politik CNN Indonesia Menggunakan TF-IDF dan DBSCAN

Repositori ini berisi kode eksperimen lengkap (dari pengolahan data hingga evaluasi dan visualisasi distribusi bulanan) untuk Tugas Besar Mata Kuliah Data Mining, Program Studi Teknik Komputer, Fakultas Teknik, Universitas Negeri Makassar.

**Anggota Kelompok:**
- M. Alfa Reza Irmanto
- Aditya Firgiawan Barata
- Risdayanti A. Adam

## Deskripsi
Penelitian ini mengelompokkan **10.000 artikel berita politik CNN Indonesia** (periode 1 Juni 2021 – 21 Februari 2023) secara *unsupervised* menggunakan **TF-IDF** (500 fitur, 1–3 gram), **Truncated SVD** (`k = 100`), dan **DBSCAN** dengan jarak *cosine*.

Eksperimen membandingkan tiga skenario *preprocessing* secara bertingkat:
- **S0 (*Baseline* kontrol):** Pembersihan dasar + 123 *stopword* umum Sastrawi.
- **S1:** S0 + 65 *stopword* khusus domain berita politik.
- **S2:** S1 + penghapusan 8 pola segmen templat artikel berbasis *regex* (iklan, *dateline*, penanda video, tautan *Lihat Juga*, inisial penulis, dan penanda tanggal).

Evaluasi dilakukan menggunakan *silhouette coefficient*, *purity* (terhadap 30 tag redaksi teratas), jumlah klaster, persentase klaster terbesar, dan persentase *noise* pada 40 konfigurasi *grid* per skenario serta uji kestabilan 5 *seed* (`0–4`). Hasil menunjukkan `eps = 0,15` dan `min_samples = 10` sebagai konfigurasi terbaik dengan **S1** sebagai skenario paling unggul dan stabil, sedangkan profil 5 klaster terbesar beserta distribusi bulanannya divisualisasikan untuk melihat pola topik berkelanjutan dan episodik.

## Sumber Dataset
- **Nama Dataset:** Indonesian Fact and Hoax Political News (Kaggle)
- **Subset yang Digunakan:** Berita fakta media arus utama **CNN Indonesia** (10.000 artikel, 1 Juni 2021 – 21 Februari 2023)
- **Format:** Microsoft Excel (`.xlsx`) dengan 6 kolom (`Title`, `Timestamp`, `FullText`, `Tags`, `Author`, `Url`)
- **Tautan:** `<tempel-link-dataset-kaggle-di-sini>`

## Dependensi
Kode dijalankan menggunakan **Python 3.x** dengan pustaka berikut:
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
   git clone [https://github.com/syberZzz/Klasterisasi-Berita-CNN.git](https://github.com/syberZzz/Klasterisasi-Berita-CNN.git)
   cd Klasterisasi-Berita-CNN