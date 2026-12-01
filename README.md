# Regresi Linear Berganda dengan Pendekatan Resampling Bootstrap Pairs dan Simulasi Monte Carlo pada Indeks Pembangunan Manusia (IPM) 17 Kabupaten/Kota di Provinsi Sumatera Selatan Tahun 2025

**Tugas Besar Mata Kuliah Komputasi Statistik — Kelompok 3 · Kelas RA**  
Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera (ITERA) · 2026

---

## Anggota Kelompok 3 (Kelas RA)

| No | Nama Lengkap | NIM | Peran Utama |
| :-: | :--- | :---: | :--- |
| 1 | Jeremia Halim | 124450101 | Implementasi Kode R & Simulasi |
| 2 | Hazel Mahesa Handhaka | 124450114 | Penyusunan & Verifikasi Laporan |
| 3 | Jacinda Kesya Alvara | 124450023 | Desain & Penyusunan Presentasi (PPT) |
| 4 | Felisya Nabila Putri Nugroho | 124450104 | Desain Poster & Ringkasan Temuan |

---

## Ringkasan & Latar Belakang Penelitian

Capaian Indeks Pembangunan Manusia (IPM) di Provinsi Sumatera Selatan tahun 2025 menunjukkan disparitas antarwilayah yang tajam: dari 17 kabupaten/kota, hanya **Kota Palembang (83,27)** yang melampaui angka 80, sedangkan 16 daerah lainnya masih berada di bawah 80 dengan capaian terendah di **Kabupaten PALI (70,55)**.

Dari sisi komputasi statistik, pemodelan regresi linear berganda pada data *cross-section* tingkat kabupaten/kota dalam satu provinsi menghadapi kendala **ukuran sampel sangat kecil (n = 17, df = 14)** serta keberadaan daerah berdaya ungkit (*leverage*) tinggi. Oleh karena itu, penelitian ini bertujuan untuk:

1. Mengestimasi pengaruh **Tingkat Pengangguran Terbuka (TPT)** dan **persentase penduduk miskin** terhadap **IPM** di 17 kabupaten/kota Sumatera Selatan tahun 2025.
2. Membandingkan galat baku (*Standard Error*) dan selang kepercayaan (CI) 95% antara **Regresi OLS (lm)** dan **Resampling Bootstrap Pairs** (*Percentile*, *Basic*, dan *BCa*; B = 2.000) beserta uji sensitivitas **Jackknife**.
3. Mengevaluasi metode CI mana yang paling akurat mendekati target nominal 95% melalui **Simulasi Monte Carlo** (M = 1.000 pada galat Normal, t₃, dan Eksponensial miring) serta memetakan konvergensinya saat ukuran sampel diperbesar dari **n = 17 hingga n = 240**.

---

## Sumber Data & Ringkasan Variabel (BPS Sumsel 2025)

Data bersumber dari publikasi resmi Badan Pusat Statistik (BPS) Provinsi Sumatera Selatan tahun 2025 yang terdiri atas 2 berkas CSV mentah, lalu dibersihkan dan digabungkan secara terprogram di R menjadi 17 baris data utuh tanpa nilai kosong (0 NA).

| Variabel | Peran & Sumber Resmi BPS 2025 | Minimum | Maksimum | Rata-rata | Provinsi |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **IPM (Y)** | Respons · BRS No. 68/11/16/Th. XXVII | 70,55 (PALI) | 83,27 (Palembang) | 74,12 | 74,76 |
| **TPT (X₁)** | Prediktor 1 · BRS No. 67/11/16/Th. XXVII (Agt 2025) | 1,74% (Musi Rawas) | 6,81% (Palembang) | 3,43% | 3,69% |
| **Kemiskinan (X₂)** | Prediktor 2 · BRS No. 13/02/16/Th. XXVIII (Mar 2025) | 7,70% (Pagar Alam) | 15,25% (Muratara) | 10,46% | 10,15% |

---

## Metodologi & Arsitektur Komputasi di R

Seluruh analisis ditulis menggunakan **R dasar** melalui **8 fungsi mandiri (*user-defined functions*)** di dalam `codeR_3_RA.Rmd`, dengan paket `boot` semata-mata sebagai pembanding validasi silang:

- `baca_csv()` & `bersihkan_nama()` — Deteksi pemisah otomatis, konversi desimal koma, normalisasi nama wilayah, dan penggabungan 2 CSV BPS.
- `koef_ols()` & `vif_manual()` — Estimasi OLS berkecepatan tinggi melalui `.lm.fit()` serta perhitungan VIF mandiri tanpa paket eksternal.
- `boot_reg()` — Resampling **Bootstrap Pairs** sebanyak B = 2.000 replikasi (`SEED_UTAMA = 20261201`, 0 kegagalan matriks singular).
- `jack_accel()` & `ci_bootstrap()` — Uji sensitivitas *leave-one-out* Jackknife serta konstruksi CI 95% *Percentile*, *Basic*, dan *BCa*.
- `sim_coverage()` & `sim_coverage_n()` — Simulasi Monte Carlo pada n = 17 (M = 1.000 × B = 500) dan variasi ukuran sampel n = 17, 30, 60, 120, 240 (500 × B = 300).

---

## Hasil & Visualisasi Analisis

### 1. Eksplorasi Data & Korelasi Pearson
Korelasi **IPM–TPT bersifat positif kuat (r = +0,737)** karena pusat perkotaan seperti Palembang memiliki akses pendidikan tinggi sekaligus pasar kerja formal yang lebih selektif. Korelasi **IPM–Kemiskinan negatif lemah (r = −0,265)**, sedangkan korelasi antarprediktor **TPT–Kemiskinan nyaris nol (r = +0,023)** sehingga bebas multikolinearitas.



### 2. Hasil Regresi Linear Berganda (OLS) & Diagnostik Asumsi
Persamaan regresi terestimasi:

`Ŷ (IPM) = 72,6718 + 1,9643·TPT − 0,5042·Kemiskinan`  
*(R² = 62,30% · Adjusted R² = 56,91% · RSE = 2,321 · F(2, 14) = 11,57 · p = 0,001083)*

| Parameter | Koefisien (β̂) | SE OLS | t-hitung | p-value | Kesimpulan (α = 5%) |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Intersep (β₀)** | 72,6718 | 3,4224 | 21,234 | 4,77 × 10⁻¹² | Signifikan |
| **TPT (β₁)** | 1,9643 | 0,4336 | 4,530 | 0,00047 | Signifikan positif |
| **Kemiskinan (β₂)** | −0,5042 | 0,2930 | −1,721 | 0,10733 | Belum signifikan |

Asumsi normalitas residual (**Shapiro-Wilk W = 0,9322; p = 0,2366 > 0,05**) dan bebas multikolinearitas (**VIF = 1,001**) terpenuhi. Namun, diagnostik *Cook's Distance* (ambang 4/n = 0,235) mendeteksi dua pengamatan sangat berpengaruh: **Musi Rawas Utara (D = 0,981)** dan **Kota Palembang (D = 0,383; leverage h = 0,496)**.



### 3. Bootstrap Pairs (B = 2.000) & Uji Sensitivitas Jackknife
Pada sampel kecil n = 17, setiap daerah berpeluang **(16/17)¹⁷ = 35,71%** tidak terpilih dalam satu replikasi acak. Uji Jackknife membuktikan bahwa tanpa Kota Palembang koefisien TPT turun −0,42 (1,96 → 1,54), sedangkan tanpa Musi Rawas Utara koefisien kemiskinan naik +0,43 (−0,50 → −0,07). Dampaknya, **SE Bootstrap melebar +30,1% hingga +31,8%** dibanding OLS dan cocok dengan validasi paket `boot`, namun keempat metode CI tetap sepakat bahwa TPT signifikan positif dan Kemiskinan belum signifikan.

| Koefisien | SE OLS (lm) | SE Bootstrap Mandiri | SE Paket `boot` | Selisih SE |
| :--- | :---: | :---: | :---: | :---: |
| **Intersep (β₀)** | 3,4224 | 4,5084 | 4,5184 | +31,7% |
| **TPT (β₁)** | 0,4336 | 0,5641 | 0,5762 | +30,1% |
| **Kemiskinan (β₂)** | 0,2930 | 0,3863 | 0,3913 | +31,8% |



### 4. Simulasi Monte Carlo (n = 17) & Skalabilitas Sampel (n = 17 → 240)
Hasil simulasi membuktikan bahwa pada **n = 17**, **CI OLS berbasis distribusi t** tetap paling mendekati target nominal 95% di seluruh skenario galat, sedangkan ketiga metode Bootstrap mengalami *undercoverage* (90,9%–93,4%) akibat *narrowness bias* derajat bebas √(14/17) ≈ 0,9075 (Hesterberg, 2015). Saat ukuran sampel diperbesar menuju **n = 240**, lebar CI menyusut proporsional 1/√n (dari ~1,75 menjadi ~0,37) dan cakupan Bootstrap Basic membaik mendekati 94,1%–95,3%.

| Skenario Galat (Target 95%, n = 17) | OLS (lm) | Percentile | Basic | BCa |
| :--- | :---: | :---: | :---: | :---: |
| **Normal N(0, σ²)** | **95,2%** | 92,9% | 92,1% | 93,4% |
| **Ekor Berat t(df = 3)** | **94,6%** | 91,9% | 93,2% | 91,6% |
| **Miring Exp(1) − 1** | **94,5%** | 91,7% | 93,3% | 90,9% |





### 5. Poster Ringkasan Penelitian


---

## Kesimpulan & Saran Praktis

1. **Pengaruh Variabel:** Model menjelaskan 62,30% variasi IPM Sumsel 2025; TPT berpengaruh positif signifikan (β₁ = +1,9643; p = 0,00047), sedangkan kemiskinan berarah negatif (β₂ = −0,5042) namun belum signifikan pada n = 17.
2. **Keandalan Inferensi pada Sampel Kecil:** Pada n = 17, selang kepercayaan OLS (94,5%–95,2%) terbukti lebih akurat daripada Bootstrap Pairs (90,9%–93,4%).
3. **Saran Praktis:** Untuk regresi sampel kecil (n < 30) dengan asumsi klasik yang terpenuhi, tetap jadikan **OLS (distribusi t)** sebagai acuan utama yang dilengkapi uji pengaruh data (*Cook's Distance*), gunakan **Bootstrap & Jackknife** sebagai uji sensitivitas, atau perluas data menjadi regresi panel lintas tahun.

---

## Struktur Repositori

```text
Komputasi-Statistika-RA-3-2026/
├── README.md                                 # Dokumentasi lengkap proyek & visualisasi hasil
├── Laporan_3_RA.docx                         # Laporan lengkap Tugas Besar (Bab I–V & Daftar Pustaka)
├── PPT_3_RA.pptx                             # Slide presentasi kelompok (10 slide, tema retro-game)
├── Poster_3_RA.png                           # Poster ringkasan satu halaman
├── Video_3_RA.mp4                            # Video dokumentasi proses pengerjaan kelompok
├── codeR_3_RA.Rmd                            # Kode R Markdown mandiri (8 fungsi kustom, seed 20261201)
├── data_awal_sumsel_2025.csv                 # Data mentah IPM & TPT BPS Sumatera Selatan 2025
├── kemiskinan_sumsel_2025.csv                # Data mentah Persentase Penduduk Miskin BPS Sumsel 2025
└── output/                                   # Plot hasil komputasi R yang ditampilkan di README
    ├── 01_scatter_ipm_tpt_miskin.png         # Diagram pencar IPM vs TPT & Kemiskinan
    ├── 02_boxplot_variabel.png               # Boxplot sebaran & deteksi pencilan 3 variabel
    ├── 03_diagnostik_ols.png                 # Plot diagnostik 4 panel regresi OLS
    ├── 04_histogram_bootstrap.png            # Histogram distribusi 2.000 replikasi Bootstrap Pairs
    ├── 05_cakupan_monte_carlo_n17.png        # Barplot cakupan CI Monte Carlo pada n = 17
    └── 06_konvergensi_ukuran_sampel.png      # Kurva konvergensi cakupan CI (n = 17 s.d. 240)
```

---

## Cara Mereproduksi Analisis di RStudio

1. *Clone* atau unduh repositori ini, lalu pastikan `codeR_3_RA.Rmd`, `data_awal_sumsel_2025.csv`, dan `kemiskinan_sumsel_2025.csv` berada pada direktori kerja yang sama.
2. Buka `codeR_3_RA.Rmd` di **RStudio** (menggunakan R dasar + paket `boot` untuk validasi silang).
3. Klik **Knit** untuk menjalankan seluruh tahapan analisis dan mereproduksi seluruh angka serta plot secara persis menggunakan `SEED_UTAMA = 20261201`.
