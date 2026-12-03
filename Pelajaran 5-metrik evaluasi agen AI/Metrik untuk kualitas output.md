---
title: "Metrik untuk kualitas output"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - kualitas-output
  - metrik-evaluasi
  - akurasi
---

# Metrik untuk kualitas output

## Key Points

- Kualitas output berfokus pada seberapa baik agen menghasilkan jawaban yang benar, relevan, dan sesuai harapan pengguna.
- Empat metrik utama: **keberhasilan pengguna** (*user success*), **akurasi** (*accuracy*), **presisi** (*precision*), **recall**.
- **Presisi** peduli pada kualitas prediksi positif; **recall** peduli pada kelengkapan menemukan kasus positif.
- Presisi memakai positif palsu (*false positive*), recall memakai negatif palsu (*false negative*).
- Angka tinggi belum tentu berarti baik: akurasi 98% tetap bisa menyembunyikan buruknya deteksi kelas minoritas.

## Notes

### Ringkasan metrik

| Metrik | Apa yang diukur | Rumus |
|---|---|---|
| **Keberhasilan pengguna** (*user success*) | Persentase pengguna yang berhasil mencapai tujuan mereka saat berinteraksi dengan agen. | (Tugas berhasil ÷ Total tugas yang dicoba) × 100 |
| **Akurasi** (*accuracy*) | Sejauh mana jawaban atau prediksi agen tepat secara keseluruhan. | (Jumlah prediksi benar ÷ Total prediksi) × 100 |
| **Presisi** (*precision*) | Kualitas prediksi positif: berapa banyak item berlabel positif yang benar-benar positif. | TP ÷ (TP + FP) |
| **Recall** | Kemampuan agen mengenali semua kasus positif yang sebenarnya. | TP ÷ (TP + FN) |

Keterangan: TP = positif nyata (*true positive*), FP = positif palsu (*false positive*), FN = negatif palsu (*false negative*).

### Keberhasilan pengguna (*user success*)

Mengukur persentase pengguna yang berhasil mencapai tujuan mereka saat berinteraksi dengan agen AI — jadi sudut pandangnya adalah hasil akhir bagi pengguna, bukan performa teknis.

Contoh: agen pemesanan janji temu berhasil membantu 85 dari 100 pengguna menjadwalkan janji yang mereka inginkan.

(85 ÷ 100) × 100 = **85%**

Tingkat keberhasilan pengguna yang tinggi menunjukkan agen efektif membantu pengguna melakukan apa yang mereka minta.

### Akurasi (*accuracy*)

Mengukur ketepatan jawaban atau prediksi secara keseluruhan, dengan membandingkan berapa banyak dari total respons yang tepat.

Contoh: agen memproses 10.000 email dan berhasil mengklasifikasikan 9.800 di antaranya dengan benar sebagai spam atau bukan spam.

(9.800 ÷ 10.000) × 100 = **98%**

Skor ini menggambarkan ketepatan keseluruhan, tetapi **tidak** menggambarkan seberapa baik agen mendeteksi spam secara spesifik. Akurasi tinggi menandakan agen sebagian besar bekerja sesuai tujuan; akurasi rendah menandakan ada masalah pada output. Inilah alasan akurasi perlu dilengkapi presisi dan recall.

### Presisi (*precision*)

Mengukur kualitas prediksi positif: berapa banyak item yang ditandai agen sebagai positif ternyata benar-benar positif. "Positif" berarti agen mendeteksi sesuatu itu benar — misalnya email adalah spam, produk punya cacat, atau pasien mengidap penyakit.

Contoh: agen menandai 100 email sebagai spam, tetapi 20 di antaranya sebenarnya bukan spam. Berarti 80 positif nyata dan 20 positif palsu.

80 ÷ (80 + 20) = **0,8**

Presisi tinggi penting karena positif palsu — agen keliru menandai sesuatu sebagai positif — dapat menimbulkan hasil yang merugikan atau berbahaya.

### Recall

Mengukur kemampuan agen menemukan semua kasus positif yang sebenarnya. Recall menunjukkan berapa banyak dari total kasus positif yang berhasil dikenali.

Contoh: dataset berisi 100 email yang benar-benar spam. Agen mengenali 95 dengan benar dan melewatkan 5 (negatif palsu), sehingga mampu mengidentifikasi 95% dari total email spam yang ditargetkan.

95 ÷ (95 + 5) = **0,95**

Recall tinggi penting karena negatif palsu — gagal mendeteksi penyakit pada hasil pemindaian medis atau gagal mengenali ancaman pada sistem keamanan — bisa berakibat berbahaya, mahal, atau sama sekali tidak dapat diterima.

### Presisi vs recall

Keduanya dihitung dari nilai yang serupa (positif nyata, positif palsu, negatif palsu), tetapi menyoroti bagian berbeda dari proses prediksi:

| Aspek | Presisi | Recall |
|---|---|---|
| Pertanyaan inti | Dari yang **ditandai positif**, berapa yang benar-benar positif? | Dari yang **benar-benar positif**, berapa yang berhasil ditemukan? |
| Kesalahan yang ditekan | Positif palsu | Negatif palsu |
| Naik berarti | Agen makin jarang salah tuduh | Agen makin jarang melewatkan kasus |

## Summary

Kualitas output menilai seberapa benar dan berguna hasil agen, dan diukur dengan empat metrik. Keberhasilan pengguna menghitung persentase pengguna yang mencapai tujuannya — misalnya 85 dari 100 pengguna berhasil, atau 85%. Akurasi menghitung proporsi prediksi yang benar secara keseluruhan, misalnya 9.800 dari 10.000 email atau 98%, tetapi tidak menunjukkan performa pada kelas tertentu. Presisi menghitung TP ÷ (TP + FP) dan menekan positif palsu, sementara recall menghitung TP ÷ (TP + FN) dan menekan negatif palsu. Karena presisi dan recall menyoroti sisi berbeda dari proses prediksi, keduanya perlu dibaca bersama agar penilaian kualitas output tidak menyesatkan.
