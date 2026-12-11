# Deteksi Anomali Kualitas Udara Jakarta 2016

**Isolation Forest dan Local Outlier Factor pada lima subindeks ISPU**

Repositori ini berisi pipeline Data Mining untuk mengidentifikasi kandidat anomali kualitas udara di Jakarta selama tahun 2016. Pendekatan yang digunakan adalah **unsupervised outlier detection** dengan dua algoritma:

- **Isolation Forest** — mendeteksi pengamatan yang relatif mudah diisolasi dari pola umum.
- **Local Outlier Factor (LOF)** — mendeteksi pengamatan yang kepadatan lokalnya lebih rendah dibandingkan tetangganya.

Karena tidak tersedia label outlier independen, evaluasi tidak memakai accuracy, precision, recall, atau F1 sebagai ukuran ketepatan. Evaluasi memakai **Jaccard Similarity**, **Spearman Rank Correlation**, perbandingan dengan baseline IQR/Z-Score, dan **Sensitivity Analysis**.

Laporan lengkap tersedia di [`docs/LAPORAN.docx`](docs/LAPORAN.docx).

---

## Ringkasan hasil

| Metrik | Nilai |
|---|---:|
| Observasi konfigurasi B (5 subindeks ISPU) | 962 |
| Observasi konfigurasi E (5 subindeks + meteorologi) | 699 |
| Kandidat Isolation Forest (B utama) | 49 dari 962 (5,09%) |
| Kandidat LOF (B utama) | 49 dari 962 (5,09%) |
| Kandidat yang ditemukan kedua algoritma | 16 |
| Kandidat unik | 82 dari 962 (8,52%) |
| Jaccard Similarity IF vs LOF | 0,1951 |
| Spearman Rank Correlation IF vs LOF | 0,5596 |
| Kandidat IF yang bertahan saat fitur meteorologi ditambahkan | 13 dari 35 |
| Kandidat LOF yang bertahan saat fitur meteorologi ditambahkan | 14 dari 35 |

Jaccard yang rendah menunjukkan bahwa kedua algoritma **tidak selalu menandai pengamatan yang sama**. Spearman yang positif sedang menunjukkan bahwa peringkat skor keduanya masih memiliki kecenderungan serupa. Kedua algoritma memberi perspektif yang saling melengkapi, bukan satu model yang menggantikan model lain.

---

## Latar belakang dan tujuan

Pencemaran udara di Jakarta dipengaruhi oleh aktivitas transportasi, industri, dan kondisi meteorologi. Pemantauan berbasis nilai maksimum atau kategori ISPU belum tentu dapat mengenali kombinasi subindeks yang tidak biasa. Suatu pengamatan dapat berkategori Baik atau Sedang, tetapi memiliki profil subindeks yang berbeda dari sebagian besar pengamatan.

Tujuan penelitian:

1. Mengintegrasikan dataset kualitas udara dan meteorologi yang berbeda struktur, cakupan, dan kelengkapan.
2. Mengidentifikasi kandidat anomali kualitas udara dari lima subindeks ISPU dengan Isolation Forest dan LOF.
3. Menganalisis perbedaan karakteristik dan tingkat kesepakatan hasil kedua algoritma.
4. Menelaah kondisi meteorologi yang menyertai kandidat anomali dan menguji penambahan fitur meteorologi.
5. Menguji kestabilan hasil terhadap perubahan parameter dan keputusan preprocessing.

Penelitian bersifat eksploratif. Hasilnya **tidak** dipakai untuk membuktikan hubungan sebab-akibat antara cuaca dan anomali kualitas udara, dan belum ditujukan sebagai sistem peringatan dini operasional.

---

## Dataset

| Karakteristik | Dataset kualitas udara | Dataset meteorologi |
|---|---|---|
| Nama file | `data kualitas udara(AutoRecovered).csv` | `data cuaca harian(AutoRecovered).csv` |
| Jumlah observasi awal | 1.830 | 6.308 |
| Jumlah atribut awal | 11 | 15 |
| Periode data | 2016 | 2016–2020 |
| Jumlah stasiun | 5 | 4 |
| Frekuensi | Harian | Harian |
| Kegunaan | Deteksi anomali | Konteks interpretasi dan fitur pembanding |

### Cakupan wilayah

| Wilayah | Stasiun ISPU | Stasiun meteorologi | Perkiraan jarak | Peran |
|---|---|---|---|---|
| Jakarta Pusat | DKI1 Bundaran HI | Kemayoran (96745) | 4,95 km | Analisis utama |
| Jakarta Utara | DKI2 Kelapa Gading | Tanjung Priok (96741) | 6,19 km | Analisis utama |
| Jakarta Timur | DKI4 Lubang Buaya | Halim Perdana Kusuma (96747) | 3,08 km | Analisis utama |
| Jakarta Selatan | DKI3 Jagakarsa | Klimatologi Banten (96733) | 12,71 km | Sensitivitas geografis |
| Jakarta Barat | DKI5 Kebon Jeruk | Tidak tersedia | — | Tidak dipakai |

Dataset utama memakai **tiga pasangan stasiun** (Jakarta Pusat, Jakarta Utara, Jakarta Timur) dengan **1.050 observasi**. Jakarta Selatan hanya dipakai pada skenario sensitivitas.

### Atribut utama

Lima atribut pencemar diperlakukan sebagai **subindeks ISPU**, bukan konsentrasi fisik:

`pm10`, `so2`, `co`, `o3`, `no2`.

Atribut meteorologi yang dipakai pada konfigurasi pembanding:

`RR` (curah hujan), `Tavg` (suhu rata-rata), `RH_avg` (kelembapan rata-rata).

Atribut `max`, `critical`, `categori`, `ispu_max`, `unhealthy`, dan `flood` hanya dipakai untuk interpretasi/validasi, **bukan fitur model** dan **bukan ground truth independen**.

---

## Alur analisis

Pipeline mengikuti tahapan Knowledge Discovery in Databases (KDD):

```text
Data understanding
    ↓
Data cleaning (tanggal, skala, nilai mustahil)
    ↓
Data integration (inner join tanggal + wilayah)
    ↓
Missing value handling (complete-case)
    ↓
Feature selection (konfigurasi B dan E)
    ↓
Transformation (log1p untuk RR)
    ↓
Feature scaling (StandardScaler untuk LOF)
    ↓
Outlier detection (Isolation Forest, LOF)
    ↓
Evaluation + sensitivity analysis
    ↓
Interpretation
```

### 1. Perbaikan tanggal

Tanggal kualitas udara tidak konsisten: sebagian `dd/mm/yyyy`, sebagian `mm/dd/yyyy`, dan ada bulan yang salah label. Tanggal direkonstruksi per `stasiun` + `periode_data`, lalu hari diurutkan dengan pembungkusan akhir bulan.

Hasil: **179 tanggal** berubah dari pembacaan awal. Seluruh tanggal menjadi konsisten dengan periode pengamatan dan tidak ada duplikasi `tanggal + stasiun`.

### 2. Pembersihan meteorologi

- Sembilan kolom numerik dibagi 10 (satuan kerja BMKG).
- Ditemukan **30 observasi Halim April 2016** dengan `Tn` dan `Tx` tertukar; nilai ditukar kembali. Satu pertukaran lain di luar blok tersebut juga terdeteksi.
- **2 nilai mustahil** diubah menjadi `NaN`: `Tavg = 141,6 °C` dan `RH_avg = 432%`.
- **27 konflik suhu** (`Tn > Tavg` atau `Tavg > Tx`) masih tersisa dan dipertahankan sebagai bahan sensitivitas.
- **31 observasi angin Halim Mei 2016** ditandai, tetapi tidak dikoreksi karena belum ada bukti yang cukup.
- `RR` yang kosong **tidak diisi nol** dan **tidak diimputasi** pada analisis utama.

### 3. Integrasi dan missing values

Integrasi memakai `inner join` pada `tanggal + region_name` dengan validasi `one_to_one`:

| Wilayah | Observasi terintegrasi |
|---|---:|
| Jakarta Pusat | 366 |
| Jakarta Utara | 349 |
| Jakarta Timur | 335 |
| **Total utama** | **1.050** |
| Jakarta Selatan (sensitivitas) | 235 |
| **Total empat pasangan** | **1.285** |

Missing values pada fitur utama (1.050 observasi):

| Atribut | Valid | Missing | Persentase |
|---|---:|---:|---:|
| PM10 | 1.034 | 16 | 1,52% |
| SO₂ | 1.026 | 24 | 2,29% |
| CO | 1.019 | 31 | 2,95% |
| O₃ | 993 | 57 | 5,43% |
| NO₂ | 1.027 | 23 | 2,19% |
| RR | 775 | 275 | 26,19% |
| Tavg | 1.039 | 11 | 1,05% |
| RH_avg | 1.040 | 10 | 0,95% |

Analisis utama memakai **complete-case selection**: hanya baris yang lengkap pada fitur yang dibutuhkan. Baris dengan `NaN` tidak dihapus permanen dari dataset dasar; hanya tidak dimasukkan ke matriks input model.

---

## Konfigurasi fitur

| Konfigurasi | Fitur kualitas udara | Fitur meteorologi | Jumlah fitur | Observasi lengkap | Retensi |
|---|---|---|---:|---:|---:|
| A | PM10, O₃, NO₂ | — | 3 | 977 | 93,05% |
| **B** | **PM10, SO₂, CO, O₃, NO₂** | **—** | **5** | **962** | **91,62%** |
| C | PM10, O₃, NO₂ | Tavg, RH_avg | 5 | 966 | 92,00% |
| D | PM10, O₃, NO₂ | RR, Tavg, RH_avg | 6 | 712 | 67,81% |
| **E** | **PM10, SO₂, CO, O₃, NO₂** | **RR_log, Tavg, RH_avg** | **8** | **699** | **66,57%** |

- **B utama** memakai 962 observasi untuk memanfaatkan sebanyak mungkin pengamatan kualitas udara yang lengkap.
- **E** menambahkan meteorologi dan hanya menyisakan 699 observasi lengkap.
- Perbandingan B vs E memakai **common sample 699 observasi** yang identik, agar perubahan hasil tidak tercampur dengan perbedaan keanggotaan sampel.

`RR_log = ln(1 + RR)`. Transformasi ini menurunkan skewness `RR` dari 2,853 menjadi 0,610 pada 699 observasi common sample. Nilai `RR` asli tetap dipakai untuk interpretasi.

---

## Model dan parameter

| Algoritma | Parameter | Nilai |
|---|---|---|
| Isolation Forest | `n_estimators` | 200 |
| Isolation Forest | `contamination` | 0,05 |
| Isolation Forest | `random_state` | 42 |
| Isolation Forest | `max_samples` | `auto` |
| Isolation Forest | Scaling | Tidak ada |
| LOF | `n_neighbors` | 20 |
| LOF | `contamination` | 0,05 |
| LOF | `metric` | `euclidean` |
| LOF | `novelty` | `False` |
| LOF | Scaling | `StandardScaler` |

`contamination = 0,05` adalah proporsi acuan kandidat, bukan klaim bahwa tepat 5% data adalah anomali.

Isolation Forest tidak memakai scaling karena mekanismenya tidak bergantung langsung pada jarak. LOF memakai `StandardScaler` karena berbasis jarak; tanpa scaling, O₃ menyumbang sekitar 65,04% variasi jarak global, sedangkan NO₂ hanya 2,83%. Setelah standardisasi, kontribusi kelima fitur menjadi seimbang.

---

## Hasil deteksi

### Konfigurasi B utama (962 observasi)

| Algoritma | Kandidat | Skor minimum | Skor median | Skor maksimum | Ambang |
|---|---:|---:|---:|---:|---:|
| Isolation Forest | 49 | 0,379932 | 0,436747 | 0,666007 | 0,544387 |
| LOF | 49 | 0,945916 | 1,064183 | 2,459787 | 1,402347 |

**Irisan kandidat:**

| Kelompok | Jumlah |
|---|---:|
| Hanya Isolation Forest | 33 |
| Hanya LOF | 33 |
| Keduanya | 16 |
| **Kandidat unik** | **82 (8,52%)** |

### Lima kandidat teratas Isolation Forest

| Tanggal | Wilayah | Skor | PM10 | SO₂ | CO | O₃ | NO₂ | Kategori ISPU |
|---|---|---|---:|---:|---:|---:|---:|---|
| 06/11/2016 | Jakarta Utara | 0,6660 | 103 | 33 | 40 | 137 | 21 | Tidak Sehat |
| 05/10/2016 | Jakarta Utara | 0,6516 | 59 | 24 | 45 | 203 | 22 | Sangat Tidak Sehat |
| 07/11/2016 | Jakarta Utara | 0,6502 | 78 | 49 | 30 | 128 | 22 | Tidak Sehat |
| 31/08/2016 | Jakarta Utara | 0,6213 | 73 | 14 | 52 | 42 | 26 | Sedang |
| 22/10/2016 | Jakarta Utara | 0,6206 | 79 | 24 | 50 | 63 | 26 | Sedang |

### Lima kandidat teratas LOF

| Tanggal | Wilayah | Skor | PM10 | SO₂ | CO | O₃ | NO₂ | Kategori ISPU |
|---|---|---|---:|---:|---:|---:|---:|---|
| 14/10/2016 | Jakarta Timur | 2,4598 | 67 | 24 | 74 | 20 | 12 | Sedang |
| 01/01/2016 | Jakarta Pusat | 2,1472 | 59 | 19 | 27 | 31 | 1 | Sedang |
| 09/02/2016 | Jakarta Pusat | 1,9948 | 20 | 41 | 13 | 53 | 2 | Sedang |
| 11/07/2016 | Jakarta Timur | 1,9943 | 7 | 19 | 37 | 33 | 9 | Baik |
| 17/01/2016 | Jakarta Pusat | 1,9059 | 58 | 42 | 19 | 149 | 4 | Tidak Sehat |

Kandidat LOF pada 11/07/2016 berkategori **Baik** dengan PM10 = 7. Ini menunjukkan bahwa anomali adalah **profil yang tidak biasa**, bukan semata-mata nilai pencemar yang tinggi.

### Karakteristik kandidat

| Kelompok | Observasi | PM10 | SO₂ | CO | O₃ | NO₂ |
|---|---:|---:|---:|---:|---:|---:|
| Isolation Forest Only | 33 | 70 | 18 | 32 | 80 | 18 |
| LOF Only | 33 | 55 | 32 | 27 | 39 | 5 |
| Both | 16 | 70,5 | 30 | 33 | 61 | 13 |
| Neither | 880 | 55 | 24 | 25 | 43 | 9 |

- Isolation Forest lebih banyak menandai **Jakarta Utara**: 29 dari 339 (8,55%).
- LOF lebih banyak menandai **Jakarta Pusat**: 23 dari 335 (6,87%).
- Kandidat Isolation Forest Only punya median O₃ dan NO₂ lebih tinggi.
- Kandidat LOF Only punya median SO₂ lebih tinggi.
- Terdapat 38 pengamatan Tidak Sehat yang **tidak** ditandai kedua algoritma. Status anomali dan tingkat keparahan kualitas udara adalah dua hal berbeda.

### Penambahan fitur meteorologi (common sample 699)

| Algoritma | Kandidat B | Kandidat E | Bertahan | Hanya B | Hanya E | Jaccard |
|---|---:|---:|---:|---:|---:|---:|
| Isolation Forest | 35 | 35 | 13 | 22 | 22 | 0,2281 |
| LOF | 35 | 35 | 14 | 21 | 21 | 0,2500 |

Penambahan meteorologi tidak mengubah jumlah kandidat (karena `contamination` dan jumlah observasi sama), tetapi mengubah **identitas** pengamatan yang terdeteksi. Kandidat yang hanya muncul pada konfigurasi E tidak otomatis merupakan anomali kualitas udara; bisa jadi anomali profil gabungan kualitas udara dan cuaca.

---

## Evaluasi

### Kesamaan antarmodel

| Metrik | Nilai |
|---|---:|
| Jaccard Similarity | 0,1951 |
| Spearman Rank Correlation | 0,5596 |

Jaccard rendah berarti himpunan kandidat berbeda. Spearman sedang berarti peringkat skor masih berkorelasi positif. Perbedaan ini berkaitan dengan mekanisme deteksi: Isolation Forest berbasis isolasi, LOF berbasis kepadatan lokal.

### Perbandingan dengan baseline statistik (962 observasi)

| Perbandingan | Kandidat Model | Kandidat Baseline | Kandidat Sama | Jaccard |
|---|---:|---:|---:|---:|
| IF vs IQR | 49 | 134 | 38 | 0,2621 |
| LOF vs IQR | 49 | 134 | 36 | 0,2449 |
| IF vs Z-Score | 49 | 36 | 20 | 0,3077 |
| LOF vs Z-Score | 49 | 36 | 14 | 0,1972 |

IQR dan Z-Score memeriksa satu subindeks pada satu waktu. Isolation Forest dan LOF mempertimbangkan kombinasi seluruh fitur. Baseline tidak dipakai sebagai ground truth.

### Baseline statistik pada 1.050 observasi

| Metode | Penandaan fitur | Observasi unik |
|---|---:|---:|
| IQR | 178 | 161 |
| Z-Score | 41 | 38 |
| Gabungan | 219 | 163 |

Irisan IQR dan Z-Score: 36 observasi; hanya IQR: 125; hanya Z-Score: 2.

---

## Analisis sensitivitas

### Parameter model

| Algoritma | Parameter | Variasi | Jaccard terhadap dasar |
|---|---|---|---:|
| Isolation Forest | `random_state` | 7, 42, 99, 123, 2024 | 0,6897–0,7818 |
| LOF | `n_neighbors` | 10, 20, 30, 40 | 0,4848–0,6610 |

`contamination` 2%, 5%, dan 10% menghasilkan masing-masing **20, 49, dan 97** kandidat pada kedua algoritma. Perubahan ini menggeser ambang dan jumlah kandidat, tetapi tidak mengubah peringkat skor.

Isolation Forest relatif stabil: **33 pengamatan** konsisten terdeteksi pada kelima variasi `random_state`. LOF lebih sensitif terhadap jumlah tetangga; Jaccard terendah 0,4848.

### Preprocessing

| Skenario | Isolation Forest | LOF |
|---|---:|---:|
| Pengecualian tanggal tidak pasti | 0,8039 | 0,8077 |
| Pengecualian konflik suhu rata-rata | 0,8333 | 0,8286 |
| Penggunaan empat pasangan stasiun | 0,7414 | 0,7368 |
| Curah hujan tanpa `log1p` | 0,6667 | 0,5556 |
| `RobustScaler` untuk LOF | — | 0,8421 |
| Interpolasi terbatas konfigurasi B | 0,8148 | 0,9216 |
| Interpolasi terbatas konfigurasi E | 0,7500 | 0,9444 |

Skenario yang paling mengubah hasil adalah **curah hujan tanpa transformasi `log1p`**. Ini menunjukkan bahwa representasi atribut curah hujan memengaruhi deteksi pada konfigurasi gabungan.

---

## Interpretasi yang aman

Yang **dapat** disimpulkan:

- Kedua algoritma menemukan kandidat anomali yang sebagian besar berbeda, sehingga saling melengkapi.
- Anomali kualitas udara tidak identik dengan kualitas udara buruk; kategori Baik/Sedang juga dapat menjadi kandidat.
- Penambahan meteorologi mengubah identitas kandidat, tetapi tidak membuktikan hubungan sebab-akibat.
- Hasil cukup sensitif terhadap parameter dan preprocessing, terutama pada LOF dan representasi `RR`.

Yang **tidak boleh** diklaim:

- "Isolation Forest adalah model terbaik berdasarkan accuracy." Tidak ada ground truth dan accuracy tidak dihitung.
- "Anomali disebabkan oleh cuaca." Analisis meteorologi bersifat eksploratif.
- "Kandidat adalah outlier yang sudah terverifikasi." Kandidat masih memerlukan validasi ahli/data lapangan.
- "Model siap dipakai sebagai sistem peringatan dini." Belum.

---

## Keterbatasan

1. Tidak ada ground truth outlier independen, sehingga akurasi tidak dapat diukur langsung.
2. Data meteorologi tidak lengkap, terutama `RR` (26,19% missing), sehingga konfigurasi E hanya mempertahankan 699 observasi.
3. Cakupan terbatas pada tiga pasangan stasiun di Jakarta tahun 2016; hasil belum dapat digeneralisasi.
4. Koreksi tanggal dan skala meteorologi didasarkan pada konsistensi internal dan kewajaran nilai, belum sepenuhnya terverifikasi ke sumber asli.
5. `contamination = 5%` adalah konfigurasi dasar, bukan estimasi proporsi anomali sebenarnya.
6. Analisis meteorologi tidak menjelaskan sebab-akibat.

---

## Struktur repositori

```text
.
├── data/
│   ├── raw/
│   │   ├── data kualitas udara(AutoRecovered).csv
│   │   └── data cuaca harian(AutoRecovered).csv
│   └── processed/
│       ├── data_integrated_4wilayah.csv     # 1.285 observasi
│       ├── data_main_3wilayah.csv           # 1.050 observasi utama
│       ├── audit_tanggal.csv
│       ├── audit_pembersihan.csv
│       └── ringkasan_pembersihan.csv
├── notebooks/
│   ├── 01_preprocessing.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_deteksi_statistik.ipynb
│   ├── 04_deteksi_ml.ipynb
│   └── 05_evaluasi_dan_sensitivitas.ipynb
├── outputs/
│   ├── tables/       # tabel hasil (.csv)
│   └── figures/      # gambar hasil (.png)
├── docs/
│   └── LAPORAN.docx  # laporan lengkap
├── README.md
├── requirements.txt
└── LICENSE
```

---

## Cara menjalankan

### Lokal

```bash
git clone https://github.com/silitnop/deteksi-anomali-kualitas-udara-jakarta.git
cd deteksi-anomali-kualitas-udara-jakarta

python -m venv .venv
# Windows
.venv\Scripts\activate
# Linux/macOS
source .venv/bin/activate

pip install -r requirements.txt
jupyter lab
```

Jalankan notebook berurutan:

1. `notebooks/01_preprocessing.ipynb` — membersihkan data, membuat dataset utama, menyimpan audit.
2. `notebooks/02_eda.ipynb` — statistik deskriptif, distribusi, temporal, kategori, korelasi.
3. `notebooks/03_deteksi_statistik.ipynb` — baseline IQR dan Z-Score.
4. `notebooks/04_deteksi_ml.ipynb` — Isolation Forest, LOF, perbandingan B vs E.
5. `notebooks/05_evaluasi_dan_sensitivitas.ipynb` — Jaccard, Spearman, baseline, sensitivitas.

Notebook mencari root repositori secara otomatis, sehingga dapat dijalankan dari root maupun dari folder `notebooks/`.

### Google Colab

```python
!git clone https://github.com/silitnop/deteksi-anomali-kualitas-udara-jakarta.git
%cd deteksi-anomali-kualitas-udara-jakarta
!pip install -r requirements.txt
```

Setelah itu buka notebook dari panel Files. Dataset mentah sudah tersedia di `data/raw/`, jadi tidak perlu upload ulang.

---

## Keluaran utama

Semua tabel disimpan di `outputs/tables/` dan gambar di `outputs/figures/`. Beberapa file penting:

| File | Isi |
|---|---|
| `data/processed/data_main_3wilayah.csv` | Dataset utama 1.050 observasi |
| `data/processed/audit_tanggal.csv` | 179 tanggal yang direkonstruksi |
| `data/processed/audit_pembersihan.csv` | Audit pertukaran suhu, nilai mustahil, dan blok angin |
| `outputs/tables/model_b_main_kandidat.csv` | Skor dan flag IF/LOF pada 962 observasi |
| `outputs/tables/model_b_top5_if.csv` | Lima kandidat teratas Isolation Forest |
| `outputs/tables/model_b_top5_lof.csv` | Lima kandidat teratas LOF |
| `outputs/tables/model_perbandingan_b_e.csv` | Perbandingan konfigurasi B vs E |
| `outputs/tables/perbandingan_baseline_statistik.csv` | Perbandingan dengan IQR/Z-Score |
| `outputs/tables/sensitivitas_parameter.csv` | Sensitivitas parameter |
| `outputs/tables/sensitivitas_preprocessing.csv` | Sensitivitas preprocessing |

---

## Lisensi

MIT License. Lihat [`LICENSE`](LICENSE).

---

## Referensi utama

- Breunig, M. M., Kriegel, H.-P., Ng, R. T., & Sander, J. (2000). *LOF: Identifying density-based local outliers*.
- Liu, F. T., Ting, K. M., & Zhou, Z.-H. (2008). *Isolation Forest*.
- Jaccard, P. (1912). *The distribution of the flora in the alpine zone*.
- Spearman, C. (1904). *The proof and measurement of association between two things*.
- Laporan penelitian: [`docs/LAPORAN.docx`](docs/LAPORAN.docx).
