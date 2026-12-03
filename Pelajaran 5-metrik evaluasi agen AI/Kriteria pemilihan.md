---
title: "Kriteria pemilihan"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - kriteria-pemilihan
  - metrik-evaluasi
---

# Kriteria pemilihan

## Key Points

- Dengan banyaknya metrik, memilih yang tepat bergantung pada **tujuan evaluasi**.
- Tiga kriteria: **tujuan utama agen AI**, **dampak dari berbagai jenis error**, **kebutuhan dan ekspektasi pengguna**.
- Metrik yang dipilih harus mencerminkan tugas yang memang dirancang untuk agen, bukan metrik yang populer.
- Jenis error paling merugikan menentukan prioritas antara presisi, recall, atau akurasi.
- Dua agen dengan kualitas teknis setara bisa memerlukan prioritas metrik yang sangat berbeda.

## Notes

### Tiga kriteria pemilihan

| Kriteria | Pertanyaan pemandu | Implikasi pada metrik |
|---|---|---|
| **Tujuan utama agen AI** | Apa yang didesain untuk dilakukan agen: menjawab pertanyaan, merekomendasikan produk, mendeteksi penipuan, atau menjadwalkan janji temu? | Metrik harus langsung merefleksikan cara agen menyelesaikan tugas yang dirancang untuknya. |
| **Dampak dari berbagai jenis error** | Error mana yang paling merugikan: positif palsu, negatif palsu, atau keduanya? | Menentukan apakah memprioritaskan presisi, recall, atau akurasi. |
| **Kebutuhan dan ekspektasi pengguna** | Apa yang paling penting bagi pengguna: kecepatan, kejelasan, atau konsistensi? | Metrik seperti latensi dan skor kepuasan membantu menyelaraskan agen dengan situasi nyata. |

Pada kriteria kedua, materi memberi contoh: dalam diagnosis medis, melewatkan suatu kondisi (negatif palsu) bisa lebih berbahaya daripada memberikan alarm yang keliru (positif palsu). Perbedaan konsekuensi inilah yang menggeser prioritas dari presisi ke recall.

### Dua agen sebagai pembanding

**Agen A — penanda benda berbahaya dalam bagasi di pemeriksaan keamanan bandara.** Agen ini memindai dan menandai barang yang berpotensi berbahaya atau dilarang di bagasi penumpang, sehingga membantu meningkatkan keselamatan dan efisiensi pemeriksaan. Tujuannya adalah keamanan, sehingga keberhasilan bergantung pada kemampuannya mencegah ancaman terlewat.

**Agen B — rekomendasi lagu di platform streaming.** Agen ini menyusun dan menyesuaikan playlist berdasarkan kebiasaan mendengarkan, preferensi, dan suasana hati pengguna, sehingga dapat meningkatkan *engagement* serta kepuasan. Tujuannya adalah pengalaman pengguna.

### Perbandingan pemilihan metrik

| Kriteria | Agen A: pemindai keamanan bandara | Agen B: agen rekomendasi musik |
|---|---|---|
| **Tujuan utama agen** | Harus mengenali dan menandai barang berbahaya atau terlarang. Karena tujuannya keamanan, tidak boleh ada ancaman yang terlewat. Prioritas: **recall, kepatuhan tugas, latensi**. | Harus memberi playlist personal dan menyenangkan, selaras dengan preferensi serta kebiasaan mendengarkan. Tujuannya kepuasan dan *engagement*. Prioritas: **keberhasilan pengguna**. |
| **Dampak berbagai jenis error** | Melewatkan objek mencurigakan (negatif palsu) jauh lebih berbahaya daripada alarm palsu. Karena itu dipakai **recall**; skor recall tinggi selalu lebih baik meskipun menimbulkan lebih banyak positif palsu. | Salah jalur rekomendasi dianggap berisiko rendah; *mismatch* sesekali tidak masalah asalkan pengalaman tetap memikat. **Presisi dan recall** tetap dilihat, tetapi bukan prioritas utama. |
| **Kebutuhan dan harapan pengguna** | Traveler mengharapkan pemeriksaan cepat, konsisten, dan akurat tanpa keterlambatan. Metrik: **latensi, waktu aktif, rasio error, kepatuhan tugas, keberhasilan pengguna**. | Pengguna mengharapkan pengalaman mulus, rekomendasi terasa segar dan tidak berulang. Metrik: **keberhasilan pengguna**, agar pengguna menemukan lagu yang dicari atau yang mungkin disukai. |

### Pelajaran dari perbandingan

Agen A harus memprioritaskan keamanan dan reliabilitas, sehingga kepatuhan tugas dan recall menjadi sangat penting. Agen B berfokus pada pengalaman pengguna dan keberagaman rekomendasi, sehingga keberhasilan pengguna menjadi penting. Keduanya bisa saja "akurat" secara umum, tetapi metrik yang paling menentukan keberhasilan berbeda. Memilih metrik yang tepat memungkinkan setiap agen dinilai secara adil dan efektif sesuai tujuan uniknya.

### Konsekuensi praktis

Kriteria ini bukan daftar yang harus dipenuhi berurutan, melainkan tiga sudut pandang yang saling mengoreksi. Tujuan agen menunjukkan metrik inti; analisis dampak error menunjukkan di mana bobot harus digeser; ekspektasi pengguna menambahkan metrik pengalaman yang tidak tertangkap metrik teknis.

## Summary

Memilih metrik evaluasi berarti menyesuaikannya dengan konteks agen, dan materi menyediakan tiga kriteria: tujuan utama agen, dampak berbagai jenis error, serta kebutuhan dan ekspektasi pengguna. Tujuan agen menentukan metrik inti; dampak error menentukan apakah presisi, recall, atau akurasi yang diprioritaskan; ekspektasi pengguna menambahkan metrik seperti latensi dan kepuasan. Perbandingan dua agen memperjelas hal ini: pemindai keamanan bandara memprioritaskan recall, kepatuhan tugas, dan latensi karena negatif palsu berbahaya, sedangkan agen rekomendasi musik memprioritaskan keberhasilan pengguna karena tujuannya kepuasan dan engagement. Metrik yang tepat membuat setiap agen dinilai secara adil sesuai tujuannya.
