---
title: "Agen AI versus Sistem AI Tradisional"
date: 2026-12-02
tags:
  - learning
  - ibm-skill-build
  - artificial-intelligence
  - ai-agents
---

# Agen AI versus Sistem AI Tradisional

## Key Points

- **Sistem AI tradisional**: menjalankan tugas sempit berdasarkan aturan tetap atau model statistik, tidak bisa bertindak mandiri.
- **Asisten AI**: jenis sistem AI tradisional yang merespons *prompt* pengguna; contoh: Siri, Alexa, ChatGPT.
- **Agen AI**: bertindak secara mandiri untuk mencapai tujuan, tanpa perlu arahan terus-menerus dari pengguna.
- Perbedaan utama: **otonomi**, **penggunaan alat eksternal**, **kemampuan beradaptasi**, dan **orientasi tujuan**.
- Asisten AI = pola *prompt → respons → prompt → respons* (interaksi berkelanjutan).
- Agen AI = cukup satu *prompt* awal, kemudian agen bekerja sendiri hingga tujuan tercapai.
- Agen AI dibangun di atas LLM (*Large Language Model*), namun memiliki kemampuan perencanaan dan eksekusi mandiri.
- Agen AI mendukung **memori persisten**: mengingat tindakan sebelumnya untuk memperbaiki keputusan di masa depan.

## Notes

### Sistem AI Tradisional

- Program perangkat lunak yang menggunakan algoritma atau model statistik untuk tugas tertentu.
- Dirancang untuk ruang lingkup yang **sempit dan terdefinisi**: merespons kueri, konversi ucapan ke teks, pengenalan gambar, dll.
- Tidak mampu merencanakan, beradaptasi, atau mengambil keputusan secara mandiri.
- Hanya bekerja sesuai batasan yang sudah diprogramkan.

### Asisten AI

- Merupakan bagian dari sistem AI tradisional.
- Menggunakan LLM agar bisa memahami perintah dalam bahasa alami.
- Bergantung pada *prompt* pengguna untuk setiap tindakan — interaksinya bersifat reaktif.
- Dapat ditingkatkan melalui:
  - **Prompt tuning**: menyesuaikan model agar cocok untuk tugas tertentu.
  - **Fine-tuning**: melatih model dengan contoh spesifik agar makin baik pada tugas berulang.
- Contoh: Siri, Alexa, ChatGPT.

### Agen AI

- Bertindak **secara mandiri** untuk mencapai sebuah tujuan.
- Dibangun di atas LLM, namun mampu merancang alur kerja sendiri.
- Hanya membutuhkan satu *prompt* awal (berupa tujuan), kemudian:
  - Memecah tujuan menjadi sub-tugas.
  - Menggunakan alat dan sumber data eksternal.
  - Mengambil keputusan secara mandiri berdasarkan penalaran.
- Mendukung **memori persisten**: belajar dari tindakan sebelumnya.
- Contoh skenario: merencanakan liburan keluarga — agen memilih penerbangan, memesan hotel, mengatur transportasi, memperbarui kalender, dan melakukan pemesanan ulang jika rencana berubah.

### Perbandingan: Sistem AI Tradisional & Asisten AI vs. Agen AI

| Aspek | Sistem AI Tradisional & Asisten AI | Agen AI |
|---|---|---|
| **Otonomi** | Merespons *prompt*, butuh input manusia untuk bertindak | Bertindak mencapai tujuan tanpa arahan terus-menerus |
| **Penggunaan alat** | Bekerja dalam dataset/model yang sudah ditentukan | Aktif menggunakan alat dan sumber informasi eksternal |
| **Kemampuan beradaptasi** | Mengikuti logika atau aturan tetap | Beradaptasi dengan kondisi yang berubah |
| **Orientasi tujuan** | Menjalankan tugas terpisah tanpa objektif jangka panjang | Mengenali dan menyelesaikan tugas kompleks secara menyeluruh |

## Summary

Sistem AI tradisional dan asisten AI dirancang untuk merespons perintah pengguna secara reaktif — mereka hanya bekerja jika ada instruksi eksplisit dan tidak mampu bertindak di luar batasan yang telah diprogramkan. Sebaliknya, agen AI mampu bekerja secara mandiri: cukup diberi satu tujuan di awal, lalu agen akan merencanakan, mengambil keputusan, menggunakan alat eksternal, dan menyelesaikan tugas dari awal hingga akhir tanpa intervensi terus-menerus dari pengguna. Perbedaan mendasar keduanya terletak pada otonomi, fleksibilitas, dan kemampuan berorientasi tujuan — menjadikan agen AI solusi yang jauh lebih powerful untuk tugas-tugas yang kompleks dan dinamis.
