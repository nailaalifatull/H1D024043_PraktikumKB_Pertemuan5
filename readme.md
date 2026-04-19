# 🏥 Sistem Pakar Diagnosis Penyakit THT

## 👤 Identitas

* Nama         : Naila Alifatul Mabruroh
* NIM          : H1D024043
* Mata Kuliah  : Praktikum Kecerdasan Buatan (KB)
* Materi       : Sistem Pakar — Pertemuan 5

---

## Deskripsi Program

Program ini adalah aplikasi sistem pakar berbasis Python yang digunakan untuk membantu mendiagnosis kemungkinan penyakit pada bidang **Telinga, Hidung, dan Tenggorokan (THT)**. Pengguna cukup memilih gejala-gejala yang dialami, kemudian sistem akan memberikan hasil diagnosis beserta skor kesesuaiannya.

Aplikasi ini menggunakan **Tkinter** sebagai tampilan GUI sehingga pengguna bisa langsung berinteraksi tanpa perlu menggunakan terminal. Sistem menggunakan metode **Forward Chaining** untuk mencocokkan gejala yang dipilih dengan basis pengetahuan penyakit THT yang telah tersedia.

---

## Fitur Utama

* Tampilan GUI dua panel yang interaktif
* Terdapat 37 gejala penyakit THT yang bisa dipilih
* Fitur pencarian/filter gejala secara real-time
* Memiliki 23 penyakit dalam basis pengetahuan
* Proses diagnosis menggunakan Forward Chaining
* Menampilkan Top-5 hasil diagnosis beserta skor kesesuaian
* Visualisasi kartu hasil dengan progress bar dan kode warna gejala
* Bisa digunakan berulang kali dengan tombol Reset

---

## Cara Kerja Sistem

Sistem ini menggunakan metode **Forward Chaining** berbasis aturan (rule-based). Setiap penyakit memiliki kumpulan gejala tertentu yang sudah tersimpan dalam basis pengetahuan.

Saat pengguna mencentang gejala, sistem akan mencocokkan gejala tersebut dengan rule setiap penyakit. Untuk setiap penyakit yang memiliki minimal 1 gejala cocok, sistem menghitung skor kesesuaian menggunakan rumus:

```
coverage  = gejala_cocok / total_gejala_penyakit
precision = gejala_cocok / total_gejala_dipilih
skor      = (coverage × 0.6) + (precision × 0.4)
```

Hasil diurutkan dari skor tertinggi dan ditampilkan sebagai Top-5 kemungkinan penyakit.

---

## Data Penyakit

Program ini memiliki 23 penyakit THT yang dapat dideteksi:

### 1. Tonsilitis
Gejala: Demam, Sakit kepala, Nyeri bicara menelan, Batuk, Nyeri tenggorokan, Selaput lendir merah

### 2. Sinusitis Maksilaris
Gejala: Demam, Sakit kepala, Batuk, Hidung tersumbat, Hidung meler, Letih lesu, Benjolan di leher

### 3. Sinusitis Frontalis
Gejala: Demam, Sakit kepala, Batuk, Hidung tersumbat, Hidung meler, Letih lesu, Selaput lendir merah, Dahi sakit

### 4. Sinusitis Edmoidalis
Gejala: Demam, Sakit kepala, Batuk, Hidung tersumbat, Hidung meler, Letih lesu, Selaput lendir merah, Nyeri antara mata, Nyeri pinggir hidung, Dahi sakit

### 5. Sinusitis Sfenoidalis
Gejala: Demam, Sakit kepala, Batuk, Hidung tersumbat, Hidung meler, Letih lesu, Benjolan di leher, Nyeri leher

### 6. Abses Peritonsiler
Gejala: Demam, Sakit kepala, Nyeri tenggorokan, Getah bening, Suara serak, Benjolan di leher, Air liur menetes

### 7. Faringitis
Gejala: Demam, Nyeri bicara menelan, Nyeri tenggorokan, Nyeri leher, Getah bening

### 8. Kanker Laring
Gejala: Nyeri bicara menelan, Batuk, Nyeri tenggorokan, Getah bening, Suara serak, Berat badan turun, Nafas abnormal

### 9. Deviasi Septum
Gejala: Demam, Hidung tersumbat, Nyeri telinga, Pendarahan hidung, Infeksi sinus, Nyeri wajah

### 10. Laringitis
Gejala: Demam, Nyeri bicara menelan, Getah bening, Leher bengkak, Tenggorokan gatal

### 11. Kanker Leher & Kepala
Gejala: Nyeri bicara menelan, Benjolan leher, Pendarahan hidung, Tumbuh di mulut, Perubahan kulit, Perubahan suara

### 12. Otitis Media Akut
Gejala: Demam, Nyeri telinga, Mual muntah, Radang gendang telinga

### 13. Contact Ulcers
Gejala: Nyeri bicara menelan, Suara serak

### 14. Abses Parafaringeal
Gejala: Nyeri bicara menelan, Leher bengkak

### 15. Barotitis Media
Gejala: Sakit kepala, Nyeri telinga

### 16. Kanker Nafasoring
Gejala: Hidung tersumbat, Pendarahan hidung

### 17. Kanker Tonsil
Gejala: Nyeri tenggorokan, Benjolan di leher

### 18. Neuronitis Vestibularis
Gejala: Mual muntah, Bola mata bergerak

### 19. Meniere
Gejala: Nyeri telinga, Mual muntah, Serangan vertigo, Telinga penuh

### 20. Tumor Syaraf Pendengaran
Gejala: Sakit kepala, Tuli, Tubuh tak seimbang

### 21. Kanker Leher Metastatik
Gejala: Benjolan di leher

### 22. Osteosklerosis
Gejala: Tuli, Telinga berdenging

### 23. Vertigo Postular
Gejala: Bola mata bergerak

---

## Cara Menggunakan Program

1. Jalankan file Python:
   ```
   python sistem_pakar_tht.py
   ```
2. Centang gejala-gejala yang dialami pasien dari daftar di panel kiri
3. Gunakan kotak **Cari** untuk memfilter gejala jika diperlukan
4. Klik tombol **Diagnosa** setelah semua gejala dipilih
5. Hasil diagnosis akan muncul di panel kanan
6. Klik **Reset** jika ingin memulai diagnosis baru

---

## Cara Kerja Program (Singkat)

Program bekerja dengan mencocokkan gejala menggunakan perhitungan skor:

* Gejala yang dipilih pengguna dikumpulkan
* Setiap penyakit dihitung coverage dan precision-nya
* Skor akhir = (coverage × 0.6) + (precision × 0.4)
* Top-5 penyakit dengan skor tertinggi ditampilkan

Jika tidak ada gejala yang dipilih, sistem akan memberikan peringatan untuk memilih minimal satu gejala terlebih dahulu.

---

## 🖥️ Output Program

### Jika penyakit terdeteksi:

Program akan menampilkan kartu diagnosis berisi:

* Nama penyakit
* Badge kemungkinan utama / alternatif
* Skor kesesuaian (%), Coverage (%), Precision (%)
* Progress bar visual
* Label gejala (biru = cocok, abu-abu = tidak cocok)

Contoh:

```
Kemungkinan Utama: Tonsilitis
Skor kesesuaian: 85% | Coverage: 83% | Precision: 100%
```

---

### Jika tidak ada gejala dipilih:

```
Peringatan: Pilih minimal satu gejala terlebih dahulu.
```

---

## Struktur Program

```
sistem_pakar_tht.py
│
├── GEJALA                  → dictionary 37 gejala (G1–G37)
├── PENYAKIT                → list 23 penyakit beserta rule gejala
├── inferensi()             → mesin forward chaining & perhitungan skor
├── class SistemPakarTHT   → tampilan GUI dan alur program
│   ├── _panel_gejala()    → panel kiri (pilih gejala)
│   ├── _panel_hasil()     → panel kanan (tampilkan hasil)
│   ├── _diagnosa()        → trigger proses inferensi
│   └── _reset()           → reset semua pilihan
└── main                    → menjalankan aplikasi
```

---
