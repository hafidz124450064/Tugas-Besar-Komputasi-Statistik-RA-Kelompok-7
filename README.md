# PENERAPAN METODE JACKKNIFE UNTUK MENAKSIR RATA-RATA PENGELUARAN BULANAN DAN HUBUNGAN JAM BELAJAR DENGAN IPK MAHASISWA PROGRAM STUDI SAINS DATA ITERA ANGKATAN 2024

Repositori ini berisi *source code*, dataset, dan laporan tugas besar untuk mata kuliah **Komputasi Statistik**. Penelitian ini menggunakan teknik *resampling* **Jackknife** untuk menaksir parameter statistik dari sampel berukuran kecil yang diambil dari populasi terhingga.

## 📌 Latar Belakang
Mahasiswa sering kali menghadapi tantangan dalam mengelola keuangan bulanan dan mengatur waktu belajar. Penelitian ini bertujuan untuk menaksir rata-rata pengeluaran bulanan dan hubungan antara jam belajar dengan Indeks Prestasi Kumulatif (IPK) mahasiswa Program Studi Sains Data ITERA Angkatan 2024. 

Karena keterbatasan respons survei (hanya 40 dari 120 mahasiswa), metode *jackknife* digunakan untuk mengukur tingkat ketidakpastian estimasi (bias, galat baku, dan selang kepercayaan) tanpa perlu mengambil sampel baru.

## 🎯 Rumusan Masalah & Tujuan
1. Menaksir rata-rata dan variansi pengeluaran bulanan beserta bias, galat baku, dan selang kepercayaannya.
2. Menaksir kekuatan dan kestabilan hubungan jam belajar dengan IPK melalui koefisien korelasi (Transformasi Fisher) dan regresi.
3. Mengidentifikasi responden yang paling berpengaruh terhadap hasil estimasi.
4. Membandingkan hasil *jackknife* dengan metode klasik serta melihat pengaruh Faktor Koreksi Populasi Terhingga (FPC).

## 📊 Data
*   **Populasi (N):** 120 Mahasiswa Sains Data ITERA Angkatan 2024.
*   **Sampel (n):** 40 Responden (Tingkat respons 33,3%).
*   **Variabel Utama:** 
    *   Pengeluaran bulanan (Rupiah)
    *   Jam belajar mandiri per minggu (Jam)
    *   IPK terakhir (Skala 4,00)
    *   Uang saku bulanan (Rupiah)

## ⚙️ Metode Analisis
1.  **Jackknife Resampling:** Menghapus satu observasi secara bergantian untuk menghitung ulang statistik.
2.  **Transformasi Fisher:** Digunakan untuk menstabilkan variansi pada estimasi koefisien korelasi sebelum diterapkan *jackknife*.
3.  **Faktor Koreksi Populasi Terhingga (FPC):** Diterapkan pada galat baku rata-rata karena sampel mencakup sepertiga dari populasi.
4.  **Validasi:** Membandingkan hasil *jackknife* dengan metode klasik (rumus standar).

## 📈 Temuan Utama (Hasil)
*   **Pengeluaran Bulanan:** Rata-rata responden mengeluarkan **Rp 1.079.000** per bulan (CI 95%: Rp 870.267 – Rp 1.287.733), atau sekitar **88%** dari total uang saku mereka.
*   **Hubungan Belajar & IPK:** Terdapat korelasi positif yang kuat dan stabil (**r = 0,691**). Penambahan 10 jam belajar per minggu berkaitan dengan kenaikan IPK sekitar **0,32 poin**.
*   **Kestabilan:** Estimasi sangat stabil dan tidak bergantung pada satu responden. Responden ke-12 memiliki pengaruh terbesar (menggeser rata-rata sekitar Rp 49.000), namun tidak mengubah kesimpulan secara drastis.
*   **Keterbatasan:** Metode *jackknife* gagal menaksir galat baku pada **median** karena sifat statistik tersebut yang tidak mulus (*non-smooth*).

## 📂 Struktur Repositori
*   `data/` : Berisi dataset mentah (CSV) hasil kuesioner dan dataset yang sudah bersih.
*   `scripts/` : Berisi *source code* R untuk proses *resampling* dan analisis(codeR_7_RA.Rmd).
*   `laporan/` : Dokumen laporan lengkap (Laporan_7_RA.pdf) , *slide* presentasi (PPT_7_RA.pdf) dan Poster Analisis(Poster_7_RA.pdf).
*   `video/` : Berisi video yang mengenalkan Tugas besar / alur pengerjaan (Video_7_RA.mp4).
*   `README.md` : Dokumentasi proyek ini.

## 🚀 Cara Menjalankan Script 
1. Clone repositori ini: `git clone https://github.com/hafidz124450064/Tugas-Besar-Komputasi-Statistik-RA-Kelompok-7.git`
2. Buka script analisis di RStudio / Jupyter Notebook.
3. Pastikan *library* yang dibutuhkan sudah terinstal (misal: `boot`, `jackknife`, dll).
4. Jalankan script dari atas ke bawah untuk mereproduksi hasil.

## 👥 Anggota Kelompok 7 (Kelas RA)
*   Anash Tasya Ausyaqila (124450050)
*   Daffa Kharisma Adzana (124450061)
*   Hafidz Wahdiansyah (124450064)
*   Ni Made Okta Viola Darma P. (124450005)

---
*Dibuat untuk memenuhi Tugas Besar Mata Kuliah Komputasi Statistik, Program Studi Sains Data, Institut Teknologi Sumatera (2026).*
