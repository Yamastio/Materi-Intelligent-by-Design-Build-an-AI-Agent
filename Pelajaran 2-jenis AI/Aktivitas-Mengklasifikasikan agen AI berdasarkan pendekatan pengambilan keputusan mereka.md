---
title: "Aktivitas: Mengklasifikasikan Agen AI Berdasarkan Pendekatan Pengambilan Keputusan"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - ai-agents
  - agent-types
  - learning-activity
---

# Aktivitas: Mengklasifikasikan Agen AI Berdasarkan Pendekatan Pengambilan Keputusan

## Key Points

- Jenis aktivitas: **klasifikasi/mencocokkan** lima skenario dengan lima jenis agen AI.
- Tujuannya menguji kemampuan mengenali **pendekatan pengambilan keputusan** di balik deskripsi sistem, bukan menghafal nama jenis.
- Yang diklasifikasikan: agen refleks sederhana, refleks berbasis model, berbasis tujuan, berbasis utilitas, dan adaptif.
- Kunci penilaian bukan hanya jawaban benar, tetapi **alasan** yang menghubungkan ciri skenario dengan ciri jenis agen.
- Umpan balik berisi alasan singkat per skenario; skenario yang salah dapat dicoba ulang sampai kelima pasangan tepat.

## Notes

### Jenis dan tujuan aktivitas

Aktivitas ini berbentuk latihan **klasifikasi** — membaca deskripsi sebuah sistem, lalu menentukan jenis agen AI yang paling tepat untuknya. Materi menempatkannya sebagai praktik setelah pembahasan penerapan nyata, sehingga tujuannya bukan menambah konsep baru, melainkan menguji apakah pembaca dapat memetakan ciri perilaku sebuah sistem ke kategori agen yang sudah dipelajari.

Kompetensi yang diukur ada dua lapis: **pengenalan pola** (menemukan petunjuk seperti memori, perencanaan, penilaian opsi, atau pembelajaran) dan **justifikasi** (menjelaskan mengapa petunjuk itu mengarah ke jenis agen tertentu).

### Apa yang diklasifikasikan

Lima skenario harus dipasangkan dengan lima jenis agen berikut:

| Jenis agen | Petunjuk khas dalam skenario |
|---|---|
| Refleks sederhana | Aturan tetap, input saat ini, tanpa riwayat/konteks |
| Refleks berbasis model | Ada memori atau model keadaan yang menggabungkan input sensor terkini |
| Berbasis tujuan | Fokus mencapai target tertentu dan menyesuaikan rencana saat ada hambatan |
| Berbasis utilitas | Membandingkan banyak variabel lalu menghitung skor/nilai terbaik |
| Adaptif | Ada pembelajaran dari pengalaman yang mengubah perilaku seiring waktu |

### Langkah pengerjaan

1. Baca setiap skenario sampai selesai dan identifikasi **keputusan apa yang diambil sistem**.
2. Cari penanda kemampuan: memori, model internal, perencanaan tujuan, perbandingan trade-off, atau pembelajaran.
3. Cocokkan penanda tersebut dengan ciri jenis agen, lalu pilih satu jenis per skenario.
4. Periksa hasil terhadap kunci jawaban beserta alasannya.
5. Ulangi skenario yang belum tepat setelah memahami alasan kesalahannya.

### Skenario dan kunci jawaban

**Skenario 1 — Agen berbasis tujuan (*goal-based agent*).**
*Sistem pengiriman memilih rute yang menghindari lalu lintas dan cuaca buruk, lalu mengubah rute bila perlu agar paket tiba tepat waktu.* Sistem bekerja menuju objektif tertentu (ketepatan waktu) dan menyusun rencana untuk mencapainya, bukan sekadar bereaksi terhadap perubahan.

**Skenario 2 — Agen refleks sederhana (*simple reflex agent*).**
*Chatbot toko ritel memberi jawaban instan dan standar untuk pertanyaan jam operasional serta kebijakan pengembalian.* Jawaban mengikuti aturan kondisi–aksi yang sudah ditetapkan, tanpa mengambil detail dari interaksi sebelumnya.

**Skenario 3 — Agen berbasis utilitas (*utility-based agent*).**
*Platform belanja merekomendasikan produk dengan nilai keseluruhan terbaik dengan menilai ulasan, harga, waktu pengiriman, dan riwayat pengguna.* Agen membandingkan berbagai kemungkinan hasil dan menghitung nilai terbaik, bukan mengikuti satu aturan tetap.

**Skenario 4 — Agen adaptif (*learning/adaptive agent*).**
*Asisten digital mempelajari cara pengguna menulis email dan mengatur jadwal, lalu menyesuaikan saran serta mengotomatiskan tugas berdasarkan kebiasaan pengguna.* Perilakunya berubah seiring waktu karena pembelajaran dari pengalaman.

**Skenario 5 — Agen refleks berbasis model (*model-based reflex agent*).**
*Robot gudang menavigasi rintangan memakai lokasi saat ini dan peta tersimpan dari posisi rak terbaru.* Keputusan dibuat dari lebih dari sekadar situasi saat ini: input sensor digabung dengan model keadaan internal.

### Cara kerja umpan balik dan percobaan ulang

Setiap jawaban yang belum tepat memunculkan petunjuk yang mengarahkan perhatian ke ciri pembeda, misalnya:

- Skenario 1: apakah sistem hanya bereaksi terhadap perubahan, atau benar-benar bekerja menuju suatu objektif?
- Skenario 2: apakah chatbot memakai aturan dan kondisi tetap, atau mengambil detail dari interaksi sebelumnya?
- Skenario 3: apakah agen membandingkan berbagai kemungkinan hasil, atau hanya mengikuti satu aturan tetap?
- Skenario 4: apakah agen meng-update cara merespons seiring waktu, atau tetap memakai aturan yang sama?
- Skenario 5: apakah robot memutuskan berdasarkan lebih dari sekadar situasi saat ini?

Setelah jawaban benar, pembaca menekan **KIRIM**; bila salah, **IKUTI LAGI** memungkinkan percobaan ulang. Karena kelima jenis agen dibedakan oleh kombinasi kemampuan, latihan ini melatih pembacaan cermat terhadap detail kecil dalam deskripsi sistem.

## Summary

Aktivitas ini adalah latihan klasifikasi lima skenario ke lima jenis agen AI, dengan penekanan pada penalaran di balik pilihan. Pembaca diminta menemukan penanda kemampuan dalam deskripsi sistem — memori, perencanaan, penilaian trade-off, atau pembelajaran — lalu mencocokkannya dengan ciri jenis agen. Umpan balik berupa alasan singkat menjelaskan mengapa sebuah jawaban benar, dan percobaan ulang membantu memperbaiki kesalahan klasifikasi. Intinya, aktivitas menguji pemahaman konseptual, bukan hafalan nama.
