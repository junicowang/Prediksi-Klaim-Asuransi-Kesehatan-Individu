# Prediksi Klaim Asuransi Kesehatan Individu

Analisis faktor pendorong dan proyeksi klaim asuransi kesehatan individu sampai akhir 2026, berdasarkan studi kasus AXA Financial Indonesia di Data Science Competition ITB 2026.

## Project Overview

**Problem statement:** Klaim asuransi kesehatan individu disebut naik sekitar **25,5%** di Januari s.d. Juni 2025 dibanding periode yang sama tahun 2024. Kalau klaim terus naik, perusahaan terpaksa naikin premi, dan produknya jadi makin susah dijangkau nasabah. Projek ini mencari **faktor apa yang paling bikin klaim membengkak**, lalu **memproyeksikan arah klaim sampai akhir 2026** sebagai dasar seleksi risiko, program pencegahan, dan perencanaan premi.

**Dataset:** Data polis (4.096 polis, 6 kolom profil nasabah) dan data klaim (4.627 klaim, 13 kolom) yang mencakup jenis rawat, diagnosis (kode ICD), lokasi RS, tanggal rawat, dan nominal klaim, dengan periode Januari 2024 s.d. Juli 2025.

**Metrik evaluasi:** MAPE (metrik resmi kompetisi) buat model tren bulanan. Buat model faktor pendorong, metriknya disesuaikan sama bentuk datanya: R² buat severity, Poisson deviance buat jumlah klaim, dan Tweedie deviance buat nominal yang banyak nolnya.

**Pendekatan:** Pembersihan data dan pengecekan outlier, feature engineering, perbandingan minimal dua model di setiap pertanyaan dengan cross validation per polis, dan rolling origin cross validation buat model tren yang dibandingin sama baseline rata-rata 6 bulan terakhir.

**Hasil akhir:** Severity paling didorong **lama rawat, lokasi RS, jenis penyakit, dan rawat inap**, sedangkan frekuensi dan nominal per polis paling didorong **umur**. Model tren meraih skor MAPE **10,8** (baseline 11,5) dan memproyeksikan total klaim 2026 sekitar **Rp 155,3 miliar**.

## Kerangka Analisis

Klaim dipecah jadi tiga ukuran, ngikutin cara kerja aktuaria:

| Ukuran | Artinya | Pertanyaan yang dijawab |
|---|---|---|
| **Frequency** | Seberapa sering klaim terjadi | Siapa yang paling sering klaim? |
| **Severity** | Berapa rupiah rata-rata satu klaim | Apa yang bikin satu klaim mahal? |
| **Nominal** | Frequency dikali severity | Siapa yang total klaimnya paling besar? |

Pemisahan ini penting karena pendorongnya beda. Seberapa sering orang klaim lebih banyak ditentukan profil nasabah, sedangkan seberapa mahal satu klaim lebih ditentukan jenis penyakit dan perawatannya.

## Temuan Utama

**1. Biaya klaim sangat terkonsentrasi.**

| Segmen | Porsi jumlah klaim | Porsi total nominal |
|---|---|---|
| Rawat inap | 49% | 74% |
| RS Singapura | 22% | 50% |
| Kanker (ICD bab C) | 20% | 30% |
| Nasabah usia 60 tahun ke atas | 49% | 63% |

10% polis dengan total klaim terbesar nyumbang 57% total nominal.

**2. Pendorong tiap ukuran klaim beda.**
- **Severity:** lama rawat, lokasi RS, jenis penyakit, dan jenis rawat. Random Forest dengan feature engineering ngejelasin sekitar 47% variasi severity (R² 0,47, naik dari 0,13 tanpa feature engineering).
- **Frequency:** umur paling kuat. Nasabah 70 tahun ke atas rata-rata klaim 1,7 kali per polis, hampir 5 kali nasabah di bawah 40 tahun (0,35 kali).
- **Nominal per polis:** lagi-lagi umur, disusul plan code. Rata-rata total klaim per polis naik dari sekitar Rp 16 juta (di bawah 40 tahun) ke Rp 137 juta (70 tahun ke atas).

**3. Klaim bulanan stabil, dan 2026 diproyeksikan mirip tahun lalu.**

| Ukuran | Proyeksi 2026 | 12 bulan terakhir |
|---|---|---|
| Jumlah klaim per bulan | sekitar 238 | 238 |
| Rata-rata per klaim | Rp 54,5 juta | Rp 54,4 juta |
| Total klaim setahun | **Rp 155,3 miliar** | Rp 155,4 miliar |

Kisaran wajar total klaim setahun sekitar Rp 151 miliar s.d. Rp 172 miliar. Kalau kenaikan 25,5% di case beneran terjadi, ada tambahan sekitar Rp 40 miliar.

## Rekomendasi Bisnis

- **Sesuaikan premi per segmen, bukan naik rata**, karena biaya terkonsentrasi di nasabah usia lanjut, rawat inap, dan RS luar negeri.
- **Kelola biaya rawat di RS luar negeri** lewat kerja sama tarif, persetujuan sebelum rawat, atau co-payment. Nekan severity klaim RS Singapura 10% setara hemat sekitar Rp 7,8 miliar per tahun.
- **Program pencegahan dan deteksi dini buat usia 60 tahun ke atas**, terutama kanker dan penyakit jantung.
- **Manajemen kasus buat penyakit kronis berulang** kayak cuci darah, yang klaimnya kecil tapi sering dan bisa diprediksi.
- **Pantau frequency, severity, dan total tiap bulan** dengan satu definisi tanggal yang disepakati.

## Alur Notebook

| Bagian | Isi |
|---|---|
| 1. Memuat Data | Membaca data polis dan data klaim |
| 2. Data Pre-processing | Tipe data, data kosong, duplikat, outlier, dan klaim nol |
| 3. Menyusun Fitur | Umur, lama rawat, tenure, kelompok penyakit, bulan, domisili |
| 4. EDA & Insight | Histogram, tren bulanan, box plot, korelasi, dan ringkasan insight |
| 5. Faktor Pendorong Klaim | Model severity, frequency, dan nominal, permutation importance, dan uji pengaruh outlier |
| 6. Model Tren Bulanan | Rolling origin CV, perbandingan dengan baseline, ramalan, dan file submission |
| 7. Proyeksi 2026 | Ringkasan proyeksi, kisaran wajar, dan skenario dalam rupiah |
| 8. Kesimpulan dan Rekomendasi | Kesimpulan, rekomendasi, dan keterbatasan |

## Model yang Dipakai

| Pertanyaan | Model yang dibandingin | Validasi | Model terpilih |
|---|---|---|---|
| Severity | Ridge vs Random Forest | GroupKFold 5 lipatan per polis | Random Forest |
| Frequency | Baseline, Poisson GLM, Random Forest | KFold 5 lipatan | Poisson GLM |
| Nominal | Baseline, Tweedie GLM, Random Forest | KFold 5 lipatan | Tweedie GLM |
| Tren bulanan | Baseline, Linear Regression, Random Forest (dengan dan tanpa feature engineering) | Rolling origin, ramal 5 bulan | Random Forest (frequency) dan Linear Regression (severity) |

## Struktur Folder

```
├── Code_terbaru_itb.ipynb   # notebook utama
├── Data_Polis.csv           # data profil nasabah
├── Data_Klaim.csv           # data klaim
├── submission_kaggle.csv    # hasil ramalan Agustus s.d. Desember 2025 (dibuat oleh notebook)
└── README.md
```

## Cara Menjalankan

1. Install library yang dibutuhin:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn jupyter
   ```
2. Taruh `Data_Polis.csv` dan `Data_Klaim.csv` di folder yang sama dengan notebook.
3. Buka notebook, lalu jalankan **Restart & Run All**.

Semua hasil bisa direproduksi karena seed acaknya tetap (42), dan Random Forest di model tren dijalanin di satu thread supaya ramalan berantainya selalu sama.

## Keterbatasan

- Data cuma 19 bulan, jadi pola musiman tahunan belum bisa dipastiin dan model tren cuma sedikit lebih bagus dari baseline.
- Kenaikan 25,5% di case tidak dimodelkan langsung, dan dipakai sebagai skenario tekanan.
- Model severity sifatnya menjelaskan, bukan meramal, karena lama rawat dan lokasi RS baru ketahuan setelah klaim terjadi.
- Data tidak punya tanggal berakhir polis, jadi semua polis dianggap aktif sepanjang periode data.
- Pola segmen belum tentu hubungan sebab akibat.

## Tools

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter Notebook
