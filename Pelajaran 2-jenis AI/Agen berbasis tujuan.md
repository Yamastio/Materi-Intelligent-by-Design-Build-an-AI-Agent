---
title: "Agen Berbasis Tujuan"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - agent-types
  - goal-based-agent
---

# Agen Berbasis Tujuan

## Key Points

- **Agen berbasis tujuan** (*goal-based agent*) menganalisis tindakan dan memilih yang terbaik untuk mencapai tujuan.
- Ia memakai **perencanaan dan penalaran**, bukan sekadar aturan reaktif.
- Agen menyimulasikan kemungkinan hasil masa depan untuk tetap selaras dengan tujuan meski lingkungan berubah.
- Karakteristiknya: bertujuan, strategis, berprioritas, dan fleksibel.
- Keterbatasannya: hanya mengejar tercapainya tujuan, **tidak menilai efisiensi atau risiko** jalur yang dipilih.

## Notes

### Definisi dan mekanisme

Semua agen dibuat untuk tujuan tertentu, tetapi sebagian dirancang dengan kemampuan penalaran tujuan dan perencanaan secara eksplisit. Agen AI berbasis tujuan menganalisis tindakan yang mungkin, memilih yang terbaik untuk mencapai tujuan, dan memakai perencanaan serta penalaran agar bisa menyesuaikan diri dengan kondisi yang berubah.

Agen ini melampaui perilaku reaktif. Ia mengevaluasi kondisi saat ini, merencanakan kemungkinan tindakan, dan memakai teknik perencanaan untuk menentukan langkah terbaik menuju tujuan yang sudah ditetapkan. Dengan menyimulasikan kemungkinan hasil di masa depan, agen tetap konsisten pada tujuan tugas meskipun lingkungan terus berubah.

### Diagram arsitektur

Diagram pada materi menunjukkan alur yang lebih kaya dibanding agen refleks:

1. **Persepsi dan penanganan input** — menangkap keadaan lingkungan.
2. **Memori** — menyimpan keadaan dan riwayat yang relevan.
3. **Perencanaan dan pemecahan tugas** — tujuan diuraikan menjadi langkah-langkah yang bisa dieksekusi.
4. **Penalaran dan pengambilan keputusan** — langkah terbaik dipilih, dipandu oleh tujuan yang ditetapkan pengguna.
5. **Hasil/tindakan** — langkah dijalankan, lalu siklus berulang bila tujuan belum tercapai.

Komponen kunci yang tidak ada pada agen refleks adalah **perencanaan dan pemecahan tugas**, serta posisi tujuan sebagai pengarah seluruh proses.

### Contoh: chatbot pengembalian produk

Chatbot yang membantu pengguna mengembalikan produk memiliki tujuan jelas: menyelesaikan proses pengembalian. Untuk itu ia merencanakan langkah-langkah seperti:

- Memeriksa detail pesanan.
- Memastikan alasan pengembalian.
- Mengirim konfirmasi.

Jika ada detail yang kurang atau barang ternyata tidak memenuhi syarat pengembalian, chatbot menyesuaikan tindakannya — mengajukan pertanyaan lanjutan atau menawarkan alternatif — alih-alih berhenti atau mengulang jawaban yang sama.

### Karakteristik

| Karakteristik | Penjelasan |
|---|---|
| **Bertujuan** | Bekerja dengan tujuan/objektif yang telah ditetapkan sehingga arah keputusan jelas |
| **Strategis** | Mengevaluasi tindakan berdasarkan seberapa baik tindakan itu mendukung pencapaian tujuan |
| **Prioritas** | Menyusun tujuan menurut kepentingan atau urgensi agar alokasi usaha tepat |
| **Fleksibel** | Menyesuaikan strategi atau tujuan saat menerima informasi baru atau lingkungan berubah |

### Kapan berguna

Dibanding agen refleks berbasis model, agen berbasis tujuan lebih strategis karena merencanakan dan menyesuaikan perilaku, sehingga memberi fleksibilitas dan kendali lebih besar. Agen ini sangat cocok untuk tugas seperti navigasi atau pemecahan masalah yang memerlukan rangkaian tindakan menuju hasil tertentu. Ia juga bekerja baik untuk tugas yang melibatkan beberapa sistem sekaligus dan tugas yang dampak jangka panjangnya penting.

### Keterbatasan

Agen berbasis tujuan berfokus pada **pencapaian** tujuan, bukan pada **kualitas** cara mencapainya. Ia tidak menghitung seberapa efektif atau seberapa aman jalur yang dipilih; jalur apa pun yang mencapai tujuan dianggap dapat diterima, meskipun tidak efisien atau berisiko. Ketika kualitas jalur sama pentingnya dengan hasil, agen berbasis utilitas menjadi pilihan yang lebih tepat.

## Summary

Agen berbasis tujuan bergerak dari reaksi menuju perencanaan. Dengan menetapkan tujuan sebagai pengarah, agen menyusun langkah, menyimulasikan kemungkinan hasil, dan menyesuaikan rencana saat kondisi berubah. Kemampuannya cocok untuk navigasi, pemecahan masalah, dan tugas lintas sistem. Namun, karena hanya peduli pada tercapainya tujuan, agen ini tidak mempertimbangkan efisiensi, biaya, maupun risiko jalur — celah yang kemudian diisi oleh agen berbasis utilitas.
