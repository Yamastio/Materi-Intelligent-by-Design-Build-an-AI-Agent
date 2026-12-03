---
title: "Langkah 2: Pecah Tujuan Menjadi Tugas dan Sub-tugas"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - ai-agents
  - agent-planning
  - task-decomposition
---

# Langkah 2: Pecah Tujuan Menjadi Tugas dan Sub-tugas

## Key Points

- Setelah tujuan ditetapkan, pecah tujuan itu menjadi **tugas dan sub-tugas** yang lebih kecil dan mudah dikelola.
- Setiap sub-tugas menggambarkan sebuah **tindakan** atau **titik keputusan** yang mengarahkan agen ke tujuan akhir.
- Pemecahan ini mengubah kompleksitas menjadi langkah yang jelas, praktis, dan mudah diikuti.
- Tiga panduan: bangun alur logis yang runtut, pastikan tiap tugas punya fokus, dan hanya sertakan langkah penting.
- Jika satu sub-tugas masih menuntut banyak tindakan atau keputusan, pecah lagi menjadi bagian yang lebih kecil.

## Notes

### Dari tujuan ke rangkaian langkah

Tujuan memberi arah, tetapi belum bisa dieksekusi. Langkah kedua adalah menerjemahkannya menjadi urutan tugas dan sub-tugas. Setiap sub-tugas harus cukup kecil sehingga bisa dijelaskan dalam satu tindakan atau satu keputusan — bukan gabungan dari keduanya.

Manfaat langsung dari pemecahan ini ada dua. Pertama, kompleksitas agen menjadi lebih mudah diatur karena setiap bagian bisa dianalisis sendiri. Kedua, developer lebih mudah melihat di mana masalah terjadi: jika hasil akhir menyimpang, penyebabnya bisa dilacak ke sub-tugas tertentu, bukan ke keseluruhan proses.

### Panduan praktis memecah tujuan

#### 1. Bangun alur logis yang runtut

Susun tugas dan sub-tugas dalam urutan logis yang harus diikuti agen. Urutan yang runtut membuat alur kerja lebih terprediksi, karena agen tahu langkah mana yang harus selesai sebelum langkah berikutnya dimulai.

Contoh dari materi — memproses pesanan:

| Alur | Penilaian | Alasan |
| --- | --- | --- |
| Verifikasi pembayaran → konfirmasi alamat pengiriman → kirim konfirmasi pesanan | Efektif | Semua pengecekan dilakukan sebelum pesanan dikonfirmasi, sehingga meminimalkan kemungkinan error. |
| Kirim konfirmasi pesanan → konfirmasi alamat pengiriman → verifikasi pembayaran | Tidak efektif | Urutannya keliru: pesanan dikonfirmasi sebelum pembayaran diverifikasi. |

#### 2. Pastikan tiap tugas punya fokus

Pecah tugas menjadi tindakan-tindakan kecil yang terfokus dan bisa diselesaikan agen secara berurutan. Jangan menggabungkan banyak tindakan sekaligus dalam satu sub-tugas, karena itu meningkatkan risiko error. Jika satu sub-tugas masih membutuhkan banyak tindakan atau keputusan, pecah lagi.

| Gejala pada sub-tugas | Tindakan perbaikan |
|---|---|
| Mengandung kata sambung seperti "dan kemudian", "sekaligus", "sambil" | Pisahkan menjadi dua sub-tugas berurutan |
| Berisi lebih dari satu keputusan | Jadikan setiap keputusan titik terpisah |
| Sulit diuji berhasil/gagal | Perkecil cakupan sampai punya satu hasil yang jelas |
| Butuh banyak input berbeda sekaligus | Pecah berdasarkan input yang digunakan |

Contoh dari materi:

| Sub-tugas | Penilaian | Alasan |
| --- | --- | --- |
| "Validasi kredensial login pengguna." | Efektif | Tetap fokus dan simpel, sehingga tindakan lebih jelas, mudah dijalankan, dan minim risiko error. |
| "Verifikasi kredensial login dan ambil riwayat pembelian." | Tidak efektif | Menyatukan banyak tindakan dalam satu sub-tugas, sehingga lebih kompleks dan rentan error. |

#### 3. Hanya sertakan langkah-langkah penting

Untuk menghindari beban berlebih pada alur kerja, sertakan hanya langkah yang benar-benar diperlukan untuk mencapai tujuan. Langkah tambahan yang tidak berkontribusi menambah titik gagal, memperlambat eksekusi, dan mempersulit evaluasi.

Contoh dari materi:

| Langkah | Penilaian | Alasan |
| --- | --- | --- |
| "Konfirmasikan waktu pengiriman yang dipilih pengguna." | Efektif | Esensial dan terfokus, sehingga agen tetap on-track dan mencapai tujuan lebih efisien. |
| "Konfirmasi waktu pengiriman, rekomendasikan produk, dan tawarkan survei feedback." | Tidak efektif | Memasukkan tindakan yang tidak perlu membebani alur kerja dan mengalihkan fokus dari tujuan utama. |

### Hubungan dengan langkah berikutnya

Hasil langkah ini adalah daftar langkah yang runtut, terfokus, dan minimal. Daftar itulah yang akan dipakai pada langkah 3 untuk menentukan data apa yang dibutuhkan di setiap titik dan di mana agen harus mengambil keputusan.

## Summary

Langkah kedua menyusun alur kerja agen adalah memecah tujuan menjadi tugas dan sub-tugas yang lebih kecil. Setiap sub-tugas mewakili satu tindakan atau satu titik keputusan yang membawa agen lebih dekat ke tujuan akhir, sehingga kompleksitas agen menjadi lebih mudah dikelola dan setiap langkah menjadi jelas serta praktis diikuti.

Tiga panduan utamanya: susun alur secara logis dan runtut agar perilaku agen terprediksi, jaga agar setiap tugas tetap terfokus dengan tidak menggabungkan banyak tindakan dalam satu sub-tugas, dan sertakan hanya langkah-langkah yang benar-benar diperlukan. Dengan pemecahan yang tepat, agen bisa maju selangkah demi selangkah menuju tujuannya, sementara developer lebih mudah mengenali bagian mana yang perlu diperbaiki ketika terjadi masalah.
