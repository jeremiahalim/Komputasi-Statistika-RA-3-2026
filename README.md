# Regresi Linear Berganda dengan Pendekatan Resampling Bootstrap Pairs dan Simulasi Monte Carlo pada Indeks Pembangunan Manusia (IPM) 17 Kabupaten/Kota di Provinsi Sumatera Selatan Tahun 2025

**Tugas Besar Mata Kuliah Komputasi Statistik — Kelompok 3 · Kelas RA**  
Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera (ITERA) · 2026

## Anggota Kelompok 3 (Kelas RA)

- **Jeremia Halim** (`124450101`) — Implementasi Kode R & Simulasi
- **Hazel Mahesa Handhaka** (`124450114`) — Penyusunan & Verifikasi Laporan
- **Jacinda Kesya Alvara** (`124450023`) — Desain & Penyusunan Presentasi (PPT)
- **Felisya Nabila Putri Nugroho** (`124450104`) — Desain Poster & Ringkasan Temuan

## Ringkasan Proyek

Penelitian ini menganalisis pengaruh **Tingkat Pengangguran Terbuka (TPT)** dan **persentase penduduk miskin** terhadap **Indeks Pembangunan Manusia (IPM)** pada seluruh **17 kabupaten/kota di Provinsi Sumatera Selatan tahun 2025** berdasarkan data resmi BPS. Karena ukuran sampel sangat kecil (**n = 17, df = 14**) dan terdapat dua daerah berdaya ungkit (*leverage*) tinggi, kami menguji keandalan selang kepercayaan (CI) 95% **Regresi OLS (lm)** dibandingkan **Resampling Bootstrap Pairs** (*Percentile*, *Basic*, dan *BCa*; B = 2.000) serta memvalidasinya melalui **Simulasi Monte Carlo** (M = 1.000 pada galat Normal, ekor berat t₃, dan Eksponensial miring; variasi n = 17 → 240).

Seluruh analisis ditulis mandiri di **R dasar** melalui **8 fungsi kustom** (`baca_csv`, `bersihkan_nama`, `koef_ols`, `vif_manual`, `boot_reg`, `jack_accel`, `ci_bootstrap`, `sim_coverage`) dengan `SEED_UTAMA = 20261201`.

## Ringkasan Visual (Poster)

<img src="Poster_3_RA.png" alt="Poster Ringkasan Penelitian Kelompok 3 RA" width="100%">

## Visualisasi & Temuan Utama

### 1. Eksplorasi Data & Pola Korelasi (n = 17)
IPM Sumsel 2025 merentang dari **70,55 (PALI)** hingga **83,27 (Palembang)** dengan rata-rata **74,12** (16 dari 17 daerah masih di bawah 80). Korelasi **IPM–TPT positif kuat (r = +0,737)** akibat konsentrasi fasilitas pendidikan dan pasar kerja formal di perkotaan, **IPM–Kemiskinan negatif lemah (r = −0,265)**, dan **TPT–Kemiskinan nyaris nol (r = +0,023)** sehingga aman dari multikolinearitas.

<img src="output/01_scatter_ipm_tpt_miskin.png" alt="Scatter Plot IPM vs TPT dan Kemiskinan" width="100%">

<img src="output/02_boxplot_variabel.png" alt="Boxplot Sebaran IPM, TPT, dan Kemiskinan" width="100%">

### 2. Regresi Linear Berganda (OLS) & Diagnostik Asumsi
Persamaan terestimasi: `Ŷ (IPM) = 72,6718 + 1,9643·TPT − 0,5042·Kemiskinan` (**R² = 62,30%**, Adj. R² = 56,91%, F = 11,57, p = 0,0011). **TPT signifikan positif (p = 0,00047)**, sedangkan **kemiskinan negatif namun belum signifikan (p = 0,1073)**. Asumsi normalitas residual (**Shapiro-Wilk p = 0,2366**) dan **VIF = 1,001** aman, tetapi *Cook's Distance* (batas 4/n = 0,235) mendeteksi dua daerah sangat berpengaruh: **Musi Rawas Utara (D = 0,981)** dan **Kota Palembang (D = 0,383; h = 0,496)**.

<img src="output/03_diagnostik_ols.png" alt="Plot Diagnostik Regresi OLS" width="100%">

### 3. Resampling Bootstrap Pairs (B = 2.000) & Sensitivitas Jackknife
Pada n = 17, tiap daerah berpeluang **(16/17)¹⁷ = 35,71%** tidak terpilih dalam satu replikasi acak. Uji Jackknife menunjukkan absennya Palembang menurunkan slope TPT sebesar −0,42 dan absennya Muratara menaikkan slope kemiskinan sebesar +0,43, sehingga **SE Bootstrap melebar +30,1% hingga +31,8%** dibanding OLS (tervalidasi identik dengan paket `boot`). Meski demikian, seluruh 4 metode CI tetap sepakat: TPT signifikan positif dan Kemiskinan belum signifikan.

<img src="output/04_histogram_bootstrap.png" alt="Histogram Distribusi Bootstrap Pairs" width="100%">

### 4. Simulasi Monte Carlo (n = 17) & Skalabilitas Sampel (n = 17 → 240)
Pada sampel kecil **n = 17**, **CI OLS berbasis distribusi t** paling konsisten mendekati target 95% di semua skenario galat (**Normal 95,2% · Ekor Berat t₃ 94,6% · Miring 94,5%**), sedangkan Bootstrap *Percentile*, *Basic*, dan *BCa* mengalami *undercoverage* (**90,9%–93,4%**) akibat *narrowness bias* derajat bebas √(14/17) ≈ 0,9075 (Hesterberg, 2015).

<img src="output/05_cakupan_monte_carlo_n17.png" alt="Cakupan Simulasi Monte Carlo n=17" width="100%">

Saat ukuran sampel diperbesar dari **n = 17 menuju n = 240**, rata-rata lebar CI menyusut proporsional 1/√n (dari ~1,75 menjadi ~0,37) dan cakupan Bootstrap Basic membaik ke **94,1%–95,3%**, sementara OLS tetap stabil di kisaran 95%.

<img src="output/06_konvergensi_ukuran_sampel.png" alt="Konvergensi Ukuran Sampel n=17 hingga 240" width="100%">

## Kesimpulan & Saran

- **Pengaruh Prediktor:** TPT berpengaruh positif signifikan terhadap IPM Sumsel 2025 (+1,96 poin per 1% TPT), sedangkan kemiskinan berarah negatif (−0,50) namun belum signifikan pada n = 17.
- **OLS Unggul pada Sampel Kecil:** Pada n < 30 dengan asumsi klasik yang terpenuhi, CI parametrik **OLS (distribusi t)** lebih akurat dibanding Bootstrap Pairs murni.
- **Saran Praktis:** Gunakan OLS sebagai acuan utama yang dilengkapi diagnostik *Cook's Distance*, manfaatkan Bootstrap & Jackknife sebagai uji sensitivitas data ekstrem, dan perluas data ke regresi panel lintas tahun untuk meningkatkan daya uji statistik.

## Struktur Repositori

```text
Komputasi-Statistika-RA-3-2026/
├── README.md                                 # Dokumentasi visual & ringkasan penelitian
├── Laporan_3_RA.docx                         # Laporan lengkap Tugas Besar (Bab I–V & Pustaka)
├── PPT_3_RA.pptx                             # Slide presentasi kelompok (10 slide)
├── Poster_3_RA.png                           # Poster ringkasan penelitian
├── Video_3_RA.mp4                            # Video dokumentasi proses pengerjaan
├── codeR_3_RA.Rmd                            # Kode R Markdown mandiri (8 fungsi, seed 20261201)
├── data_awal_sumsel_2025.csv                 # Data mentah IPM & TPT BPS Sumsel 2025
├── kemiskinan_sumsel_2025.csv                # Data mentah Kemiskinan BPS Sumsel 2025
└── output/                                   # Plot hasil komputasi R
    ├── 01_scatter_ipm_tpt_miskin.png
    ├── 02_boxplot_variabel.png
    ├── 03_diagnostik_ols.png
    ├── 04_histogram_bootstrap.png
    ├── 05_cakupan_monte_carlo_n17.png
    └── 06_konvergensi_ukuran_sampel.png
```

## Cara Menjalankan Kode R

1. Pastikan `codeR_3_RA.Rmd`, `data_awal_sumsel_2025.csv`, dan `kemiskinan_sumsel_2025.csv` berada di folder yang sama.
2. Buka `codeR_3_RA.Rmd` di **RStudio** (R dasar + paket `boot`).
3. Klik **Knit** untuk mereproduksi seluruh angka dan grafik secara persis dengan `SEED_UTAMA = 20261201`.