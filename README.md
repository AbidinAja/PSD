# Deteksi Real-Time Audio Berisik Menggunakan KNN Teroptimasi (Segmentasi 4 Detik & Hop 1.0 Detik / Overlap 75%)

Sistem klasifikasi audio digital dan pemantauan kebisingan lingkungan cerdas berbasis model **Tuned K-Nearest Neighbors (KNN)** dengan **Segmentasi Jendela Geser 4 Detik (Hop 1.0 Detik / Overlap 75%)**, **Pembersihan Jeda Hening (*Silence Trimming*)**, dan **Pemangkasan Fitur (*Feature Pruning 13 Fitur*)**. Proyek ini membagi sinyal rekaman audio ke dalam bingkai waktu 4.0 detik per segmen dengan pergeseran 1.0 detik, menghasilkan total **5.286 baris segmen fitur audio nyata** ([audio_features_4s.csv](audio_features_4s.csv)) dengan **Akurasi Uji mencapai 97.83%** dan **5-Fold Cross Validation 97.43%** (Precision Berisik **98.22%**).

---

## 📌 Ringkasan Konfigurasi Proyek

| Parameter | Spesifikasi | Keterangan Khusus |
|---|---|---|
| **Algoritma Model** | K-Nearest Neighbors (Tuned KNN) | Bobot Jarak (*Distance-Weighted*) |
| **Jumlah Tetangga ($K$)** | 4 Neighbors | Menghilangkan potensi *tie* pada klasifikasi biner |
| **Metrik Jarak** | Minkowski ($p=1$ / Manhattan) | Metrik $L_1$ norm tahan terhadap outlier spektral |
| **Bobot Tetangga** | Inverse Distance ($w = 1/d$) | Sampel terdekat memiliki pengaruh lebih dominan |
| **Metode Normalisasi** | `RobustScaler` | Berbasis Median & Interquartile Range (IQR = $Q_3 - Q_1$) |
| **Panjang Jendela (*Window*)** | 4.0 Detik ($88.200$ sampel @ $22.050	ext{ Hz}$) | Resolusi waktu optimal untuk menangkap kestabilan spektral |
| **Pergeseran Jendela (*Hop*)** | 1.0 Detik ($22.050$ sampel / Overlap $75\%$) | Menangkap transisi gelombang tanpa terputus |
| **Pembersihan Hening** | $	ext{RMS} \ge 0.015$ (Kelas Berisik) | Membuang jeda intro/outro kosong saat merekam |
| **Fitur Terseleksi** | **13 Fitur Akustik** (Feature Pruning: drop `mfcc_8`, `mfcc_11`, `mfcc_12`) | Menghilangkan derau lantai frekuensi tinggi |
| **Total Segmen Fitur** | **5.286 baris segmen** ([audio_features_4s.csv](audio_features_4s.csv)) | 2.732 Non-Berisik vs 2.554 Berisik (Seimbang) |
| **Akurasi Data Uji (Test)** | **97.83%** pada data uji ($N = 1.058$) | Hanya 9 false alarm dari 547 audio tenang |
| **5-Fold Cross Validation** | **97.43% (+/- 0.59%)** | Kinerja validasi silang konsisten |
| **Precision Kelas Berisik** | **98.22%** | Sangat andal, meminimalkan alarm palsu |
| **Recall Kelas Non-Berisik**| **98.35%** | Hampir seluruh kondisi tenang terdeteksi dengan tepat |

---

## 📊 Hasil Evaluasi Model (`train.ipynb`)

Hasil pengujian mendalam pada data uji independen ($20\%$ Test Set, $N = 1.058$ segmen):

```text
===========================================================================
HASIL EVALUASI MENDALAM: TUNED KNN (K=4, DISTANCE) (HOP 1.0s / OVERLAP 75%)
===========================================================================

--- CLASSIFICATION REPORT (N = 1.058 SAMPEL UJI) ---
                 precision    recall  f1-score   support

non-berisik (0)     0.9746    0.9835    0.9791       547
    berisik (1)     0.9822    0.9726    0.9774       511

       accuracy                         0.9783      1058
      macro avg     0.9784    0.9781    0.9782      1058
   weighted avg     0.9783    0.9783    0.9783      1058
```

### Matriks Kebingungan (*Confusion Matrix*):
$$\begin{pmatrix} 538 & 9 \\ 14 & 497 \end{pmatrix}$$

- **True Non-Berisik (538 / 547):** $98.35\%$ kondisi tenang terdeteksi tepat (hanya 9 false alarm).
- **True Berisik (497 / 511):** $97.26\%$ suara bising berhasil ditangkap dengan presisi $98.22\%$.

---

## 🔬 13 Fitur Akustik Pengolahan Sinyal Digital (PSD)

Sistem mengekstraksi 13 parameter akustik unggulan dari domain waktu, frekuensi, dan cepstral:

1. **RMS Energy (Root Mean Square)**: Mengukur magnitudo dan energi fisik sinyal audio.
2. **Zero Crossing Rate (ZCR)**: Indikator kuat derau frekuensi tinggi acak (*friction/hiss noise*).
3. **Spectral Centroid (Hz)**: Titik tengah massa spektrum frekuensi audio (kecerahan suara).
4. **MFCC 1–7, 9–10, 13**: Sepuluh koefisien Mel-Frequency Cepstral terkuat untuk representasi timbre suara manusia, mesin, knalpot, dan keributan lingkungan. *(Koefisien `mfcc_8`, `mfcc_11`, dan `mfcc_12` dieliminasi karena membawa derau frekuensi tinggi)*.

---

## 💡 Mengapa Menggunakan Overlap 75% & RobustScaler?

1. **Sliding Window (Window 4s, Hop 1s / Overlap 75%):**
   - Menghasilkan **5.286 sampel audio nyata** (tanpa data sintetis buatan).
   - Menghubungkan secara mulus transisi dinamis sinyal audio seperti pada pemantauan mikrofon *real-time*.
2. **Pembersihan Jeda Hening (*Silence Trimming*):**
   - Menghilangkan segmen hening intro/outro pada rekaman suara gaduh ($RMS < 0.015$) agar data latih bebas dari kontaminasi label.
3. **Penskalaan `RobustScaler` & Metrik Manhattan ($p=1$):**
   - Memakai Median dan IQR ($Q_3 - Q_1$), kebal terhadap letupan suara sesaat (*burst noise*) dan metrik $L_1$ lebih tahan terhadap *curse of dimensionality*.

---

## 🖥️ Fitur Dashboard Streamlit (`app.py`)

Aplikasi web dirancang dengan estetika antarmuka modern (font *IBM Plex Sans*, palet warna *Teal, Ink, Slate, Rose*, dan 100% SVG Heroicons):

1. **Tab 1: Monitoring Real-Time**
   - Pemilihan mikrofon aktif dari daftar input sistem.
   - Tombol operasi kontinu otomatis dan uji seketika 4 detik.
   - Kartu status visual adaptif (Merah untuk Berisik, Hijau untuk Tenang).
   - Grafik waveform amplitudo gelombang dan bar chart profil 13 koefisien MFCC.
   - Log riwayat deteksi beserta tombol unduh CSV.
2. **Tab 2: Data & Ekstraksi Fitur**
   - Eksplorasi dataset `audio_features_4s.csv` (**5.286 baris segmen fitur**).
   - Filter label (*Semua, Berisik, Non-Berisik*) dan pencarian nama file rekaman.
   - Tabel pratinjau data interaktif dan tombol unduh dataset CSV.
3. **Tab 3: Informasi Model**
   - Spesifikasi dinamis arsitektur model KNN ($K=4$, Bobot Jarak, Manhattan, Akurasi **97.83%**).
   - Penjelasan teknis 13 fitur akustik PSD dan alur pemrosesan real-time 4 detik.

---

## 📁 Struktur Direktori

```text
audio-classification-4-segment/
├── .streamlit/
│   └── config.toml                  # Konfigurasi tema dan server Streamlit
├── app.py                           # Kode utama aplikasi web Streamlit
├── audio_utils.py                   # Utilitas ekstraksi fitur, perekaman audio 4s, & prediksi
├── components.py                    # Komponen UI, Heroicons SVG inline, & templates
├── charts.py                        # Pembuat visualisasi grafik interaktif Plotly
├── style.css                        # Design system & CSS stylesheet mandiri
├── live_audio_detect.py             # Skrip CLI pemantauan audio 4 detik mandiri dari terminal
├── train.ipynb                      # Notebook ekstraksi fitur 4s, pelatihan, & evaluasi KNN
├── audio_features_4s.csv            # Dataset 13 fitur akustik (5.286 baris segmen)
├── model_k_nearest_neighbors_knn.pkl# Model KNN Tuned (Akurasi 97.83%)
├── scaler_audio.pkl                 # Objek RobustScaler terlatih
├── berisik.zip                      # Arsip 100 rekaman audio mentah kelas berisik
├── non-berisik.zip                  # Arsip 100 rekaman audio mentah kelas non-berisik
└── README.md                        # Dokumentasi teknis proyek lengkap
```

---

## 🚀 Panduan Menjalankan

### 1. Prasyarat Lingkungan
Pastikan Anda menggunakan **Python 3.9+** dan telah menginstal dependensi:

```bash
pip install streamlit librosa sounddevice numpy pandas scikit-learn joblib plotly
```

### 2. Menjalankan Aplikasi Web Streamlit
Masuk ke direktori proyek dan jalankan:

```bash
cd "D:\back\Semester\semester 5\PSD\test3\audio"
streamlit run app.py
```

Buka peramban di alamat **http://localhost:8501**.

### 3. Menjalankan Mode Terminal (CLI)
Untuk menjalankan deteksi audio langsung dari terminal/command prompt:

```bash
python live_audio_detect.py
```
*(Tekan `Ctrl+C` untuk menghentikan pemantauan).*
