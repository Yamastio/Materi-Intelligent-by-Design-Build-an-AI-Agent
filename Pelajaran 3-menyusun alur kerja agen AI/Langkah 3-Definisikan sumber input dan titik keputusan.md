---
title: "Langkah 3: Definisikan Sumber Input dan Titik Keputusan"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - ai-agents
  - agent-workflow
  - decision-points
---

# Langkah 3: Definisikan Sumber Input dan Titik Keputusan

## Key Points

- Setelah tujuan dipecah menjadi tugas dan sub-tugas, langkah berikutnya adalah mendefinisikan **sumber input** dan **titik keputusan**.
- **Sumber input** adalah data atau sinyal yang dipakai agen untuk mengambil keputusan dan melakukan tindakan.
- **Titik keputusan** (decision point) adalah momen ketika agen menganalisis input dan membuat pilihan.
- Dua pola keputusan utama: logika "jika… maka…" dan pilihan ganda (multiple choice).
- Empat panduan: input akurat, daftar sumber lengkap, tangani input tak terduga, dan uji secara rutin.

## Notes

### Sumber input

Sumber input adalah data atau sinyal yang digunakan agen untuk mengambil keputusan dan melakukan tindakan. Input sangat penting karena tanpanya agen tidak bisa memahami konteks dari setiap tugas — agen hanya tahu "apa yang harus dilakukan", tetapi tidak tahu "sedang dalam kondisi apa".

| Jenis sumber input | Contoh |
|---|---|
| **Input pengguna** | Perintah teks atau suara |
| **Data sistem** | Bacaan sensor atau respons API |
| **Kondisi lingkungan** | Waktu atau cuaca |

### Titik keputusan

Titik keputusan adalah saat agen menganalisis input dan membuat pilihan. Di titik inilah input berubah menjadi tindakan. Ada dua bentuk yang umum:

- **Logika "jika… maka…"** — agen memilih satu tindakan dibanding tindakan lain berdasarkan suatu kondisi. Contohnya: *"Jika pengguna mengatakan 'ya', lanjut ke pembayaran; kalau tidak, minta informasi tambahan."*
- **Pilihan ganda** — agen memiliki beberapa tindakan yang mungkin dan memilih yang paling tepat berdasarkan data yang diterimanya.

Perbedaan keduanya terletak pada jumlah cabang: pola "jika… maka…" biasanya biner dan berpasangan dengan satu kondisi, sedangkan pilihan ganda membandingkan beberapa opsi sekaligus dan menuntut kriteria pemilihan yang lebih kaya.

### Panduan praktis

#### 1. Gunakan input yang akurat

Bekerjalah dengan sumber data yang tepercaya dan terbaru. Input yang tidak lengkap atau salah bisa membuat agen melakukan tindakan yang salah, atau tindakan yang benar tetapi tidak lengkap. Akurasi input adalah batas atas kualitas keputusan: keputusan terbaik pun tidak akan lebih baik daripada datanya.

#### 2. Cantumkan semua sumber input yang dibutuhkan

Identifikasi seluruh sumber input yang mungkin dibutuhkan agen untuk mengambil keputusan. Input yang hilang menyebabkan inkonsistensi kinerja — agen mungkin berhasil pada satu skenario dan gagal pada skenario lain hanya karena satu data tidak tersedia. Daftar ini sebaiknya disusun per sub-tugas, bukan sebagai daftar global, agar setiap kebutuhan data terpetakan jelas.

#### 3. Tangani berbagai input

Pastikan agen bisa menangani input yang tidak terduga, misalnya:

- format input yang salah;
- pertanyaan yang dilewati pengguna;
- langkah yang dilakukan tidak berurutan.

Kemampuan menangani variasi ini membuat agen tetap bekerja efisien tanpa menghasilkan error. Dalam praktiknya, penanganan tersebut berarti agen perlu punya jalur cadangan: meminta ulang, memakai nilai default, atau menghentikan proses dengan pesan yang jelas.

#### 4. Uji input dan keputusan tanpa henti

Simulasikan berbagai kondisi input secara rutin untuk memastikan agen mengikuti aturan keputusan dengan benar. Pengujian berkala penting karena aturan keputusan yang benar di atas kertas bisa berperilaku berbeda ketika berhadapan dengan kombinasi input yang tidak terduga.

### Contoh: input dan keputusan yang efektif vs tidak efektif

| Panduan | Contoh efektif | Contoh tidak efektif |
| --- | --- | --- |
| Input akurat | Agen memeriksa sistem penagihan internal untuk memastikan pembayaran pelanggan sudah diterima — memakai data aktual. | Agen menanyakan ke pelanggan apakah sudah membayar, alih-alih memeriksa sistem — mengandalkan konfirmasi pengguna dan menaikkan risiko error. |
| Semua sumber input | Kumpulkan lokasi pengguna, ketersediaan stok, dan ketersediaan mitra pengiriman sebelum memperkirakan waktu kirim. | Hanya memeriksa stok, mengabaikan lokasi pengguna dan mitra pengiriman, sehingga perkiraan bisa tidak akurat. |
| Tangani input bervariasi | Terima format waktu 12 jam maupun 24 jam, lalu normalisasi ke 24 jam. | Hanya mendukung 24 jam dan menolak format lain, sehingga pengguna frustrasi dan muncul error. |
| Uji secara rutin | Jalankan pengujian otomatis setiap hari pada semua cabang keputusan dengan sampel input nyata. | Hanya menguji logika keputusan saat ada pengguna melaporkan masalah — masalah tidak terdeteksi lebih awal. |

### Hubungan dengan langkah berikutnya

Setelah sumber input dan titik keputusan terdefinisi, kamu tahu data apa yang harus diambil agen dan kapan ia harus memilih. Pertanyaan berikutnya bersifat teknis: dari sistem atau alat mana data itu diambil, dan melalui mekanisme apa tindakannya dijalankan.

## Summary

Langkah ketiga dalam menyusun alur kerja agen adalah mendefinisikan sumber input dan titik keputusan. Sumber input — input pengguna, data sistem, dan kondisi lingkungan — memberi agen konteks yang dibutuhkan untuk memahami situasi, sedangkan titik keputusan adalah momen ketika agen menganalisis input tersebut dan memilih tindakan, baik melalui logika "jika… maka…" maupun pilihan ganda.

Empat panduan praktisnya: gunakan input yang akurat dan terbaru, cantumkan semua sumber input yang dibutuhkan agar kinerja konsisten, tangani input tak terduga seperti format salah atau langkah tidak berurutan, dan uji input serta aturan keputusan secara rutin. Dengan definisi yang tegas di tahap ini, agen siap memproses data yang tepat dan mengambil keputusan yang benar sebelum dihubungkan ke sistem eksternal.
