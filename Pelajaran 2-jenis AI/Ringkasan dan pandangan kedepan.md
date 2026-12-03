---
title: "Ringkasan dan Pandangan ke Depan"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - agent-architecture
  - agent-types
---

# Ringkasan dan Pandangan ke Depan

## Key Points

- Pelajaran ini menghubungkan **arsitektur internal** agen dengan **cara agen mengambil keputusan**.
- Tiga arsitektur: reaktif (cepat, tanpa memori), deliberatif (terencana, bermemori), hybrid (gabungan keduanya).
- Lima jenis agen: refleks sederhana, refleks berbasis model, berbasis tujuan, berbasis utilitas, adaptif.
- Setiap jenis selaras dengan kebutuhan tertentu: kecepatan, perencanaan, pertimbangan opsi, atau adaptasi.
- Agen-agen ini juga terbukti mendukung operasi bisnis di situasi nyata.
- Pelajaran berikutnya membahas struktur alur kerja agen AI.

## Notes

### Rekap arsitektur agentik

Arsitektur agentik adalah cetak biru yang menentukan bagaimana agen mengumpulkan informasi, mengambil keputusan, memilih tindakan, dan merespons lingkungan. Tiga jenisnya membentuk spektrum trade-off:

| Arsitektur | Kekuatan | Keterbatasan |
|---|---|---|
| Reaktif | Respons cepat lewat loop *sense-act* | Tanpa memori; adaptabilitas rendah |
| Deliberatif | Mampu merencanakan dengan memori dan model internal | Lebih lambat dan kompleks |
| Hybrid | Menyeimbangkan reaksi cepat dan perencanaan | Desain paling rumit; respons bervariasi |

### Rekap jenis agen AI

Dari refleks sederhana hingga pembelajaran lewat pengalaman, setiap jenis agen AI selaras dengan kebutuhan tertentu:

- **Refleks sederhana** — respons instan atas input saat ini berdasarkan aturan tetap; tanpa memori.
- **Refleks berbasis model** — menambahkan memori dan model internal untuk melacak keadaan seiring waktu.
- **Berbasis tujuan** — merencanakan rangkaian tindakan untuk mencapai target tertentu.
- **Berbasis utilitas** — membandingkan opsi dan memilih nilai keseluruhan tertinggi.
- **Adaptif** — belajar dari pengalaman dan mengubah perilakunya seiring waktu.

Pola perkembangannya jelas: semakin ke kanan spektrum, semakin besar kemampuan agen menangani konteks, ketidakpastian, dan perubahan — dengan konsekuensi biaya komputasi serta kompleksitas desain yang meningkat.

### Dari konsep ke praktik

Pelajaran juga menunjukkan bahwa agen-agen ini bukan sekadar kategori teoretis. Dalam operasi bisnis, jenis agen yang berbeda dipakai untuk masalah yang berbeda: pertanyaan rutin pelanggan, pengaturan iklim rumah, optimasi rute logistik, rekomendasi multi-kriteria, hingga dukungan pelanggan yang meningkat dari waktu ke waktu. Kesesuaian antara mekanisme keputusan dan sifat masalah menentukan hasilnya.

### Pandangan ke depan

Pelajaran berikutnya beralih dari "jenis agen" ke "cara menyusun pekerjaan agen". Fokusnya adalah **struktur alur kerja agen AI**, dengan langkah-langkah utama:

1. Mengidentifikasi tujuan.
2. Memecah tugas.
3. Menentukan titik keputusan.
4. Mengintegrasikan sistem.

Jika pelajaran ini menjawab *agen seperti apa yang dipilih*, pelajaran berikutnya menjawab *bagaimana agen itu dijalankan dalam sebuah alur kerja*.

## Summary

Pelajaran ini menutup dengan menyatukan dua lapis pemahaman: arsitektur agentik sebagai kerangka desain (reaktif, deliberatif, hybrid) dan lima jenis agen sebagai wujud konkretnya (refleks sederhana, refleks berbasis model, berbasis tujuan, berbasis utilitas, adaptif). Setiap jenis membawa trade-off sendiri antara kecepatan, kedalaman penalaran, dan kemampuan beradaptasi, dan semuanya telah terbukti relevan dalam operasi bisnis nyata. Sebagai lanjutan, pelajaran berikutnya mengarah pada penyusunan alur kerja agen: menetapkan tujuan, memecah tugas, menentukan titik keputusan, dan mengintegrasikan sistem.
