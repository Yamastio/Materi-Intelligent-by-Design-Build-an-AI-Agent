---
title: "Agen Berbasis Utilitas"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - agent-types
  - utility-based-agent
---

# Agen Berbasis Utilitas

## Key Points

- **Agen berbasis utilitas** (*utility-based agent*) memilih rangkaian tindakan untuk mencapai tujuan sekaligus memaksimalkan *reward*.
- Ia menilai beberapa opsi dan memilih yang memberi **nilai keseluruhan tertinggi**.
- **Fungsi utilitas** memberi nilai numerik pada setiap kemungkinan hasil sebagai dasar perbandingan.
- Faktor yang ditimbang antara lain waktu, biaya, risiko, dan preferensi pengguna.
- Keterbatasannya: membutuhkan pemodelan fungsi utilitas yang akurat dan sumber daya komputasi besar.

## Notes

### Definisi dan mekanisme

Dalam banyak situasi nyata, tujuan bukan hanya "mencapai sesuatu", melainkan "memilih opsi terbaik" di antara beberapa kemungkinan. Agen berbasis utilitas menjawab kebutuhan ini: ia memilih rangkaian tindakan untuk mencapai tujuan **sekaligus memaksimalkan reward**.

Agen ini jauh melampaui sekadar usaha mencapai tujuan. Ia menganalisis berbagai faktor — waktu yang dibutuhkan, biaya yang terlibat, tingkat risiko — lalu memakai proses pengambilan keputusan lanjutan atau **fungsi utilitas** untuk menilai dan membandingkan hasil. Fungsi utilitas memberi nilai numerik pada setiap kemungkinan hasil, sehingga agen dapat menentukan mana yang bernilai tertinggi. Hasilnya bukan sekadar keputusan yang efektif, tetapi keputusan yang **optimal** menurut kriteria yang ditetapkan.

### Diagram arsitektur

Diagram pada materi memperlihatkan alur yang serupa dengan agen berbasis tujuan, dengan satu tahap tambahan di ujung:

1. **Persepsi dan penanganan input**.
2. **Memori**.
3. **Perencanaan dan pemecahan tugas**.
4. **Penalaran dan pengambilan keputusan**, dipandu tujuan yang ditetapkan pengguna.
5. **Asesmen utilitas** — setiap opsi hasil diberi skor dan dibandingkan.
6. **Hasil/tindakan** — opsi dengan nilai tertinggi dipilih.

Perbedaan pentingnya: tujuan tetap ada, tetapi keputusan akhir tidak diambil oleh "jalur pertama yang mencapai tujuan", melainkan oleh skor utilitas.

### Contoh: tukar produk atau refund

Bayangkan chatbot canggih yang membantu pengguna memilih di antara beberapa opsi. Pengguna bertanya: *"Haruskah aku menukar produk ini atau minta refund?"*

Chatbot mempertimbangkan berbagai faktor: kecepatan refund, ketersediaan stok, kepuasan pelanggan, dan aturan bisnis. Berdasarkan sistem nilai tersebut, ia merekomendasikan opsi terbaik — misalnya refund di hari yang sama ke metode pembayaran awal. Tujuannya adalah memberi solusi paling efisien dan bermanfaat, dengan menimbang beberapa faktor sekaligus untuk menemukan hasil terbaik bagi pelanggan.

### Karakteristik

| Karakteristik | Penjelasan |
|---|---|
| **Pengambilan keputusan multi-kriteria** | Mempertimbangkan utilitas, biaya, risiko, dan preferensi saat memilih tindakan |
| **Analisis trade-off** | Menimbang tujuan yang saling bersaing untuk menentukan langkah terbaik |
| **Subjektivitas** | Menghitung preferensi atau prioritas pengguna dalam proses keputusan |
| **Kompleksitas** | Memerlukan pemodelan fungsi utilitas yang akurat, berpotensi butuh algoritma canggih dan komputasi besar |

### Kapan berguna

Agen berbasis utilitas sangat berguna ketika keputusan melibatkan pemilihan di antara berbagai kebutuhan yang saling bersaing. Dibanding agen berbasis tujuan, keputusannya lebih cerdas dan lebih disesuaikan: keduanya sama-sama berusaha mencapai tujuan, tetapi agen utilitas juga menganalisis seberapa efektif setiap opsi dan memilih berdasarkan perbandingan itu.

### Keterbatasan

Pendekatan ini mengasumsikan lingkungan cukup stabil untuk dinilai. Jika lingkungan sering berubah secara tak terduga, solusi optimal hari ini bisa tidak berguna besok. Ketika fleksibilitas menjadi prioritas, agen adaptif lebih sesuai.

## Summary

Agen berbasis utilitas menambahkan lapisan penilaian kuantitatif di atas perencanaan berbasis tujuan. Melalui fungsi utilitas, agen memberi skor pada setiap kemungkinan hasil berdasarkan biaya, waktu, risiko, dan preferensi, lalu memilih opsi bernilai tertinggi. Hasilnya adalah keputusan yang optimal, bukan sekadar keputusan yang berhasil. Konsekuensinya, agen ini menuntut model penilaian yang akurat dan daya komputasi besar, serta kurang cocok untuk lingkungan yang berubah cepat.
