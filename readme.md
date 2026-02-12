# Pengenalan Plat Nomor Indonesia dengan OCR  
## Kode Kota, Ganjil–Genap, dan Masa Berlaku (Kadaluarsa)

## Deskripsi Proyek
Proyek ini merupakan implementasi sistem **Pengenalan Plat Nomor Kendaraan Indonesia** berbasis **Optical Character Recognition (OCR)**.  
Sistem tidak hanya mengenali teks plat nomor, tetapi juga melakukan **analisis lanjutan**, meliputi:
- Identifikasi **kode kota / wilayah kendaraan**
- Penentuan **status ganjil–genap**
- Pemeriksaan **masa berlaku kendaraan (kadaluarsa)**

Pengembangan dilakukan menggunakan bahasa pemrograman **Python** dengan dukungan pustaka **OpenCV** untuk pengolahan citra dan **EasyOCR** sebagai OCR berbasis **Deep Learning**.

---

## Tujuan
- Mengimplementasikan OCR untuk mengenali plat nomor kendaraan Indonesia
- Menganalisis informasi tambahan dari plat nomor
- Membandingkan hasil pengenalan karakter dengan aturan lalu lintas
- Menyediakan sistem prototipe untuk kebutuhan akademik dan penelitian

---

## Fitur Sistem
- Pengenalan teks plat nomor kendaraan dari citra
- Pemisahan baris plat (nomor utama dan masa berlaku)
- Koreksi kesalahan karakter hasil OCR
- Identifikasi kode kota / wilayah kendaraan
- Penentuan status ganjil–genap
- Deteksi masa berlaku (kadaluarsa)
- Visualisasi hasil analisis pada citra kendaraan

---

## Struktur Proyek

---

## Penjelasan File dan Fungsinya

### 1. `main.py`
Merupakan **file utama (controller)** yang mengatur seluruh alur sistem:
- Membaca citra kendaraan dari folder `Images`
- Melakukan resize citra
- Menjalankan OCR menggunakan EasyOCR
- Memanggil modul analisis plat nomor
- Menampilkan hasil akhir pada citra

---

### 2. `cityCode.py`
Berisi **dictionary kode kota / wilayah kendaraan Indonesia**.  
Digunakan untuk mengonversi kode plat (misalnya `B`, `L`, `AG`) menjadi nama kota atau provinsi.

---

### 3. `Utils.py`
Berisi fungsi-fungsi pendukung pengolahan citra, seperti:
- Resize citra
- Operasi geometri sederhana
- Visualisasi dan manipulasi citra

Modul ini membantu menjaga struktur program tetap modular.

---

### 4. `Utils_NumberPlateRecognition.py`
Merupakan **modul inti analisis plat nomor**, yang mencakup:
- Pemisahan baris teks plat nomor
- Koreksi kesalahan karakter OCR
- Identifikasi kode kota
- Penentuan status ganjil–genap
- Pemeriksaan masa berlaku kendaraan
- Penampilan teks hasil analisis pada citra

---

### 5. `Images/`
Folder yang berisi **citra kendaraan sebagai data input**.  
Program akan memproses seluruh file gambar dengan format `.jpg`, `.png`, atau `.jpeg`.

---

## Alur Kerja Sistem
1. Citra kendaraan dibaca dari folder input
2. Citra disesuaikan ukurannya (resize)
3. OCR mendeteksi teks pada plat nomor
4. Teks dipisahkan menjadi nomor utama dan masa berlaku
5. Karakter hasil OCR dikoreksi
6. Kode kota diidentifikasi
7. Status ganjil–genap ditentukan
8. Masa berlaku kendaraan diperiksa
9. Hasil analisis ditampilkan pada citra

---

## Teknologi yang Digunakan
- Python
- OpenCV
- EasyOCR (Deep Learning OCR)
- NumPy

---

## Kebutuhan Sistem
- Python 3.8 atau lebih baru
- OpenCV
- NumPy
- EasyOCR

---

## Instalasi
Instal seluruh dependensi dengan perintah berikut:
```bash
pip install opencv-python numpy easyocr
