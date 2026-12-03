---
title: "Jenis-Jenis Agen AI"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - agent-types
  - ai-agents
---

# Jenis-Jenis Agen AI

## Key Points

- Agen AI dibedakan terutama oleh **cara memproses informasi dan mengambil keputusan**.
- Lima jenis utama: refleks sederhana, refleks berbasis model, berbasis tujuan, berbasis utilitas, dan adaptif.
- Perbedaannya terletak pada ada/tidaknya model internal, evaluasi tujuan, pertimbangan *trade-off*, dan pembelajaran dari pengalaman.
- Sebagian agen mengikuti pola tetap dan merespons input secara langsung; sebagian lain menalar lebih dulu.
- Memahami perbedaan ini memungkinkan perancangan agen yang efektif di berbagai lingkungan.

## Notes

### Sumbu pembeda

Materi membuka dengan satu gagasan kunci: semua agen AI memproses input dan menghasilkan keputusan, tetapi **mekanisme di balik keputusan itu berbeda**. Perbedaannya bisa dipetakan pada beberapa kemampuan:

- **Pola tetap + respons langsung** — keputusan diambil dari aturan yang sudah diprogram.
- **Model internal** — agen menyimpan gambaran keadaan dunia dan memakainya untuk menafsirkan input.
- **Evaluasi tujuan** — agen menilai tindakan berdasarkan seberapa jauh tindakan itu mendekatkan diri ke target.
- **Pertimbangan trade-off** — agen membandingkan kualitas beberapa opsi, bukan hanya menerima opsi pertama yang mencapai tujuan.
- **Pembelajaran dari pengalaman** — agen mengubah perilakunya berdasarkan umpan balik dan data baru.

Kelima kemampuan itu tidak harus dimiliki sekaligus. Justru kombinasi yang berbeda menghasilkan jenis agen yang berbeda, dengan kekuatan dan keterbatasan masing-masing.

### Gambaran lima jenis agen

Grafik dalam materi menampilkan lima jenis agen AI sebagai satu keluarga konsep: agen refleks sederhana, agen refleks berbasis model, agen berbasis tujuan, agen berbasis utilitas, dan agen adaptif. Alih-alih digambarkan sebagai lima kotak terpisah tanpa hubungan, kelimanya disusun sebagai spektrum yang bergerak dari perilaku paling sederhana menuju perilaku paling fleksibel.

| Jenis agen | Dasar pengambilan keputusan |
|---|---|
| Refleks sederhana | Aturan kondisi–tindakan atas input saat ini, tanpa memori |
| Refleks berbasis model | Aturan ditambah model internal/keadaan yang tersimpan |
| Berbasis tujuan | Perencanaan untuk mencapai tujuan tertentu |
| Berbasis utilitas | Perencanaan ditambah penilaian nilai/utilitas tiap opsi |
| Adaptif | Pembelajaran dari pengalaman sehingga perilaku berubah seiring waktu |

### Mengapa pembedaan ini penting

Klasifikasi ini bukan sekadar taksonomi akademis. Dalam praktik, jenis agen menentukan:

- **Seberapa banyak konteks** yang bisa dipertahankan agen antar-interaksi.
- **Seberapa fleksibel** agen menghadapi situasi yang tidak ada dalam aturan awal.
- **Seberapa besar biaya komputasi** yang dibutuhkan untuk mempertahankan keadaan internal atau model utilitas.
- **Seberapa cocok** agen untuk lingkungan yang stabil versus lingkungan yang dinamis.

Karena itu, memahami kelima jenis agen menjadi bekal untuk memilih desain yang sesuai, bukan memaksakan satu pendekatan untuk semua masalah.

## Summary

Agen AI tidak bekerja dengan satu cara tunggal. Lima jenis utama — refleks sederhana, refleks berbasis model, berbasis tujuan, berbasis utilitas, dan adaptif — membentuk spektrum dari respons berbasis aturan hingga pembelajaran dari pengalaman. Perbedaannya terletak pada penggunaan model internal, perencanaan tujuan, penilaian trade-off, dan kemampuan beradaptasi. Dengan memahami spektrum ini, perancang dapat memilih jenis agen yang paling sesuai dengan tingkat kompleksitas tugas dan dinamika lingkungannya.
