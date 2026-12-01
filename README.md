# Regresi Linear Berganda dengan Pendekatan Resampling Bootstrap Pairs dan Simulasi Monte Carlo pada Indeks Pembangunan Manusia (IPM) 17 Kabupaten/Kota di Provinsi Sumatera Selatan Tahun 2025

**Tugas Besar Mata Kuliah Komputasi Statistik — Kelompok 3 · Kelas RA**  
Program Studi Sains Data, Fakultas Sains, Institut Teknologi Sumatera (ITERA), 2026.

## Anggota Kelompok 3 (Kelas RA)
| Nama | NIM |
| :--- | :--- |
| Jeremia Halim | 124450101 |
| Felisya Nabila Putri Nugroho | 124450104 |
| Hazel Mahesa Handhaka | 124450114 |
| Jacinda Kesya Alvara | 124450023 |

## Ringkasan Penelitian
Penelitian ini menganalisis pengaruh **Tingkat Pengangguran Terbuka (TPT)** dan **persentase penduduk miskin** terhadap **Indeks Pembangunan Manusia (IPM)** pada **17 kabupaten/kota di Provinsi Sumatera Selatan tahun 2025** berdasarkan publikasi resmi BPS. Selain pemodelan regresi linear berganda (*Ordinary Least Squares* / OLS), studi ini membandingkan keandalan *Standard Error* dan selang kepercayaan (CI) 95% antara **OLS ($t$-Student)** dan **Resampling Bootstrap Pairs** (*Percentile*, *Basic*, dan *BCa*; $B = 2.000$) dengan uji sensitivitas **Jackknife** serta **Simulasi Monte Carlo** ($M = 1.000$ pada galat Normal, $t_3$, dan Eksponensial miring; variasi ukuran sampel $n = 17 \rightarrow 240$).

## Temuan Utama
- **Model Regresi OLS:** $\widehat{\text{IPM}} = 72{,}6718 + 1{,}9643\,\text{TPT} - 0{,}5042\,\text{Kemiskinan}$ ($R^2 = 62{,}30\%$, $\text{Adj. } R^2 = 56{,}91\%$, $F = 11{,}57$, $p = 0{,}0011$). TPT berpengaruh positif signifikan ($p = 0{,}00047$), sedangkan kemiskinan berarah negatif namun belum signifikan ($p = 0{,}1073$).
- **Diagnostik & Bootstrap Pairs:** Asumsi normalitas residual (Shapiro-Wilk $p = 0{,}2366$) dan bebas multikolinearitas ($\text{VIF} = 1{,}001$) terpenuhi, namun terdapat 2 daerah berpengaruh tinggi yang melampaui ambang *Cook's Distance* $4/n = 0{,}235$, yaitu **Musi Rawas Utara** ($D = 0{,}981$) dan **Kota Palembang** ($D = 0{,}383$). Hal ini membuat SE Bootstrap melebar $+30{,}1\%$ hingga $+31{,}8\%$ dibanding OLS.
- **Simulasi Monte Carlo ($n = 17$ vs $n = 240$):** Pada sampel kecil $n = 17$, CI OLS paling konsisten mendekati target nominal $95\%$ ($94{,}5\%$–$95{,}2\%$), sedangkan seluruh CI Bootstrap mengalami *undercoverage* ($90{,}9\%$–$93{,}4\%$) akibat *narrowness bias* derajat bebas $\sqrt{14/17} \approx 0{,}9075$. Cakupan Bootstrap baru membaik mendekati $95\%$ saat ukuran sampel diperbesar menuju $n = 240$.

| Skenario Galat (Target 95%, $n = 17$) | OLS ($lm$) | Percentile | Basic | BCa |
| :--- | :---: | :---: | :---: | :---: |
| Normal $N(0, \sigma^2)$ | **95,2%** | 92,9% | 92,1% | 93,4% |
| Ekor Berat $t(\text{df} = 3)$ | **94,6%** | 91,9% | 93,2% | 91,6% |
| Miring $\text{Exp}(1) - 1$ | **94,5%** | 91,7% | 93,3% | 90,9% |

## Isi Repository
- `Laporan_3_RA.docx` — Laporan lengkap Tugas Besar (Bab I–V & Daftar Pustaka)
- `codeR_3_RA.Rmd` — Kode R Markdown mandiri (8 fungsi kustom, `SEED_UTAMA = 20261201`)
- `data_awal_sumsel_2025.csv` & `kemiskinan_sumsel_2025.csv` — Dataset mentah BPS Sumsel 2025
- `PPT_3_RA.pptx` — Slide presentasi (10 slide)
- `Poster_3_RA` — Poster ringkasan penelitian *(sesuaikan nama file jika berbeda)*
- `Video_3_RA.mp4` — Video dokumentasi proses pengerjaan kelompok

## Reproduktibilitas Kode R
1. Pastikan `codeR_3_RA.Rmd`, `data_awal_sumsel_2025.csv`, dan `kemiskinan_sumsel_2025.csv` berada dalam satu folder yang sama.
2. Buka `codeR_3_RA.Rmd` di **RStudio** (paket yang digunakan: R dasar + `boot` untuk verifikasi silang).
3. Klik **Knit** untuk menjalankan seluruh analisis, menghasilkan plot, dan mereproduksi angka persis sama menggunakan `SEED_UTAMA = 20261201`.
