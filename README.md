# Perbandingan Linkage Hierarchical Agglomerative Clustering pada Profil Gizi Balita Stunting Posyandu di Kabupaten Jeneponto

## Deskripsi Proyek

Proyek ini merupakan implementasi Data Mining tanpa label (*unsupervised learning*) untuk mengelompokkan 553 Posyandu di Kabupaten Jeneponto berdasarkan profil status gizi balita tahun 2024. Data yang digunakan berjumlah 31.740 catatan pengukuran balita dengan tiga indikator Z-score standar WHO, yaitu HAZ (*stunting*), WAZ (*underweight*), dan WHZ (*wasting*).

Kabupaten Jeneponto memiliki prevalensi stunting sebesar 37,0%, tertinggi di Sulawesi Selatan. Angka tingkat kabupaten belum menunjukkan Posyandu mana yang perlu ditangani lebih dulu, sehingga penelitian ini membangun pemetaan prioritas intervensi di tingkat Posyandu.

Penelitian ini membandingkan tiga kriteria penggabungan (*linkage*) pada Hierarchical Agglomerative Clustering (HAC), yaitu **Ward**, **complete**, dan **average**. Setiap konfigurasi dinilai menggunakan korelasi kofenetik, *Silhouette Score*, *Davies-Bouldin Index* (DBI), dan ukuran klaster terkecil. K-Means dijalankan sebagai baseline kontrol dan tidak dibahas dalam hasil.

## Metode Penelitian

Penelitian ini bersifat komparatif terapan dengan tahapan berikut:

1. **Pengumpulan data**: dataset antropometri balita Kabupaten Jeneponto tahun 2024 (sumber: Kaggle, lihat bagian Dataset).
2. **Audit dan pembersihan data**: pengecekan *missing value*, duplikasi, korelasi antarindikator, dan pencilan (metode IQR). Pembersihan menghapus Z-score kosong atau tidak valid serta nilai di luar batas WHO (HAZ −6 s.d. 6; WAZ −6 s.d. 5; WHZ −5 s.d. 5).
3. **Agregasi per Posyandu**: data individu diringkas menjadi sembilan fitur numerik per Posyandu, yaitu rata-rata dan standar deviasi Z-score HAZ, WAZ, dan WHZ, serta proporsi balita *stunted*, *underfed*, dan *wasting*. Posyandu dengan kurang dari lima balita disisihkan, sehingga tersisa 553 Posyandu.
4. **Standardisasi**: `StandardScaler` dihitung dari seluruh 553 Posyandu. Variabel `Jumlah_Balita` tidak dimasukkan ke fitur klasterisasi, tetapi digunakan dalam uji sensitivitas.
5. **Pemodelan HAC**: jarak Euclidean dengan linkage Ward, complete, dan average pada rentang K = 2 sampai K = 10.
6. **Evaluasi partisi**: korelasi kofenetik, Silhouette Score, DBI, dan validitas ukuran klaster. Sebuah konfigurasi dinyatakan valid jika klaster terkecilnya memiliki minimal 10 Posyandu.
7. **Pemilihan model**: konfigurasi yang tidak valid disaring terlebih dahulu. Dari konfigurasi yang valid, dipilih yang memiliki Silhouette Score tertinggi dan DBI terendah.
8. **Profil klaster**: klaster terpilih diprofilkan dan diurutkan menjadi prioritas intervensi berdasarkan proporsi *stunted*.

## Hasil Utama

- **Korelasi kofenetik**: average (0,6276) > Ward (0,4339) > complete (0,3842). Nilai tertinggi ini tidak menjadi dasar pemilihan karena average membentuk klaster dominan.
- **Validitas**: 17 dari 27 konfigurasi HAC tidak valid. Ward valid pada seluruh K = 2 sampai K = 10, complete hanya valid pada K = 2, dan average tidak valid pada seluruh K.
- **Model terpilih**: HAC Ward dengan **K = 2**, yang memiliki Silhouette Score tertinggi (0,2350) dan DBI terendah (1,5242) di antara konfigurasi Ward yang valid.
- **Prioritas intervensi**:

| Prioritas | Jumlah Posyandu | Total Balita | Stunted (%) | Underfed (%) | Wasting (%) |
|---|---|---|---|---|---|
| 1 | 258 | 14.102 | 34,78 | 26,86 | 9,40 |
| 2 | 295 | 16.752 | 16,06 | 8,69 | 3,16 |

## Struktur Direktori

```text
Kelompok_X_HAC_Stunting/
├── README.md
├── requirements.txt
├── eksperimen_1.ipynb                    # Seluruh pipeline: EDA, cleaning, agregasi, K-Means baseline, HAC
├── 2024.xlsx                             # Dataset mentah (31.740 baris, 17 atribut)
└── hasil/
    ├── Dataset_Cleaned.xlsx              # Data individu setelah pembersihan
    ├── Dataset_Agregasi_Posyandu.xlsx    # 553 Posyandu hasil agregasi (9 fitur)
    ├── Evaluasi_Baseline_KMeans.xlsx     # Evaluasi K-Means (baseline kontrol), K = 2..10
    ├── Evaluasi_HAC.xlsx                 # Evaluasi 3 linkage x K = 2..10
    └── Profil_Klaster_Ward.xlsx          # Profil klaster Ward K = 2
```

Catatan: notebook menulis seluruh file keluaran ke direktori kerja. Pindahkan file `.xlsx` hasil ke folder `hasil/` jika ingin menyusun struktur seperti di atas.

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

1. Pastikan file `2024.xlsx` berada di direktori yang sama dengan `eksperimen_1.ipynb`.
2. Buka notebook:

```bash
jupyter notebook eksperimen_1.ipynb
```

3. Jalankan seluruh sel secara berurutan (*Restart & Run All*). Urutan ini penting karena setiap sel bergantung pada variabel dari sel sebelumnya. Nilai `K_TERPILIH = 2` pada sel profil klaster harus tetap dipertahankan agar sesuai dengan artikel.

## Evaluasi

- **Korelasi kofenetik** (khusus HAC): kesesuaian dendrogram dengan jarak asli antar-Posyandu.
- **Silhouette Score**: kekompakan dan keterpisahan klaster, pada rentang −1 sampai 1.
- **Davies-Bouldin Index (DBI)**: rasio sebaran intra-klaster terhadap jarak antar-centroid. Nilai lebih rendah lebih baik.
- **Ukuran klaster terkecil**: syarat validitas minimal 10 Posyandu per klaster.
- **Inertia** (khusus K-Means): dipakai pada Elbow Method.

Sebagai batas bawah, partisi acak dengan K = 2 (20 seed) menghasilkan Silhouette rata-rata 0,0005 (SD 0,0014) dan DBI rata-rata 23,66 (SD 10,35).

## Dataset dan Anotasi

Dataset berisi catatan stunting dan status gizi (antropometri) balita Kabupaten Jeneponto, Sulawesi Selatan, tahun 2024. Atributnya meliputi identitas wilayah (*District*, *Public Health Center (Puskesmas)*, *Posyandu (Integrated Service Post)*), *Gender*, serta indikator Z-score standar WHO beserta kategori statusnya.

**Sumber dataset:** Kaggle, [Dataset Stunting and Nutritional Status of Toddler from Jeneponto Regency](https://www.kaggle.com/datasets/wansabrina/stunting-and-nutritional-dataset).

**Catatan pembersihan:** Nilai Z-score yang berubah menjadi tanggal akibat konversi Excel dianggap tidak valid dan dihapus. Nilai di luar batas plausibilitas WHO juga dihapus. Kehilangan data total sebesar 886 balita (2,79%).

## Reproducibility

- Algoritma HAC bersifat deterministik untuk data dan parameter yang sama.
- K-Means (baseline) menggunakan `random_state = 42` dan `n_init = 10`.
- Partisi acak pada baseline menggunakan `np.random.default_rng(seed)` untuk seed 0 sampai 19.
- Scaler dihitung dari seluruh 553 Posyandu tanpa penggunaan label, karena pembelajaran tanpa label tidak memerlukan pemisahan data latih dan uji.
- Versi library sebaiknya dicatat di `requirements.txt` agar hasil dapat direproduksi.

## Keterbatasan

- Pemisahan antar-Posyandu bersifat kontinu, ditunjukkan oleh Silhouette Score model terpilih yang hanya 0,2350.
- Hasil Ward sensitif terhadap penambahan variabel `Jumlah_Balita`. Pada uji sensitivitas, Ward gagal pada K = 6 sampai 10.
- Data hanya mencakup satu tahun di satu kabupaten.
- Proporsi stunting data Posyandu (24,80%) berbeda dengan estimasi SSGI Kabupaten Jeneponto (37,0%). Oleh karena itu, hasil lebih tepat dibaca sebagai peringkat relatif antar-Posyandu, bukan estimasi prevalensi absolut.

## Author

**Kelompok 8**

- Adam Badiilah Anwar
- Muh Riski F Aras
- Yunita Muthaminnah Ibrahim
- Sulfiana
