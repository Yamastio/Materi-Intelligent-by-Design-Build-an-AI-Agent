---
title: "Langkah 5: Tentukan Output atau Tindakan Berikutnya"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - ai-agents
  - agent-workflow
  - output-design
---

# Langkah 5: Tentukan Output atau Tindakan Berikutnya

## Key Points

- Langkah terakhir adalah menetapkan **output atau tindakan berikutnya** yang akan dilakukan agen.
- Tindakan tersebut — memberi respons ke pengguna, meng-update basis data, atau memicu tugas di sistem lain — adalah hasil dari proses pengambilan keputusan agen.
- Setiap titik keputusan sebaiknya menghasilkan output yang jelas dan bisa ditindaklanjuti.
- Tiga panduan: definisikan output yang jelas, buat desain yang memudahkan pengguna bertindak, dan validasi integrasi sistem.
- Pelajaran ditutup dengan checklist lima langkah untuk mengevaluasi kelengkapan alur kerja.

## Notes

### Peran output dalam alur kerja

Langkah 5 menutup rangkaian: inilah titik ketika keputusan agen berubah menjadi hasil yang terlihat. Output bisa berbentuk respons kepada pengguna, pembaruan data di basis data, atau pemicu tugas di sistem lain. Tanpa definisi yang tegas di sini, alur kerja bisa berjalan benar secara internal tetapi berhenti tanpa hasil yang bermakna.

### Panduan praktis

#### 1. Definisikan output yang jelas

Setiap titik keputusan pada agen sebaiknya bisa menghasilkan output yang jelas dan bisa ditindaklanjuti, sehingga alur kerja bisa terus berjalan. Output yang ambigu — misalnya pesan yang tidak menyebut langkah selanjutnya — memaksa pengguna atau sistem lain menebak, dan di situlah alur kerja terputus.

| Ciri output yang lemah | Ciri output yang jelas |
|---|---|
| Tidak menyebut apa yang sudah dilakukan | Menyatakan hasil tindakan secara eksplisit |
| Tidak memberi arahan lanjutan | Menyebutkan langkah berikutnya atau kondisi selesai |
| Sulit diperiksa keberhasilannya | Punya status yang bisa diverifikasi (berhasil/gagal) |

#### 2. Buat desain yang memudahkan pengguna melakukan tindakan

Output atau respons agen sebaiknya memberi petunjuk yang jelas kepada pengguna tentang langkah selanjutnya. Petunjuk yang jelas meningkatkan kepuasan pengguna sekaligus tingkat penyelesaian tugas (task completion rate) — pengguna tidak berhenti di tengah karena bingung harus berbuat apa.

Dalam praktiknya ini berarti respons agen perlu menjawab tiga hal: apa yang baru saja terjadi, apa yang perlu dilakukan pengguna sekarang, dan apa yang akan terjadi setelah itu.

#### 3. Validasi integrasi sistem

Pastikan sistem yang terhubung bisa menerima dan memproses output atau tindakan dari agen dengan benar. Tindakan sistem yang andal mencegah gangguan alur kerja dan mengurangi kebutuhan intervensi manual. Validasi ini melengkapi langkah 4: integrasi yang sudah terbentuk perlu diuji dari sisi hilir, bukan hanya dari sisi agen.

### Contoh: output dan tindakan efektif vs tidak efektif

| Panduan | Contoh efektif | Contoh tidak efektif |
| --- | --- | --- |
| Output jelas | Setelah memverifikasi pembayaran, agen meng-update sistem pemesanan dengan status terkonfirmasi. | Setelah memverifikasi pembayaran, agen tidak melakukan tindakan lanjutan sehingga status tetap tidak jelas. |
| Tindakan mudah dilakukan | Setelah pengguna mengirim aplikasi, agen mengonfirmasi penerimaan dan menampilkan tombol "Lacak Status". | Setelah pengguna mengirim aplikasi, agen hanya menampilkan "Selesai" tanpa petunjuk lanjutan. |
| Validasi integrasi sistem | Agen memicu pembaruan inventaris dan memastikan basis data mencatat jumlah stok baru dengan benar. | Agen memicu pembaruan inventaris, tetapi sistem mencatat error tanpa tindakan alternatif sehingga tugas gagal. |

### Checklist menyusun alur kerja agen AI

Gunakan checklist berikut untuk memeriksa rancangan. Jika jawaban suatu pertanyaan adalah "Tidak", perbaiki dulu item tersebut dalam alur kerja sebelum melanjutkan. Checklist ini membantu menjaga tugas, alat, dan output agen tetap jelas dan selaras dengan kebutuhan pengguna.

| Langkah | Pertanyaan pemeriksaan | Ya/Tidak |
|---|---|---|
| **1. Identifikasi tujuan agen** | Apakah tujuan dinyatakan dalam bahasa yang jelas dan lugas? | |
| | Apakah ada kriteria keberhasilan yang bisa diukur untuk tujuan tersebut? | |
| | Apakah tujuan agen merefleksikan maksud dan kebutuhan pengguna aktual? | |
| **2. Pecah tujuan menjadi tugas dan sub-tugas** | Apakah semua langkah diperlukan, dan apakah langkah-langkah tersebut berkontribusi pada tujuan? | |
| | Apakah setiap langkah didefinisikan dengan jelas, tanpa ada hal penting yang terlewatkan? | |
| | Apakah urutan langkah dirancang untuk memenuhi kebutuhan pengguna dan memberikan solusi yang lengkap? | |
| **3. Tentukan sumber input dan titik keputusan** | Apakah semua alat dan API yang diperlukan telah diidentifikasi, dan apakah semuanya bisa diakses? | |
| | Apakah setiap input secara langsung mendukung fungsi agen? | |
| | Apakah input tersebut akurat, relevan, dan selaras dengan tujuan? | |
| **4. Hubungkan ke sistem atau alat** | Apakah semua tindakan dalam alur kerja mengikuti urutan yang jelas dan logis? | |
| | Apakah titik keputusan dan jalur didefinisikan dengan jelas dalam alur kerja agen? | |
| | Apakah semua tindakan agen penting, tanpa menyertakan langkah-langkah yang tidak perlu? | |
| | Apakah semua alat dan API yang diperlukan telah diidentifikasi dan dikonfirmasi bisa diakses? | |
| **5. Tentukan output atau tindakan berikutnya** | Bisakah agen melacak kemajuan menuju tujuan? | |
| | Apakah sinyal keberhasilan dan kegagalan didefinisikan dengan jelas? | |
| | Bisakah agen beradaptasi atau pulih jika terjadi error? | |

Catatan penggunaan: pada checklist aslinya, beberapa pertanyaan pada langkah 3 dan 4 saling bersinggungan (misalnya identifikasi alat/API muncul di keduanya, begitu pula pemeriksaan urutan langkah). Saat memakainya, jawab pertanyaan sesuai topik yang ditanyakannya, bukan semata berdasarkan nomor langkahnya.

Materi juga menyediakan checklist ini sebagai berkas unduhan untuk referensi di masa depan (*Checklist Structuring an AI Agent's Workflow*, PDF).

## Summary

Langkah terakhir dalam menyusun alur kerja agen adalah menetapkan output atau tindakan berikutnya. Di titik ini keputusan agen berubah menjadi hasil nyata: respons kepada pengguna, pembaruan basis data, atau pemicu tugas di sistem lain. Tanpa definisi yang jelas di tahap ini, alur kerja bisa berjalan benar secara internal tetapi tidak menghasilkan sesuatu yang bisa ditindaklanjuti.

Tiga panduannya: pastikan setiap titik keputusan menghasilkan output yang jelas dan bisa ditindaklanjuti, rancang respons yang memudahkan pengguna mengetahui langkah selanjutnya, dan validasi bahwa sistem yang terhubung benar-benar bisa menerima serta memproses output agen. Untuk memastikan keseluruhan rancangan sudah utuh, gunakan checklist lima langkah — tujuan, tugas dan sub-tugas, input serta titik keputusan, integrasi sistem, dan output — dan perbaiki setiap item yang belum terpenuhi sebelum alur kerja dijalankan.
