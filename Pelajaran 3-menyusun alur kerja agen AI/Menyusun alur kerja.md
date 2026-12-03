---
title: "Menyusun Alur Kerja: Lima Langkah Utama"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - agent-workflow
  - workflow-design
  - agent-planning
---

# Menyusun Alur Kerja: Lima Langkah Utama

## Key Points

- Alur kerja yang terstruktur baik memungkinkan tugas kompleks dipecah menjadi langkah sederhana.
- Struktur itulah yang memandu agen AI menuju tujuannya secara efektif.
- Ada **lima langkah utama** dalam menyusun alur kerja agen.
- Urutannya berjalan dari hal paling abstrak (tujuan) menuju hal paling konkret (output dan tindakan berikutnya).
- Setiap langkah menjadi prasyarat bagi langkah sesudahnya.

## Notes

### Gambaran umum lima langkah

Materi menampilkan sebuah infografis berisi lima langkah penyusunan alur kerja agen AI, tersusun berurutan dari kiri ke kanan sebagai satu alur. Alih-alih menampilkan gambarannya, berikut isi diagram tersebut dalam bentuk teks:

1. **Identifikasi tujuan agen** — menetapkan objektif utama yang menjadi arah seluruh tindakan agen.
2. **Pecah tujuan menjadi tugas dan sub-tugas** — memecah objektif menjadi langkah-langkah kecil yang bisa dikelola.
3. **Definisikan sumber input dan titik keputusan** — menentukan data yang dibutuhkan agen dan kapan agen harus memilih di antara opsi.
4. **Hubungkan ke sistem atau alat** — menyambungkan agen ke sistem eksternal yang diperlukan untuk mengeksekusi tugas.
5. **Tentukan output atau tindakan berikutnya** — menetapkan hasil yang dihasilkan agen dan langkah lanjutan setelahnya.

### Mengapa urutan ini penting

Setiap langkah menghasilkan "bahan" untuk langkah berikutnya. Tujuan yang kabur membuat pemecahan tugas menjadi sewenang-wenang; tugas yang tidak jelas membuat daftar input menjadi sulit ditentukan; input yang tidak diketahui membuat integrasi sistem tidak terarah; dan tanpa kejelasan sistem, output yang ditetapkan cenderung tidak bisa dieksekusi.

| Langkah | Pertanyaan kunci | Risiko jika dilewati |
|---|---|---|
| 1. Tujuan | Agen ini harus mencapai apa? | Agen bekerja tanpa arah, sulit dinilai berhasil atau tidak |
| 2. Tugas & sub-tugas | Langkah kecil apa yang membentuknya? | Pekerjaan besar dan ambigu, rawan error |
| 3. Input & titik keputusan | Data apa yang dipakai, kapan memilih? | Agen mengambil keputusan tanpa dasar yang cukup |
| 4. Sistem/alat | Sistem apa yang perlu diakses? | Tugas tidak bisa dieksekusi di dunia nyata |
| 5. Output & tindakan | Apa hasilnya, lalu apa? | Alur berhenti tanpa hasil yang bisa ditindaklanjuti |

### Cara memakai kerangka ini

Kerangka lima langkah ini berfungsi sebagai daftar periksa saat merancang agen baru maupun saat mendiagnosis agen yang sudah berjalan tetapi hasilnya tidak konsisten. Jika terjadi masalah, telusuri kembali dari langkah 1: sering kali akar penyebabnya ada pada tujuan yang belum dinyatakan tegas, bukan pada bagian teknis di hilir.

## Summary

Menyusun alur kerja agen AI berarti menerjemahkan satu tujuan besar menjadi rangkaian langkah yang jelas dan bisa dijalankan. Kerangkanya terdiri atas lima langkah berurutan: mengidentifikasi tujuan agen, memecahnya menjadi tugas dan sub-tugas, mendefinisikan sumber input dan titik keputusan, menghubungkan agen ke sistem atau alat yang diperlukan, lalu menetapkan output atau tindakan berikutnya.

Urutan tersebut bukan sekadar daftar, melainkan rantai ketergantungan: kejelasan di setiap langkah menentukan kualitas langkah setelahnya. Karena itu, kerangka ini paling berguna dipakai bolak-balik — sebagai panduan saat merancang dan sebagai alat bantu saat harus melacak sumber masalah pada agen yang sudah beroperasi.
