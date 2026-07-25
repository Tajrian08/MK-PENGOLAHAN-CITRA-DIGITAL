# MK-PENGOLAHAN-CITRA-DIGITAL
# UAS Pengolahan Citra Digital — Klasifikasi Bunga dengan MLP

## Identitas
- **Nama Lengkap:** Tajrian Khairan
- **NIM:** 24146018
- **Mata Kuliah:** Pengolahan Citra Digital (SIF202)
- **Tahun Ajaran:** Genap 2025/2026
- **Dosen Pengampu:** Teuku Rizky Noviandy, S.Kom., M.Kom.

## Deskripsi Proyek
Repository ini berisi source code Ujian Akhir Semester (UAS) mata kuliah Pengolahan Citra Digital, berupa model klasifikasi citra bunga menggunakan algoritma **Multi-Layer Perceptron (MLP)**. Dataset yang digunakan adalah [Flowers Recognition](https://www.kaggle.com/datasets/alxmamaev/flowers-recognition) dari Kaggle, terdiri atas 5 kelas: daisy, dandelion, rose, sunflower, dan tulip.

## Hasil
- **Akurasi keseluruhan:** 49,88%
- Detail metrik (precision, recall, f1-score) tersedia di notebook dan laporan PDF.

## Struktur Repository
```
├── UAS_Tajrian_khairan_24146018.ipynb   # Source code (notebook Jupyter, sudah dijalankan)
├── Laporan_UAS_Tajriankhairan_24146018.pdf   # Laporan lengkap
├── hasil_prediksi.png                  # Visualisasi hasil prediksi
└── README.md
```

## Cara Menjalankan
1. Download dataset [Flowers Recognition](https://www.kaggle.com/datasets/alxmamaev/flowers-recognition) dari Kaggle, lalu extract ke folder `flowers/` sejajar dengan notebook.
2. Install dependencies yang dibutuhkan:
   ```bash
   python -m pip install opencv-python scikit-learn matplotlib numpy notebook ipykernel
   ```
3. Buka dan jalankan `UAS_Tajrian_khairan_24146018.ipynb` secara berurutan dari cell paling atas.

## Metode Singkat
1. **Preprocessing:** setiap gambar di-resize ke 32x32 piksel, dinormalisasi (0–1), lalu di-flatten menjadi vektor 3.072 fitur.
2. **Split data:** 80% data latih, 20% data uji (`random_state = NIM`).
3. **Model:** `MLPClassifier` (scikit-learn) dengan `hidden_layer_sizes=(512, 256, 128)`, `activation='relu'`, `early_stopping=True`.
4. **Evaluasi:** `classification_report` (precision, recall, f1-score, accuracy).

