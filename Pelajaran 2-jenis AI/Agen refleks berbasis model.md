---
title: "Agen Refleks Berbasis Model"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - agent-types
  - model-based-reflex-agent
---

# Agen Refleks Berbasis Model

## Key Points

- **Agen refleks berbasis model** (*model-based reflex agent*) memakai persepsi saat ini **dan** informasi tersimpan.
- Informasi tersebut dipakai untuk meng-*update* model internal tentang dunia, lalu memilih tindakan.
- Keunggulan utamanya: mampu memantau perubahan sepanjang waktu dan tetap bekerja meski informasi tidak lengkap.
- Biayanya berupa **overhead komputasi** untuk memelihara dan memperbarui keadaan internal.
- Agen ini masih reaktif — belum merencanakan atau mengoptimalkan tujuan masa depan.

## Notes

### Definisi dan mekanisme

Beberapa situasi menuntut agen yang bisa memantau perubahan seiring waktu, mempertahankan *awareness*, dan tetap merespons secara efektif meski informasi yang tersedia tidak lengkap. Agen refleks berbasis model dirancang untuk kebutuhan itu.

Agen ini menggunakan persepsi saat ini **plus** informasi yang tersimpan untuk memperbarui model internal tentang dunia, lalu memilih tindakan berdasarkan model tersebut. Model internal inilah yang membedakannya dari agen refleks sederhana: agen tidak hanya tahu "apa yang terjadi sekarang", tetapi juga "apa yang sudah terjadi" dan "bagaimana keadaan itu saling terkait".

Karena memiliki model, agen bisa membuat keputusan yang lebih baik bahkan ketika sebagian informasi tidak tersedia, serta menyesuaikan responsnya lebih tepat terhadap kondisi yang berubah.

### Diagram arsitektur

Diagram pada materi menunjukkan alur yang mirip agen refleks sederhana, tetapi dengan satu komponen tambahan:

1. **Persepsi dan penanganan input** — menangkap kondisi terkini.
2. **Memori** — menyimpan keadaan sebelumnya dan menjadi bahan pembaruan model internal.
3. **Penalaran dan pengambilan keputusan berdasarkan aturan tetap** — aturan dijalankan dengan mempertimbangkan model, bukan hanya input mentah.
4. **Tindakan/output** — respons dijalankan dan hasilnya memperkaya keadaan berikutnya.

Perhatikan bahwa keputusan tetap berbasis aturan tetap. Yang berubah adalah konteks yang dipakai saat aturan diterapkan.

### Contoh: chatbot pengembalian produk

Bayangkan chatbot pada materi sebelumnya, tetapi kini mampu memantau input pengguna sepanjang satu sesi. Ketika pengguna meminta mengembalikan produk, chatbot merespons: *"Bisa berikan nomor pesananmu?"* Setelah nomor diterima, chatbot mengambil detail yang relevan dan memakainya untuk melanjutkan interaksi atau memproses pengembalian.

Kemampuan menautkan permintaan awal dengan detail yang diberikan belakangan inilah nilai utama model internal. Tanpa memori, agen hanya akan melihat potongan-potongan input yang terpisah.

### Karakteristik

| Karakteristik | Penjelasan |
|---|---|
| **Model internal** | Mempertahankan model untuk memantau perubahan dan memprediksi keadaan di masa depan |
| **Pemahaman kontekstual** | Menggabungkan input saat ini dengan data historis agar respons lebih akurat |
| **Overhead komputasi** | Membutuhkan banyak sumber daya untuk memelihara dan memperbarui keadaan internal |
| **Kinerja lebih baik** | Lebih unggul dibanding agen refleks sederhana di lingkungan kompleks atau tidak pasti |

### Kapan berguna

Agen ini berguna ketika sistem tidak bisa mendeteksi semuanya sekaligus atau ketika informasi datang secara bertahap. Dalam obrolan dukungan, misalnya, pengguna bisa menyampaikan detail lewat beberapa pesan terpisah. Agen melacak apa yang sudah dikatakan dan memakai memori itu untuk melanjutkan percakapan secara relevan, sehingga tetap menangani gangguan atau input tidak lengkap tanpa kehilangan konteks.

### Keterbatasan

Dibanding agen refleks sederhana, agen berbasis model lebih memahami lingkungan dan lebih tahan menghadapi ketidakpastian. Namun, ia **tetap reaktif**: tidak merencanakan langkah dan tidak mengoptimalkan pencapaian tujuan di masa depan. Keterbatasan inilah yang membuka jalan bagi agen berbasis tujuan.

## Summary

Agen refleks berbasis model menambahkan memori dan model internal ke atas mekanisme refleks. Dengan melacak keadaan dari waktu ke waktu, agen dapat memahami konteks, menangani informasi yang datang bertahap, dan merespons lebih akurat dibanding agen refleks sederhana. Harganya adalah kompleksitas komputasi dan pemeliharaan model. Meski demikian, agen ini belum mampu merencanakan; ia hanya bereaksi dengan konteks yang lebih kaya.
