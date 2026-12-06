# Perbandingan Linkage Hierarchical Agglomerative Clustering pada Profil Gizi Balita Stunting Posyandu di Kabupaten Jeneponto

## Deskripsi Proyek

Proyek ini merupakan implementasi Data Mining tanpa label (*unsupervised learning*) untuk mengelompokkan 553 Posyandu di Kabupaten Jeneponto berdasarkan profil status gizi balita tahun 2024. Data yang digunakan berjumlah 31.740 catatan pengukuran balita dengan tiga indikator Z-score standar WHO, yaitu HAZ (*stunting*), WAZ (*underweight*), dan WHZ (*wasting*).

Kabupaten Jeneponto memiliki prevalensi stunting sebesar 37,0%, tertinggi di Sulawesi Selatan. Prevalensi tingkat kabupaten tidak menunjukkan Posyandu mana yang perlu ditangani lebih dulu, sehingga penelitian ini membangun pemetaan prioritas intervensi di tingkat Posyandu.

Penelitian ini membandingkan tiga kriteria penggabungan (*linkage*) pada Hierarchical Agglomerative Clustering (HAC), yaitu **Ward**, **complete**, dan **average**, dengan evaluasi melalui korelasi kofenetik, *Silhouette Score*, *Davies-Bouldin Index* (DBI), dan validitas ukuran klaster. K-Means digunakan sebagai baseline kontrol.

## Metode Penelitian

Penelitian ini bersifat komparatif terapan dengan tahapan berikut:

1. **Pengumpulan data**: dataset antropometri balita Kabupaten Jeneponto tahun 2024.
2. **Audit dan pembersihan data**: pengecekan *missing value*, duplikasi, korelasi antarindikator, dan pencilan (metode IQR). Pembersihan menghapus Z-score kosong atau tidak valid dan nilai di luar batas WHO (HAZ −6 s.d. 6; WAZ −6 s.d. 5; WHZ −5 s.d. 5).
3. **Agregasi per Posyandu**: data individu diringkas menjadi sembilan fitur numerik per Posyandu (rata-rata dan standar deviasi Z-score, serta proporsi kategori *stunted*, *underfed*, dan *wasting*). Posyandu dengan kurang dari lima balita disisihkan, menyisakan 553 Posyandu.
4. **Standardisasi**: `StandardScaler` pada sembilan fitur. Variabel `Jumlah_Balita` tidak dimasukkan ke fitur klasterisasi, tetapi digunakan pada uji sensitivitas.
5. **Pemodelan HAC**: jarak Euclidean dengan linkage Ward, complete, dan average pada rentang K = 2 sampai K = 10.
6. **Evaluasi partisi**: korelasi kofenetik, Silhouette Score, DBI, dan validitas klaster. Sebuah konfigurasi dinyatakan valid jika klaster terkecilnya memiliki minimal 10 Posyandu.
7. **Pemilihan model dan profil klaster**: linkage terpilih diprofilkan dan klaster diurutkan menjadi prioritas intervensi berdasarkan proporsi *stunted*.

## Hasil Utama

- **Korelasi kofenetik**: average (0,6276) > Ward (0,4339) > complete (0,3842). Average membentuk klaster hampir tunggal, sehingga nilai tingginya tidak dapat dijadikan dasar pemilihan.
- **Validitas**: 17 dari 27 konfigurasi HAC tidak valid. Ward valid pada seluruh K = 2 sampai K = 10, complete hanya valid pada K = 2, dan average tidak valid pada seluruh K.
- **Model terpilih**: HAC Ward dengan K = 3 (Silhouette Score 0,1701; DBI 1,6582).
- **Prioritas intervensi**:

| Prioritas | Jumlah Posyandu | Total Balita | Stunted (%) |
|---|---|---|---|
| 1 | 258 | 14.102 | 34,78 |
| 2 | 238 | 13.860 | 19,05 |
| 3 | 57 | 2.892 | 3,57 |

## Struktur Direktori

```text
Kelompok_X_HAC_Stunting/
├── README.md
├── requirements.txt
├── eksperimen.ipynb          # Seluruh pipeline: EDA, cleaning, agregasi, K-Means baseline, HAC
├── 2024.xlsx                 # Dataset mentah (31.740 baris, 17 atribut)
└── hasil/
    ├── Dataset_Cleaned.xlsx              # Hasil pembersihan data individu
    ├── Dataset_Agregasi_Posyandu.xlsx    # Dataset 559 Posyandu hasil agregasi
    ├── Evaluasi_Baseline_KMeans.xlsx     # Evaluasi K-Means (baseline kontrol)
    ├── Evaluasi_HAC.xlsx                 # Evaluasi 3 linkage x K = 2..10
    └── Profil_Klaster_Ward.xlsx          # Profil klaster Ward K = 3
```

## Teknologi dan Library

- Python 3
- pandas, NumPy
- scikit-learn (`StandardScaler`, `KMeans`, `silhouette_score`, `davies_bouldin_score`)
- SciPy (`linkage`, `fcluster`, `cophenet`, `pdist`)
- Matplotlib, Seaborn, Plotly
- openpyxl (dibutuhkan pandas untuk membaca dan menulis file `.xlsx`)
- Jupyter Notebook

## Instalasi

Pastikan Python 3 sudah terpasang.

Clone repository:

```bash
git clone https://github.com/USERNAME/NAMA_REPOSITORY.git
```

Masuk ke direktori proyek:

```bash
cd NAMA_REPOSITORY
```

Instal dependensi:

```bash
pip install pandas numpy scikit-learn scipy matplotlib seaborn plotly openpyxl jupyter
```

## Cara Menjalankan Program

1. Pastikan file `2024.xlsx` berada di direktori yang sama dengan `eksperimen.ipynb`.
2. Buka notebook:

```bash
jupyter notebook eksperimen.ipynb
```

3. Jalankan seluruh sel secara berurutan (*Run All* atau dari atas ke bawah). Urutan ini penting karena setiap sel bergantung pada variabel dan file hasil sel sebelumnya.

Notebook akan menulis seluruh file keluaran ke direktori kerja. Salin file tersebut ke folder `hasil/` jika ingin menyimpannya sesuai struktur di atas.

## Evaluasi

Evaluasi menggunakan metrik berikut:

- **Korelasi kofenetik** (khusus HAC): kesetiaan dendrogram terhadap jarak asli.
- **Silhouette Score**: kekompakan dan keterpisahan klaster, pada rentang −1 sampai 1.
- **Davies-Bouldin Index (DBI)**: rasio sebaran intra-klaster terhadap jarak antar-centroid. Nilai lebih rendah lebih baik.
- **Ukuran klaster terkecil**: syarat validitas minimal 10 Posyandu per klaster.
- **Inertia** (khusus K-Means): dipakai pada Elbow Method.

Sebagai batas bawah, partisi acak dengan K = 3 (20 seed) menghasilkan Silhouette rata-rata −0,0142 dan DBI rata-rata 23,19.

## Dataset dan Anotasi

Dataset berisi catatan antropometri balita Kabupaten Jeneponto tahun 2024 dengan atribut identitas wilayah (*District*, *Public Health Center (Puskesmas)*, *Posyandu (Integrated Service Post)*), *Gender*, serta indikator Z-score standar WHO beserta kategori statusnya.

**Sumber dataset:** Mendeley Data, DOI [10.17632/wzwpc9j5bx.1](https://doi.org/10.17632/wzwpc9j5bx.1), berlisensi CC BY 4.0.

**Catatan pembersihan:** Nilai Z-score yang berubah menjadi tanggal akibat konversi Excel dianggap tidak valid dan dihapus. Nama Posyandu yang mengandung typo dikoreksi melalui kamus perbaikan pada tahap agregasi.

## Reproducibility

- Algoritma HAC bersifat deterministik untuk data dan parameter yang sama.
- K-Means (baseline) menggunakan `random_state = 42` dan `n_init = 10`.
- Scaler dihitung dari seluruh 553 Posyandu tanpa penggunaan label, karena pembelajaran tanpa label tidak memerlukan pemisahan data latih dan uji.
- Versi library yang digunakan sebaiknya dicatat di `requirements.txt` untuk memastikan hasil dapat direproduksi.

## Keterbatasan

- Pemisahan antar-Posyandu bersifat kontinu, dengan Silhouette Score 0,14 sampai 0,24 untuk Ward.
- Hasil Ward sensitif terhadap penambahan variabel `Jumlah_Balita`. Pada uji sensitivitas, Ward gagal pada K = 6 sampai 10.
- Data hanya mencakup satu tahun di satu kabupaten.
- Proporsi stunting data Posyandu (24,80%) berbeda dengan estimasi SSGI Kabupaten Jeneponto (37,0%). Oleh karena itu, hasil lebih tepat digunakan sebagai peringkat prioritas relatif antar-Posyandu, bukan estimasi prevalensi absolut.

## Author

**Kelompok [8] – 

- Adam Badiilah Anwar
- Muh Riski F Aras
- Yunita Muthaminnah Ibrahim
- Sulfiana
