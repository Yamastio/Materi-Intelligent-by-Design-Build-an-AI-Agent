---
title: "Langkah 4: Hubungkan ke Sistem atau Alat"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - ai-agents
  - tool-integration
  - api-integration
---

# Langkah 4: Hubungkan ke Sistem atau Alat

## Key Points

- Langkah ini menghubungkan agen ke **sistem atau alat** yang diperlukan untuk berinteraksi.
- Integrasi umumnya dilakukan memakai **API** (application programming interface).
- Agen memakai API untuk mengambil data dari layanan eksternal maupun mengirim data ke sistem lain.
- Tiga panduan: hubungkan ke sistem yang kompatibel, tangani error sistem, dan gunakan API yang stabil serta terdokumentasi baik.
- Integrasi yang benar memberi agen alat dan informasi yang dibutuhkan untuk menyelesaikan tugasnya.

## Notes

### Peran integrasi dalam alur kerja

Sampai langkah 3, alur kerja masih berupa rancangan logis: tujuan, langkah, input, dan keputusan. Pada langkah 4, rancangan itu bersentuhan dengan dunia nyata. Agen perlu membaca data dari layanan lain, menulis ke basis data, atau memicu proses di sistem yang berbeda.

Integrasi biasanya dilakukan memakai API. Contohnya:

- Untuk **mengambil data** dari layanan cuaca eksternal, agen membuat panggilan API ke layanan tersebut.
- Untuk **meng-update informasi** di basis data, agen memakai API untuk mengirim data ke basis data tersebut.

Pola ini konsisten: API berfungsi sebagai kontrak antara agen dan sistem lain, yang menentukan data apa yang boleh diminta, dalam format apa, dan apa yang akan dikembalikan.

### Panduan praktis

#### 1. Hubungkan ke sistem yang kompatibel

Pakai API dan format data yang bisa bekerja lancar dengan platform agen serta sesuai dengan struktur data yang diharapkan. Kompatibilitas teknis membantu mencegah gangguan komunikasi saat agen berjalan.

Ketidakcocokan sering muncul dalam bentuk yang tampak sepele tetapi berdampak besar: tipe data yang berbeda (teks versus angka), struktur bersarang (nested) versus datar, atau perbedaan format tanggal. Semua itu sebaiknya diselesaikan pada tahap perancangan, bukan dibiarkan ditemukan saat agen beroperasi.

#### 2. Tangani error sistem

Buat logika yang memungkinkan agen merespons dengan tepat ketika panggilan API gagal atau menghasilkan data yang tidak valid. Kegagalan bisa berupa waktu tunggu habis (timeout), kode error dari server, atau respons yang formatnya tidak sesuai harapan.

| Jenis kegagalan | Respons yang wajar |
|---|---|
| Panggilan API gagal sementara | Coba ulang dengan jeda, lalu lanjutkan bila berhasil |
| Data yang diterima tidak valid | Tolak data, minta ulang, atau pakai jalur alternatif |
| Layanan tidak tersedia permanen | Hentikan langkah terkait dan beri tahu pengguna |
| Kegagalan berulang pada langkah yang sama | Eskalasi ke intervensi manusia |

#### 3. Gunakan API yang stabil dan terdokumentasi dengan baik

Pilih API yang terpelihara, tepercaya, dan sesuai dengan tugas yang dimaksudkan untuk agen. Dokumentasi yang baik memungkinkan kamu memahami parameter, batasan, dan format respons tanpa menebak-nebak; kestabilan API mengurangi risiko alur kerja rusak hanya karena pihak lain mengubah kontraknya.

Beberapa hal yang layak diperiksa sebelum memilih API: apakah ada batas laju (rate limit), bagaimana kebijakan perubahan versinya, apakah tersedia dokumentasi error, dan apakah ada jalur alternatif bila layanan utama tidak tersedia.

### Contoh: integrasi efektif vs tidak efektif

| Panduan | Contoh efektif | Contoh tidak efektif |
| --- | --- | --- |
| Sistem yang kompatibel | Hubungkan agen ke aplikasi e-commerce yang mengirim detail pesanan dalam format seperti JSON. | Menghubungkan agen ke sistem yang hanya mengirim data XML — format tidak kompatibel memicu gangguan komunikasi dan error. |
| Penanganan error sistem | Jika API pemesanan timeout, catat kesalahan dan tawarkan pilihan coba lagi atau opsi alternatif. | Jika API gagal, tampilkan pesan error umum — tidak informatif dan tidak memberi panduan langkah berikutnya. |
| API stabil & terdokumentasi | Pakai API pengiriman dari penyedia dengan dukungan developer baik dan jaminan waktu aktif (uptime). | Memakai API pihak ketiga apa pun, termasuk yang terdokumentasi buruk atau tidak stabil — kinerja tidak andal dan sulit di-debug. |

### Hubungan dengan langkah berikutnya

Setelah agen terhubung ke sistem yang tepat, alur kerja sudah bisa mengeksekusi tindakan nyata. Yang tersisa adalah memastikan hasil dari tindakan tersebut jelas: apa output yang dihasilkan agen, dan apa yang harus terjadi setelahnya.

## Summary

Langkah keempat menghubungkan agen ke sistem atau alat yang diperlukan agar rancangan alur kerja bisa dieksekusi. Integrasi umumnya dilakukan melalui API, baik untuk mengambil data dari layanan eksternal seperti layanan cuaca maupun untuk mengirim dan memperbarui data di basis data.

Tiga panduan utamanya adalah memilih sistem yang kompatibel dengan platform agen dan struktur datanya, membangun logika penanganan error agar agen tetap merespons dengan tepat saat panggilan API gagal atau mengembalikan data tidak valid, serta memakai API yang stabil dan terdokumentasi dengan baik. Dengan integrasi yang benar, agen memperoleh alat dan informasi yang dibutuhkannya untuk menyelesaikan tugas secara efektif.
