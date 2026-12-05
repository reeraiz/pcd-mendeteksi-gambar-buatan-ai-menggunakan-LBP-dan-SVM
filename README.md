# Deteksi Citra Real vs AI-Generated pada CIFAKE dengan LBP + SVM

Eksperimen klasifikasi citra **REAL** (foto asli) dan **FAKE** (citra buatan AI) pada dataset **CIFAKE** menggunakan ekstraksi fitur **Local Binary Pattern (LBP)** dan klasifikator **Support Vector Machine (SVM)**. Eksperimen membandingkan empat skenario: SVM langsung pada piksel, lalu tiga konfigurasi LBP dengan parameter (P, R) yang berbeda.

---

## Isi Repositori

| Berkas | Keterangan |
|---|---|
| `eksperimen_CIFAKE.ipynb` | Notebook eksperimen lengkap: audit data, pembersihan, ekstraksi fitur, pelatihan, evaluasi, dan pembuatan gambar hasil |
| `README.md` | Deskripsi proyek, dataset, dan panduan menjalankan |

Folder `outputs/` dan `cache/` dibuat otomatis saat notebook dijalankan.

---

## Dataset

**CIFAKE: Real and AI-Generated Synthetic Images**
🔗 https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images

- Citra REAL berasal dari CIFAR-10, citra FAKE dibangkitkan dengan Stable Diffusion.
- Ukuran citra **32 × 32 piksel**, RGB, format JPEG.
- Struktur folder yang dibutuhkan notebook:

```
Cifake/
├── train/
│   ├── REAL/   (50.000 citra)
│   └── FAKE/   (50.000 citra)
└── test/
    ├── REAL/   (10.000 citra)
    └── FAKE/   (10.000 citra)
```

---

## Alur Eksperimen

1. **Konfigurasi**: seed 42, ukuran target 32 × 32, `C = 1.0`.
2. **Audit data**: pengecekan berkas rusak, resolusi, mode warna, orientasi EXIF, intensitas piksel, ketajaman (variansi Laplacian), duplikat isi (MD5), konflik label, dan kebocoran train–test.
3. **Pembersihan data** (1.336 dari 120.000 citra dibuang):
   - 378 duplikat lintas split (salinan di *training* dibuang)
   - 958 duplikat dalam split yang sama (disisakan satu)
   - Hasil akhir: **98.702** citra training dan **19.962** citra testing.
4. **Prapemrosesan**: konversi ke grayscale.
5. **Ekstraksi fitur** untuk empat skenario (lihat tabel di bawah).
6. **Pelatihan**: `StandardScaler` + `LinearSVC` (`C=1.0`) pada seluruh data training bersih.
7. **Evaluasi**: diuji sekali pada data testing bersih (accuracy, precision, recall, F1, confusion matrix).

### Skenario

| Skenario | Fitur | Dimensi |
|---|---|---|
| 1. SVM saja | Piksel grayscale (0–1) | 1.024 |
| 2. LBP (P=8, R=1) + SVM | Histogram LBP *uniform* | 10 |
| 3. LBP (P=16, R=2) + SVM | Histogram LBP *uniform* | 18 |
| 4. LBP (P=24, R=3) + SVM | Histogram LBP *uniform* | 26 |

---

## Hasil

| Skenario | Akurasi | Precision (macro) | Recall (macro) | F1 (macro) | Waktu latih |
|---|---|---|---|---|---|
| 1. SVM saja | 65,34% | 65,34% | 65,34% | 65,34% | 165,7 dtk |
| **2. LBP (8, 1) + SVM** | **70,61%** | **70,74%** | **70,61%** | **70,57%** | 0,1 dtk |
| 3. LBP (16, 2) + SVM | 69,63% | 69,93% | 69,62% | 69,51% | 0,2 dtk |
| 4. LBP (24, 3) + SVM | 68,68% | 68,88% | 68,67% | 68,58% | 0,2 dtk |

**Skenario terbaik:** LBP (P=8, R=1) + SVM, dengan akurasi testing 70,61%.

Pada skenario terbaik: recall REAL 74,52%, recall FAKE 66,69%, precision FAKE 72,28%, dengan 2.548 kesalahan REAL→FAKE dan 3.318 kesalahan FAKE→REAL.

Temuan lain dari audit: citra FAKE punya ketajaman lebih tinggi (median variansi Laplacian 3.595 vs 2.088) dan rerata intensitas piksel lebih rendah (109,2 vs 120,8) dibanding citra REAL.

---

## Panduan Eksperimen

### 1. Clone repositori

```bash
git clone https://github.com/reeraiz/pcd-mendeteksi-gambar-buatan-ai-menggunakan-LBP-dan-SVM
cd pcd-mendeteksi-gambar-buatan-ai-menggunakan-LBP-dan-SVM
```

### 2. Instal dependensi

Notebook diuji dengan Python 3.13, numpy 2.5.2, scikit-learn 1.9.0, scikit-image 0.26.0, dan Pillow 12.3.0.

```bash
pip install numpy pandas matplotlib pillow joblib tqdm scikit-image scikit-learn jupyter
```

### 3. Siapkan dataset

Unduh dari [Kaggle](https://www.kaggle.com/datasets/birdy654/cifake-real-and-ai-generated-synthetic-images), ekstrak, lalu arahkan notebook ke folder yang berisi `train/` dan `test/`:

**Linux / macOS**
```bash
export CIFAKE_DIR="/path/ke/Cifake"
```

**Windows (PowerShell)**
```powershell
$env:CIFAKE_DIR = "C:\path\ke\Cifake"
```

Atau ubah langsung variabel `DATA_DIR` di sel *Konfigurasi*.

### 4. Jalankan notebook

```bash
jupyter notebook eksperimen_CIFAKE.ipynb
```

Jalankan semua sel secara berurutan (*Run All*).

### Opsi tambahan

| Variabel | Fungsi |
|---|---|
| `CIFAKE_DIR` | Lokasi folder dataset |
| `SUBSET` | Jumlah citra per kelas untuk uji cepat (contoh `SUBSET=2000`); `0` berarti seluruh data |

---

## Keluaran

Semua hasil tersimpan di folder `outputs/`:

- `audit_summary.json`, `citra_dibuang.csv`, `ringkasan_pembersihan.csv`: hasil audit dan pembersihan
- `metrik_<skenario>.json`, `pred_<skenario>.csv`: metrik dan prediksi per citra
- `ringkasan_skenario.csv`, `tabel_metrik_lengkap.csv`: tabel perbandingan skenario
- `audit_kualitas.png`, `contoh_citra.png`, `histogram_lbp_skenario.png`: gambar audit dan fitur
- `cm_semua_skenario.png`, `perbandingan_akurasi.png`, `perbandingan_metrik.png`, `vektor_skenario.png`: gambar hasil

---
