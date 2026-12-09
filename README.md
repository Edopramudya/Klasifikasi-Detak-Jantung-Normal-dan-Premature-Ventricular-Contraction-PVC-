# Klasifikasi Detak Jantung Normal dan Premature Ventricular Contraction (PVC) Menggunakan Machine Learning

## 1. Deskripsi Proyek

Proyek ini bertujuan untuk mengklasifikasikan detak jantung menjadi dua kelas, yaitu **Normal (N)** dan **Premature Ventricular Contraction (PVC/V)** berdasarkan sinyal elektrokardiogram (ECG).

Data yang digunakan berasal dari **MIT-BIH Arrhythmia Database**. Sinyal ECG diproses melalui beberapa tahapan, meliputi segmentasi berdasarkan anotasi detak jantung, ekstraksi fitur statistik dan transformasi sinyal, seleksi kombinasi fitur, serta klasifikasi menggunakan algoritma Machine Learning.

Model yang digunakan adalah Decision Tree dan Random Forest. Evaluasi dilakukan menggunakan Accuracy, Precision, Recall, F1-Score, dan ROC-AUC.

## 2. Tujuan Penelitian

1. Mengolah sinyal ECG menjadi segmen-segmen detak jantung.
2. Mengekstraksi karakteristik sinyal ECG menggunakan fitur statistik, Short-Time Fourier Transform (STFT), dan Wavelet Transform.
3. Menguji berbagai kombinasi fitur untuk memperoleh kombinasi yang memberikan performa klasifikasi terbaik.
4. Membandingkan performa algoritma Decision Tree dan Random Forest.
5. Mengevaluasi kemampuan model dalam membedakan detak jantung Normal dan PVC.

## 3. Dataset

Dataset yang digunakan adalah **MIT-BIH Arrhythmia Database**, yang berisi rekaman sinyal ECG beserta anotasi detak jantung.

Penelitian menggunakan rekaman ECG dari MIT-BIH, dengan fokus pada dua simbol anotasi:

| Simbol | Keterangan | Label |
|---|---|---|
| N | Normal Beat | 0 |
| V | Premature Ventricular Contraction (PVC) | 1 |

Anotasi dataset digunakan untuk memperoleh posisi detak dan label aktual. Simbol anotasi selain N dan V tidak disertakan dalam proses klasifikasi.

**Sumber dataset:**  
[MIT-BIH Arrhythmia Database - PhysioNet](https://physionet.org/content/mitdb/1.0.0/)

## 4. Tahapan Penelitian

### 4.1. Akuisisi Data

Data ECG dibaca menggunakan library WFDB. Sinyal yang digunakan berasal dari kanal pertama rekaman ECG.

Informasi rekaman meliputi:
- Frekuensi sampling: 360 Hz.
- Jumlah sampel dan durasi mengikuti rekaman yang digunakan.
- Anotasi detak diperoleh menggunakan file anotasi `.atr`.

### 4.2. Seleksi Anotasi

Dari seluruh anotasi, penelitian hanya mengambil detak dengan simbol:
- `N` untuk detak Normal.
- `V` untuk detak PVC.

Posisi sampel dari anotasi digunakan sebagai titik referensi segmentasi.

**Catatan:** Penelitian ini menggunakan anotasi lokasi detak yang sudah tersedia pada MIT-BIH, bukan melakukan deteksi R-peak secara otomatis dari sinyal mentah.

### 4.3. Segmentasi Sinyal ECG

Segmentasi dilakukan berdasarkan posisi anotasi dengan jendela:
- 0,2 detik sebelum posisi anotasi.
- 0,4 detik sesudah posisi anotasi.

Dengan frekuensi sampling 360 Hz, diperoleh:

- Sebelum anotasi: 72 sampel.
- Sesudah anotasi: 144 sampel.
- Total: 216 sampel atau 0,6 detik per segmen.

Segmentasi ini bertujuan mengambil konteks sinyal di sekitar detak yang akan diklasifikasikan.

### 4.4. Visualisasi Sinyal

Visualisasi dilakukan untuk memahami karakteristik sinyal ECG dari kelas Normal dan PVC.

Visualisasi meliputi:
- Contoh segmen ECG Normal dan PVC.
- Perbandingan beberapa segmen dari masing-masing kelas.
- Mean waveform.
- Standar deviasi waveform.

Mean waveform dihitung pada setiap posisi sampel untuk menggambarkan bentuk rata-rata sinyal pada masing-masing kelas.

### 4.5. Ekstraksi Fitur

Setiap segmen ECG diubah menjadi sejumlah fitur numerik yang digunakan sebagai masukan model Machine Learning.

Fitur yang diekstraksi terdiri dari:

| Kelompok | Fitur | Keterangan |
|---|---|---|
| Statistik | Mean | Rata-rata amplitudo |
| Statistik | Standard Deviation | Penyebaran amplitudo |
| Statistik | Variance | Variansi amplitudo |
| Statistik | Skewness | Tingkat kemencengan distribusi |
| Statistik | Kurtosis | Keruncingan distribusi |
| Statistik | Minimum | Nilai amplitudo minimum |
| Statistik | Maximum | Nilai amplitudo maksimum |
| STFT | STFT Energy | Energi dari representasi STFT |
| Wavelet | Wavelet Energy | Energi koefisien hasil dekomposisi Wavelet |

Total terdapat **9 fitur awal** untuk setiap segmen ECG.

Parameter transformasi:
- STFT menggunakan `nperseg=72` dan `noverlap=36`.
- Wavelet menggunakan jenis `db4` dengan level dekomposisi 3.

### 4.6. Seleksi Kombinasi Fitur

Penelitian menguji kombinasi fitur untuk mengetahui pengaruh pemilihan fitur terhadap performa klasifikasi.

Dengan 9 fitur awal, terdapat:

\[
2^9 - 1 = 511
\]

kombinasi fitur nonkosong.

Evaluasi kombinasi dilakukan menggunakan Stratified 3-Fold Cross Validation pada data training.

Metrik yang digunakan meliputi:
- Accuracy
- Precision
- Recall
- F1-Score
- ROC-AUC

F1-Score digunakan sebagai salah satu dasar pemeringkatan karena dataset memiliki ketidakseimbangan jumlah kelas Normal dan PVC.

Kombinasi fitur yang dipilih dalam eksperimen akhir adalah **E372**. Pemilihan ini didasarkan pada hasil evaluasi kombinasi fitur yang dilakukan pada data training.

### 4.7. Pemodelan Machine Learning

Algoritma yang digunakan:

**1. Decision Tree**

Digunakan sebagai salah satu model pembanding untuk klasifikasi detak Normal dan PVC.

**2. Random Forest**

Digunakan sebagai model klasifikasi utama. Random Forest merupakan metode ensemble yang menggabungkan sejumlah pohon keputusan untuk menghasilkan prediksi.

Konfigurasi Random Forest:
- Jumlah pohon: 100.
- Random state: 42.
- Class weight: balanced.

Pembagian data training dan testing menggunakan rasio 70:30 dengan stratifikasi kelas.

### 4.8. Evaluasi Model

Evaluasi dilakukan menggunakan beberapa metrik:

| Metrik | Tujuan |
|---|---|
| Accuracy | Mengukur proporsi seluruh prediksi yang benar |
| Precision | Mengukur ketepatan prediksi kelas PVC |
| Recall | Mengukur kemampuan menemukan detak PVC aktual |
| F1-Score | Mengukur keseimbangan Precision dan Recall |
| ROC-AUC | Mengukur kemampuan model membedakan kelas Normal dan PVC |

Visualisasi evaluasi meliputi:
- Confusion Matrix.
- ROC Curve.
- Feature Importance.

### 4.9. Pengujian Eksternal

Selain pengujian menggunakan data testing dari rekaman yang digunakan untuk pelatihan, dilakukan pengujian pada rekaman ECG berbeda dari MIT-BIH.

Pengujian ini bertujuan untuk melihat kemampuan model dalam mengklasifikasikan detak ECG dari rekaman yang tidak digunakan selama pelatihan.

Model yang telah dilatih digunakan secara langsung tanpa melakukan pelatihan ulang pada data pengujian eksternal.

## 5. Teknologi dan Library

Proyek dikembangkan menggunakan Python dan Jupyter Notebook/Google Colab.

Library yang digunakan:

| Library | Kegunaan |
|---|---|
| NumPy | Operasi numerik dan pengolahan array |
| Pandas | Pengolahan data dan tabel fitur |
| Matplotlib | Visualisasi sinyal dan hasil evaluasi |
| WFDB | Membaca rekaman dan anotasi ECG |
| SciPy | Ekstraksi fitur statistik dan STFT |
| PyWavelets | Transformasi Wavelet |
| Scikit-learn | Pembagian data, pemodelan, cross-validation, dan evaluasi |

## 6. Struktur Repository

```text
ECG-Normal-PVC-Classification/
│
├── README.md
│
├── notebooks/
│   └── ECG_Classification.ipynb
│
├── results/
│   ├── visualisasi_ecg.png
│   ├── mean_waveform.png
│   ├── confusion_matrix.png
│   ├── roc_curve.png
│   └── feature_importance.png
│
└── requirements.txt
```

Struktur tersebut merupakan contoh organisasi repository. File notebook, visualisasi, dan requirements disesuaikan dengan berkas yang benar-benar diunggah.

## 7. Cara Menjalankan Proyek

1. Clone repository:

```bash
git clone https://github.com/USERNAME/ECG-Normal-PVC-Classification.git
```

2. Masuk ke direktori proyek:

```bash
cd ECG-Normal-PVC-Classification
```

3. Instal library yang dibutuhkan:

```bash
pip install numpy pandas matplotlib wfdb scipy PyWavelets scikit-learn
```

4. Siapkan dataset MIT-BIH Arrhythmia Database dari PhysioNet.

5. Letakkan rekaman dan file anotasi sesuai struktur direktori yang digunakan pada notebook.

6. Buka notebook dan jalankan setiap cell secara berurutan.

## 8. Hasil Penelitian

Hasil akhir penelitian diisi berdasarkan eksperimen yang telah dijalankan.

| Pengujian | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Internal Testing | - | - | - | - | - |
| External Testing | - | - | - | - | - |

**Catatan:** Masukkan hasil final berdasarkan rekaman dan model yang benar-benar digunakan. Jangan mencampurkan hasil pengujian dari eksperimen yang berbeda.

## 9. Keterbatasan Penelitian

1. Klasifikasi hanya mencakup dua kelas, yaitu Normal dan PVC.
2. Posisi detak menggunakan anotasi yang telah tersedia pada MIT-BIH, sehingga penelitian belum mencakup deteksi R-peak otomatis.
3. Segmentasi menggunakan jendela waktu yang telah ditentukan, yaitu 0,2 detik sebelum dan 0,4 detik sesudah posisi anotasi.
4. Pengujian eksternal masih terbatas pada rekaman yang digunakan dalam eksperimen.
5. Performa pada rekaman tertentu belum menjamin kemampuan generalisasi terhadap seluruh pasien atau rekaman ECG lainnya.

## 10. Kesimpulan

Penelitian ini menerapkan tahapan pengolahan sinyal ECG, ekstraksi fitur, seleksi kombinasi fitur, dan klasifikasi Machine Learning untuk membedakan detak jantung Normal dan PVC.

Penggunaan fitur statistik, STFT, dan Wavelet bertujuan memperoleh representasi karakteristik sinyal ECG. Kombinasi fitur dievaluasi menggunakan Cross Validation, sedangkan performa model diukur menggunakan beberapa metrik klasifikasi.

Hasil penelitian diharapkan dapat memberikan gambaran mengenai penerapan Machine Learning dalam klasifikasi detak jantung berdasarkan karakteristik sinyal ECG.

## 11. Referensi

- Moody, G. B., & Mark, R. G. (2001). The impact of the MIT-BIH Arrhythmia Database. *IEEE Engineering in Medicine and Biology Magazine*.
- MIT-BIH Arrhythmia Database. PhysioNet. https://physionet.org/content/mitdb/1.0.0/
- Scikit-learn Documentation. https://scikit-learn.org/
- WFDB Python Documentation. https://wfdb.readthedocs.io/
- SciPy Documentation. https://docs.scipy.org/
- PyWavelets Documentation. https://pywavelets.readthedocs.io/

---

**Catatan Penggunaan AI Generatif**

Jika repository ini merupakan bagian dari tugas akademik yang mewajibkan deklarasi penggunaan AI, tambahkan keterangan penggunaan AI sesuai kontribusi yang benar-benar dilakukan, misalnya untuk membantu memahami konsep, menyusun dokumentasi, dan melakukan debugging kode. Pastikan seluruh kode dan hasil eksperimen tetap diperiksa serta dipahami oleh penulis.
