# Analisis Kompleksitas Algoritma Pencarian Kredensial pada Databreach Menggunakan Pendekatan Iteratif dan Rekursif

## Informasi Tugas
- Judul: Analisis Kompleksitas Algoritma Pencarian Kredensial pada Databreach Menggunakan Pendekatan Iteratif dan Rekursif
- Kelas: IF-12-02
- Universitas: Telkom University Purwokerto
- Anggota Kelompok:
  - RENDHI (103112400148)
  - RAIHAN ADI ARBA (103112400071)
  - RASYA SYAHRI RAMADHAN (103112430189)

## Ringkasan
Studi kasus ini mensimulasikan proses pencarian kredensial pada dataset databreach yang disimpan dalam bentuk file CSV dan direpresentasikan sebagai struktur data linier tak terurut. Pencarian dilakukan menggunakan Linear Search dengan dua pendekatan, yaitu iteratif dan rekursif. Pengujian dilakukan pada beberapa ukuran dataset serta dua kondisi—kredensial ditemukan dan tidak ditemukan—untuk mengamati pengaruh skala data terhadap performa (waktu eksekusi dan jumlah langkah/node) kedua pendekatan.

Eksperimen dijalankan pada dataset CSV berukuran besar dengan kolom minimal: `url, username, password`. Tiap baris diperlakukan sebagai satu kandidat kombinasi kredensial.

## Struktur Proyek
- `tubesaka.ipynb` — Notebook utama untuk menjalankan eksperimen (direkomendasikan via Google Colab).
- `tubesaka.py` — Versi script dari notebook (mengandung kode yang spesifik Colab pada bagian awal).
- `dataset.csv` — Dataset uji (format: `url,username,password`).

## Dataset
- Mohon maaf, berkas `dataset.csv` tidak disertakan langsung di repository ini karena melebihi batas ukuran unggah GitHub (≈100 MB per berkas). Kami menyediakannya melalui Google Drive:
  - Link unduhan: https://drive.google.com/drive/folders/1RmzCYzinAgtOjYCjZ8LvmdOfAkYmjXjX?usp=share_link
- Bukti kegagalan unggah tangkapan layar  
  ![Bukti kegagalan unggah](https://raw.githubusercontent.com/raihanadiarba/Tubes-AKA/main/Screenshot%202025-12-29%20at%2022.23.38.png)
