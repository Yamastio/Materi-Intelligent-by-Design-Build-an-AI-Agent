---
title: "Jenis-Jenis Arsitektur Agentik"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - agent-architecture
  - ai-agents
---

# Jenis-Jenis Arsitektur Agentik

## Key Points

- Ada tiga jenis utama arsitektur agentik: **reaktif**, **deliberatif**, dan **hybrid**.
- **Reaktif**: loop *sense-act* ketat, tanpa memori, tanpa prediksi hasil.
- **Deliberatif**: memakai memori, model internal, dan penalaran untuk merencanakan tindakan lebih dulu.
- **Hybrid**: menggabungkan respons cepat ala reaktif dengan perencanaan berbasis memori ala deliberatif.
- Tiap arsitektur menawarkan keseimbangan berbeda antara kecepatan, penalaran, dan adaptabilitas.
- Tidak ada arsitektur yang unggul untuk semua situasi — pilihannya bergantung pada karakter lingkungan dan tugas.

## Notes

### Arsitektur reaktif

Bentuk paling sederhana dari desain agentik. Agen bereaksi terhadap rangsangan langsung dari lingkungan, **tanpa memakai memori** dan tanpa memprediksi hasil. Polanya mengikuti loop *sense-act* yang ketat: menangkap sesuatu, lalu bereaksi cepat berdasarkan aturan yang sudah ditentukan.

Contoh: robot vakum reaktif langsung berubah arah saat menabrak hambatan. Ia tidak menyimpan jejak area yang sudah dilewati dan tidak merencanakan langkah berikutnya — satu-satunya dasar keputusan adalah situasi saat ini.

### Arsitektur deliberatif

Bentuk yang lebih canggih. Agen memakai **memori**, **model internal**, dan **penalaran** untuk merencanakan tindakan sebelum merespons lingkungan. Agen memfilter sejumlah opsi lebih dulu, lalu memilih yang paling sesuai.

Contoh: robot vakum deliberatif memetakan ruangan sebelum mulai membersihkan. Ia menyusun rute efisien berdasarkan memori, menghindari area yang sudah bersih, dan menyesuaikan jalur menurut level baterai atau jadwal tugas.

### Arsitektur hybrid

Menggabungkan fitur reaktif dan deliberatif. Agen merespons cepat terhadap perubahan mendadak, tetapi tetap memakai memori dan perencanaan untuk keputusan jangka panjang. Hasilnya adalah keseimbangan antara refleks dan strategi.

Contoh: robot vakum hybrid menghindari hambatan mendadak seperti hewan peliharaan yang melintas (reaktif), namun tetap mengikuti rute pembersihan yang direncanakan dan kembali ke area yang butuh perhatian lebih (deliberatif).

### Perbandingan ketiga arsitektur

| Kriteria | Reaktif | Deliberatif | Hybrid |
|---|---|---|---|
| **Waktu respons** | Cepat, berdasarkan aturan yang sudah ditentukan | Setelah penalaran dan perencanaan | Bervariasi tergantung situasi |
| **Memori** | Tidak memakai memori atau menyimpan informasi sebelumnya | Menyimpan memori untuk membangun dan meng-*update* model lingkungan | Memakai memori secara selektif untuk respons *real-time* dan perencanaan |
| **Kompleksitas** | Desain sederhana, fokus pada reaksi langsung | Kompleks: analisis, prediksi, dan pengambilan keputusan | Sedang hingga kompleks; menyeimbangkan kecepatan dan strategi |
| **Adaptabilitas** | Rendah, tidak bisa belajar atau menyesuaikan diri seiring waktu | Tinggi, lewat penalaran dan analisis kondisi yang berubah | Tinggi, menggabungkan reaksi cepat dan perilaku yang dipelajari |

### Cara membaca tabel

Trade-off utamanya bukan "bagus versus buruk", melainkan **kecepatan versus kedalaman penalaran**. Reaktif unggul saat keputusan harus instan dan lingkungan stabil. Deliberatif unggul saat keputusan butuh konteks dan kondisi berubah. Hybrid mencoba mengambil keduanya, dengan konsekuensi desain yang lebih rumit dan waktu respons yang tidak seragam.

Setiap jenis arsitektur bekerja paling efektif pada situasi tertentu. Pemahaman ini menjadi dasar untuk meninjau jenis-jenis agen AI, karena arsitektur yang mendasari sebuah agen menentukan bagaimana ia berperilaku.

## Summary

Arsitektur agentik dibagi menjadi reaktif, deliberatif, dan hybrid. Reaktif mengandalkan aturan langsung tanpa memori sehingga cepat tetapi tidak adaptif. Deliberatif menambahkan memori dan perencanaan sehingga lebih adaptif tetapi lebih lambat dan kompleks. Hybrid menggabungkan keduanya untuk menyeimbangkan kecepatan dengan strategi. Karena setiap arsitektur memiliki trade-off sendiri, pemilihan arsitektur harus disesuaikan dengan tingkat dinamika lingkungan dan kebutuhan kecepatan respons.
