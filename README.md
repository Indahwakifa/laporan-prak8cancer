# laporan-prak8cancer
# 🖼️ Edge Detection Menggunakan Metode Sobel dan Canny

> Tugas Mata Kuliah **Pengolahan Citra Digital**

---

## 👨‍🎓 Identitas

| Keterangan | Isi |
|------------|-----|
| **Nama** | indah wafikah |
| **NIM** | 312410559|
| **Kelas** | I241E |
| **Mata Kuliah** | Pengolahan Citra Digital |

---

# 📖 Deskripsi Project

Project ini merupakan implementasi **Edge Detection (Deteksi Tepi)** menggunakan bahasa pemrograman **Python** dengan library **OpenCV**.

Pada project ini diterapkan dua metode deteksi tepi yaitu:

- Sobel Edge Detection
- Canny Edge Detection

Selain implementasi kedua metode tersebut, project juga menyediakan aplikasi interaktif berbasis **Streamlit** sehingga pengguna dapat mengunggah gambar, mengatur parameter, serta melihat hasil deteksi tepi secara langsung.

---

# 🎯 Tujuan

Project ini dibuat untuk:

- Memahami konsep Edge Detection.
- Mengimplementasikan algoritma Sobel secara manual.
- Mengimplementasikan algoritma Canny menggunakan OpenCV.
- Membandingkan hasil kedua metode.
- Menampilkan visualisasi hasil secara interaktif menggunakan Streamlit.

---

# ✨ Fitur

Project ini memiliki beberapa fitur, di antaranya:

✅ Upload gambar

✅ Deteksi tepi menggunakan Sobel

✅ Deteksi tepi menggunakan Canny

✅ Pengaturan Threshold

✅ Pengaturan Sigma (Gaussian Blur)

✅ Menampilkan Magnitude

✅ Menampilkan Direction

✅ Menampilkan Jumlah Edge

✅ Menampilkan Edge Density

✅ Menampilkan Waktu Komputasi

✅ Heatmap Parameter Sweep

---

# 🛠️ Teknologi yang Digunakan

- Python 3.x
- OpenCV
- NumPy
- Matplotlib
- Streamlit
- Pillow

---

# 📂 Struktur Repository

```
Edge-Detection-Project
│
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── app.py
├── sobel.py
├── canny.py
├── utils.py
│
├── dataset/
│   ├── raspberry.jpg
│   ├── sample1.jpg
│   └── sample2.jpg
│
├── assets/
│   ├── streamlit_home.png
│   ├── sobel_demo.png
│   ├── canny_demo.png
│   └── logo.png
│
├── output/
│   ├── sobel_output.png
│   ├── canny_output.png
│   ├── comparison.png
│   └── heatmap.png
│
├── notebooks/
│   └── EdgeDetection.ipynb
│
└── docs/
    └── laporan.pdf
```

---

# ⚙️ Cara Instalasi

Clone repository

```bash
git clone https://github.com/username/Edge-Detection-Project.git
```

Masuk ke folder project

```bash
cd Edge-Detection-Project
```

Install seluruh library

```bash
pip install -r requirements.txt
```

---

# ▶️ Menjalankan Program

Jalankan aplikasi Streamlit

```bash
streamlit run app.py
```

Kemudian buka browser pada alamat

```
http://localhost:8501
```

---

# 📸 Tampilan Aplikasi

## Halaman Utama

> Tambahkan screenshot pada folder:

```
assets/streamlit_home.png
```

```markdown
![Home](assets/streamlit_home.png)
```

---

## Hasil Sobel

> Tambahkan gambar hasil Sobel

```markdown
![Sobel](assets/sobel_demo.png)
```

Metode Sobel menghitung perubahan intensitas piksel pada arah horizontal (Gx) dan vertikal (Gy).

Output yang dihasilkan berupa:

- Magnitude
- Direction
- Edge Result

---

## Hasil Canny

```markdown
![Canny](assets/canny_demo.png)
```

Metode Canny melakukan beberapa tahapan yaitu:

- Gaussian Blur
- Gradient Calculation
- Non Maximum Suppression
- Double Threshold
- Hysteresis

Hasil deteksi lebih bersih dibanding Sobel.

---

## Heatmap Parameter Sweep

```markdown
![Heatmap](output/heatmap.png)
```

Heatmap digunakan untuk melihat pengaruh nilai Sigma dan Threshold terhadap jumlah edge yang dihasilkan.

---

# 📊 Hasil Pengujian

## Metode Sobel

Berdasarkan hasil implementasi, metode Sobel berhasil mendeteksi tepi dengan menghitung perubahan intensitas piksel pada arah horizontal (Gx) dan vertikal (Gy).

Nilai Magnitude menunjukkan kekuatan tepi, sedangkan Direction menunjukkan arah gradien.

Metode Sobel memiliki kelebihan pada kecepatan proses, namun masih cukup sensitif terhadap noise sehingga menghasilkan beberapa edge yang tidak relevan.

---

## Metode Canny

Metode Canny memberikan hasil deteksi tepi yang lebih baik dibanding Sobel.

Hal ini dikarenakan metode Canny menggunakan beberapa tahapan tambahan seperti Gaussian Blur, Non Maximum Suppression, dan Hysteresis Thresholding sehingga mampu menghasilkan edge yang lebih bersih serta stabil.

---

## Perbandingan Sobel dan Canny

| Sobel | Canny |
|--------|--------|
| Proses lebih cepat | Proses sedikit lebih lama |
| Sensitif terhadap noise | Lebih tahan terhadap noise |
| Edge lebih banyak | Edge lebih bersih |
| Implementasi sederhana | Implementasi lebih kompleks |
| Akurasi sedang | Akurasi lebih tinggi |

---

# 📈 Analisis

Dari hasil implementasi dapat diketahui bahwa nilai threshold dan sigma sangat mempengaruhi hasil deteksi tepi.

Semakin kecil threshold maka jumlah edge semakin banyak, namun noise juga meningkat.

Sebaliknya, threshold yang terlalu besar akan menghasilkan edge lebih sedikit tetapi kehilangan beberapa detail objek.

Penggunaan sigma yang lebih besar mampu mengurangi noise melalui Gaussian Blur, namun dapat menyebabkan detail citra menjadi berkurang.

---

# ✅ Kesimpulan

Berdasarkan hasil implementasi dan pengujian dapat disimpulkan bahwa:

- Algoritma Sobel berhasil mendeteksi tepi berdasarkan perubahan intensitas piksel.
- Algoritma Canny menghasilkan deteksi tepi yang lebih baik dibanding Sobel.
- Nilai threshold dan sigma memberikan pengaruh yang cukup signifikan terhadap hasil deteksi tepi.
- Streamlit berhasil digunakan sebagai antarmuka interaktif sehingga pengguna dapat mengatur parameter secara langsung.
- Project berhasil mengimplementasikan seluruh tahapan Edge Detection menggunakan Python dan OpenCV.

---

# 📦 Requirements

```
opencv-python
numpy
matplotlib
streamlit
Pillow
scikit-image
```
