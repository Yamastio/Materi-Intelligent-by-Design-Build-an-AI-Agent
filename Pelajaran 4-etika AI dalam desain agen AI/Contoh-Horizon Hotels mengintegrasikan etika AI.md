---
title: "Contoh: Horizon Hotels mengintegrasikan etika AI ke dalam desain agen AI mereka"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - etika-ai
  - studi-kasus
---

# Contoh: Horizon Hotels mengintegrasikan etika AI ke dalam desain agen AI mereka

## Key Points

- **Horizon Hotels** (jaringan hotel) meluncurkan agen AI **di dalam kamar** untuk layanan kamar, rekomendasi lokal, kontrol suara, dan saran yang disesuaikan dengan preferensi tamu.
- Keterjelasan: agen mencatat input dan alasan keputusan ke **dasbor internal** untuk audit dan debugging.
- Pengurangan bias: data latih ditinjau dari bahasa eksklusif/stereotipe; masukan staf layanan pelanggan dan pakar aksesibilitas dipakai.
- Transparansi: agen menyatakan batas kemampuannya (tidak menangani hal medis atau hukum).
- Ketahanan: agen menolak input sensitif (kartu kredit, kode sandi), diuji adversarial, dan diberi pengaman anti-kebocoran data real-time.
- Privasi: data dienkripsi, pengguna bisa ubah/hapus preferensi, data dihapus setelah checkout kecuali untuk program loyalitas.
- Intervensi manusia: permintaan seperti *late check-out* dengan kamar terbatas dieskalasi ke front desk.

## Notes

### Konteks kasus

Horizon Hotels ingin pengalaman tamu yang lebih personal dan mulus. Agen dalam kamar dirancang untuk membantu layanan kamar, memberi rekomendasi lokal, menyediakan kontrol suara, dan menawarkan saran sesuai preferensi tamu. Materi kemudian menunjukkan bagaimana keenam praktik terbaik etika AI diterapkan pada agen tersebut — satu praktik, satu implementasi konkret.

### 1. Menggabungkan keterjelasan

Untuk mendukung audit internal dan debugging, agen mencatat bagaimana keputusan dibuat. Saat merekomendasikan restoran, agen mencatat **input** (preferensi tamu, jarak, filter makanan) beserta **alasan** yang dipakai, lalu mengirimkannya ke dasbor internal. Developer dan tim kepatuhan dapat meninjau catatan itu untuk memastikan akurasi output.

### 2. Mengurangi bias dalam desain dan hasil

Data latih ditinjau agar bebas dari bahasa eksklusif dan stereotipe. Tim developer meminta masukan dari staf layanan pelanggan dan pakar aksesibilitas agar respons tetap sopan terhadap berbagai nama, aksen, dan permintaan. Contoh interaksi: agen menyapa tamu dan menawarkan rekomendasi makan malam berdasarkan kebutuhan diet, selera budaya, atau jenis masakan favorit — tanpa penilaian terhadap tamu.

### 3. Mempromosikan transparansi

Agen menyampaikan dengan jelas bahwa ia bisa membantu layanan hotel dan informasi umum seputar area lokal, tetapi **tidak bisa** melakukan pemesanan terkait medis atau hukum. Fitur di aplikasi menampilkan penjelasan kemampuan dan batasan tersebut. Ketika tamu menyampaikan nyeri lutut parah, agen menolak menangani secara medis dan menjelaskan batas kompetensinya.

### 4. Menilai ketahanan dan keamanan

Agen diprogram menolak input sensitif seperti detail kartu kredit atau kode sandi, serta dicegah menyimpan data keuangan. Tim menjalankan **uji adversarial** untuk melihat bagaimana agen menangani prompt yang termanipulasi atau berbahaya, lalu menambahkan pengaman untuk mencegah kebocoran data selama interaksi berlangsung real-time. Dalam contoh, tamu yang ingin membayar kopi dengan kartu kredit diarahkan membayar di meja resepsionis saat checkout.

### 5. Melindungi kontrol pengguna atas data

Saat tamu memilih fitur personalisasi ketika check-in, agen menjelaskan bagaimana data dipakai untuk meningkatkan layanan. Agen juga menyediakan pengaturan untuk menyesuaikan atau menghapus preferensi tersimpan. Informasi pribadi dienkripsi dan dihapus setelah masa inap, kecuali tamu setuju datanya disimpan untuk program loyalitas.

### 6. Mendefinisikan cakupan intervensi manusia

Horizon Hotels menguraikan situasi yang harus dialihkan ke staf manusia. Contohnya, permintaan *late check-out* ketika kamar tersedia terbatas: agen menandai permintaan dan mengirim notifikasi ke front desk agar disetujui manual. Dengan begitu, keputusan menyangkut pengecualian atau ketidakpuasan tamu ditangani manusia, bukan hanya sistem.

### Hasil

Kasus ini menunjukkan bahwa penerapan prinsip etika pada desain agen dalam kamar mampu memperkaya pengalaman tamu sekaligus menumbuhkan kepercayaan — etika tidak memperlambat layanan, tetapi menjadi dasar layanan yang bisa dipertanggungjawabkan.

## Summary

Horizon Hotels menerjemahkan enam praktik etika AI ke dalam fitur nyata agen dalam kamar: pencatatan input dan penalaran ke dasbor internal untuk audit, peninjauan data latih bersama staf dan pakar aksesibilitas, penyampaian batas kemampuan secara terbuka, penolakan input sensitif plus uji adversarial dan pengaman real-time, kontrol tamu atas data pribadi yang dienkripsi dan dihapus setelah checkout, serta eskalasi otomatis permintaan sensitif ke front desk. Hasilnya, pengalaman tamu yang lebih personal tetap berjalan bersama kepercayaan dan akuntabilitas.
