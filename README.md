# Data Mining: Gabungin cuaca + kualitas udara → deteksi outlier → perbandingan model

Pipeline data mining untuk data cuaca harian (BMKG) dan kualitas udara, yang terdiri dari beberapa fase/segment. Setiap fase menjadi notebook terpisah:

1. `01_data_prep.ipynb` — upload/baca data, bersihkan, merge cuaca + kualitas udara, simpan `outputs/data_bersih.csv` dan `outputs/error_log.csv`.
2. `02_eda.ipynb` — ringkasan statistik, histogram + boxplot, line plot harian per wilayah, dan bukti transformasi `log1p` untuk kolom `RR`.
3. `03_deteksi_statistik.ipynb` — baseline deteksi outlier dengan IQR per wilayah (kolom `RR` dihitung pada skala `log1p`) dan Z-score per wilayah.
4. `04_deteksi_ml.ipynb` — siapkan fitur (`RR` via `log1p`), `StandardScaler`, lalu menjalankan 4 model: Isolation Forest, LOF, One-Class SVM, Elliptic Envelope.
5. `05_perbandingan.ipynb` — Jaccard agreement, vote (0-4), stabilitas seed, validasi parsial (cuaca vs `flood`, polutan vs ISPU), dan simpan semua hasil akhir.

## Struktur

```
Data mining/
├── .gitignore
├── README.md
├── LICENSE
├── requirements.txt
├── dataset/                  # data input (cuaca harian + kualitas udara)
├── outputs/                 # hasil pipeline (CSV)
├── 01_data_prep.ipynb
├── 02_eda.ipynb
├── 03_deteksi_statistik.ipynb
├── 04_deteksi_ml.ipynb
└── 05_perbandingan.ipynb
```

## Cara menjalankan

1. Install dependensi:

   ```bash
   pip install -r requirements.txt
   ```

2. Jalankan notebook fase per fase (urut):

   - Di Jupyter: buka `01_data_prep.ipynb`, lalu lanjut ke `02_eda.ipynb`, dst.
   - Dari terminal (PowerShell / bash):

     ```bash
     jupyter nbconvert --to notebook --execute 01_data_prep.ipynb
     jupyter nbconvert --to notebook --execute 02_eda.ipynb
     jupyter nbconvert --to notebook --execute 03_deteksi_statistik.ipynb
     jupyter nbconvert --to notebook --execute 04_deteksi_ml.ipynb
     jupyter nbconvert --to notebook --execute 05_perbandingan.ipynb
     ```

Notebook fase setelah `01` membaca data hasil fase 1 dari `outputs/data_bersih.csv`, jadi urutan penjalankan harus dituruti.

## Output (folder `outputs/`)

| File | Isi |
|---|---|
| `data_bersih.csv` | data gabungan hasil fase 1 (cuaca + kualitas udara, tahun 2016) |
| `error_log.csv` | log error saat pembersihan (nilai mustahil / swapped / dsb.) |
| `deteksi_statistik.csv` | ringkasan outlier: metode IQR dan Z-score per kolom |
| `deteksi_statistik_detail.csv` | detail outlier per wilayah + metode |
| `deteksi_ml.csv` | deteksi outlier multivariat (flag per model) + vote |
| `jaccard_model.csv` | Jaccard agreement antar model |
| `stabilitas_model.csv` | stabilitas model vs seed |
| `validasi_model.csv` | validasi parsial: cuaca vs `flood`, polutan vs ISPU |

## Catatan metodologi

- Threshold IQR (`Q1 - 1.5*IQR`, `Q3 + 1.5*IQR`) dan Z-score (`|z| > 3`) adalah konvensi, bukan kebenaran mutlak.
- Kolom `RR` dideteksi outlier pada skala `log1p` (sesuai bukti di notebook EDA), sedangkan kolom lain pada skala asli.
- Hasil merge hanya tahun **2016** karena data kualitas udara hanya tersedia untuk tahun 2016.
- Label `unhealthy` (ISPU) dihitung dari konsentrasi polutan, sehingga validasi "polutan vs ISPU" bersifat circular (bukan akurasi model yang sebenarnya).
