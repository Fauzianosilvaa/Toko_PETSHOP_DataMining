# 📊 Analisis Data & Klasifikasi Stunting Jawa Barat (Tugas Kelompok)

Repositori ini berisi kumpulan kode sumber (*Jupyter Notebook*), dataset, serta dokumentasi tugas praktikum dan Tugas Besar mata kuliah Data Mining / Machine Learning. Fokus utama pada proyek ini adalah analisis data dan pemodelan klasifikasi untuk kasus **Persentase Balita Stunting di Provinsi Jawa Barat**.

## 📁 Struktur Direktori

```
TUGAS KELOMPOK/
├── dataset/
│   └── dinkes-od_17148_persentase_balita_stunting__kabupatenkota_v3_data (1).xlsx
├── tg 12 evaluasi model klasifikasi/
│   └── Praktikum_Evaluasi_Model_Klasifikasi_24343115.ipynb
├── tg 13/
│   └── Studi_Kasus_Klasifikasi_Stunting_Jabar_DecisionTree (1).ipynb
├── tg 14/
│   └── Pertemuan14_Stunting_Lengkap_dan_Tugas (2).ipynb
├── TG PETSHOP/
│   ├── tugas 6/
│   │   └── tugas modul6 (1).ipynb
│   └── tugas 7/
│       └── Praktikum_Evaluasi_Model_Klasifikasi_ (1).ipynb
└── tugas besar/
    └── Notebook_BAB_III_IV_V_Stunting_Dinkes_Kelompok_5.ipynb
```

## 📝 Deskripsi Isi Folder

1. **`dataset/`**
   * Berisi dataset utama yang bersumber dari Dinas Kesehatan (Dinkes) mengenai persentase balita stunting berdasarkan Kabupaten/Kota di Jawa Barat (`dinkes-od_17148_persentase_balita_stunting__kabupatenkota_v3_data.xlsx`).

2. **`tg 12 evaluasi model klasifikasi/` (Pertemuan 12)**
   * **`Praktikum_Evaluasi_Model_Klasifikasi_24343115.ipynb`**: Praktikum dan implementasi metode evaluasi model klasifikasi (seperti *Confusion Matrix*, *Accuracy*, *Precision*, *Recall*, dan *F1-Score*).

3. **`tg 13/` (Pertemuan 13)**
   * **`Studi_Kasus_Klasifikasi_Stunting_Jabar_DecisionTree.ipynb`**: Implementasi algoritma *Decision Tree* untuk mengklasifikasikan tingkat stunting di berbagai kabupaten/kota di Jawa Barat.

4. **`tg 14/` (Pertemuan 14)**
   * **`Pertemuan14_Stunting_Lengkap_dan_Tugas.ipynb`**: Eksplorasi lanjutan, pemodelan, dan penyelesaian studi kasus terkait data stunting.

5. **`TG PETSHOP/` (Tugas Praktikum Modul 6 & 7)**
   * **`tugas 6/tugas modul6.ipynb`**: Praktikum pengolahan data dan pemodelan dasar.
   * **`tugas 7/Praktikum_Evaluasi_Model_Klasifikasi_.ipynb`**: Praktikum evaluasi performa model klasifikasi pada studi kasus terkait.

6. **`tugas besar/` (Tugas Besar Kelompok 5)**
   * **`Notebook_BAB_III_IV_V_Stunting_Dinkes_Kelompok_5.ipynb`**: Notebook komprehensif yang mencakup metodologi penelitian (BAB III), hasil dan pembahasan/pemodelan (BAB IV), serta kesimpulan dan saran (BAB V) terkait analisis data stunting Dinkes.

## 🛠️ Teknologi & Library yang Digunakan

Proyek ini dikembangkan menggunakan bahasa pemrograman **Python** dengan beberapa *library* utama:

* **Pandas & NumPy**: Manipulasi dan analisis data tabular.
* **Matplotlib & Seaborn**: Visualisasi data dan grafik eksplorasi.
* **Scikit-Learn**: Pemrosesan data (*preprocessing*), pembuatan model klasifikasi (*Decision Tree*, dll.), dan evaluasi model.
* **OpenPyXL**: Membaca file dataset berformat Excel (`.xlsx`).

## 🚀 Cara Menjalankan Proyek

1. **Clone repositori ini** ke komputer lokal Anda:
   ```bash
   git clone https://github.com/username-anda/nama-repositori.git
   cd nama-repositori
   ```

2. **Instalasi dependensi** (jika belum terpasang):
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
   ```

3. **Jalankan Jupyter Notebook** atau buka menggunakan **Google Colab / VS Code**:
   ```bash
   jupyter notebook
   ```

4. Pastikan *path* (lokasi) pemanggilan file dataset di dalam kode sudah disesuaikan dengan struktur folder di komputer/Colab Anda.

## 👥 Kontributor (Kelompok 5)

* **Anggota 1** - *Nama Lengkap / NIM*
* **Anggota 2** - *Nama Lengkap / NIM*
* **Anggota 3** - *Nama Lengkap / NIM*
* *(Silakan sesuaikan dengan daftar anggota kelompok Anda)*

---
*Dibuat untuk memenuhi tugas mata kuliah Data Mining / Machine Learning.*
