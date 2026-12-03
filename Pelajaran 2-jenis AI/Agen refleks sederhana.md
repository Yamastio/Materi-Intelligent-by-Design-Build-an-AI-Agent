---
title: "Agen Refleks Sederhana"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - agent-types
  - simple-reflex-agent
---

# Agen Refleks Sederhana

## Key Points

- **Agen refleks sederhana** (*simple reflex agent*) bertindak hanya berdasarkan input saat ini.
- Mekanismenya berupa aturan **kondisi–tindakan** tanpa memori dan tanpa keadaan internal.
- Agen beroperasi dalam *feedback loop* yang ketat: deteksi kondisi → langsung terpicu → memberi respons.
- Kekuatannya adalah **kecepatan**; kelemahannya adalah **tidak ada adaptabilitas**.
- Cocok untuk tugas yang dapat diprediksi dan berulang; tidak memadai saat konteks dinamis dibutuhkan.

## Notes

### Definisi dan mekanisme

Agen refleks sederhana adalah agen yang bertindak hanya berdasarkan input saat ini, menggunakan aturan kondisi–tindakan tanpa memori atau keadaan internal. Karena tidak menyimpan apa pun, agen ini tidak bisa membandingkan situasi sekarang dengan situasi sebelumnya; ia hanya mencocokkan kondisi yang terdeteksi dengan aturan yang sudah diprogram, lalu menjalankan tindakan yang sesuai.

Pola kerjanya berupa *feedback loop* yang ketat. Begitu kondisi tertentu terdeteksi, agen langsung terpicu dan bekerja memberikan respons. Kecepatan ini datang dari kesederhanaannya: tidak ada proses penalaran panjang, tidak ada perencanaan, dan tidak ada pembaruan model dunia.

### Diagram arsitektur

Diagram pada materi memperlihatkan alur linear yang ringkas:

1. **Persepsi dan penanganan input** — agen menangkap kondisi dari lingkungan.
2. **Penalaran dan pengambilan keputusan berdasarkan aturan tetap** — kondisi dicocokkan dengan aturan yang sudah ada.
3. **Menghasilkan output/tindakan** — respons dijalankan.

Tidak ada komponen memori di antara tahap-tahap tersebut. Inilah yang membedakannya dari agen refleks berbasis model.

### Contoh: chatbot jam operasional

Sebuah chatbot sederhana menerima pertanyaan, *"Jam operasional perusahaan Anda kapan?"* Dengan aturan tetap, chatbot menjawab: *"Kami buka dari jam 9 pagi sampai 5 sore, Senin sampai Jumat."*

Chatbot ini hanya bereaksi pada input saat ini. Ia tidak mengingat interaksi sebelumnya dan tidak memiliki kesadaran akan konteks yang lebih luas — misalnya tidak tahu bahwa pengguna tadi sudah menanyakan hal lain, atau bahwa hari ini libur nasional. Agen seperti ini cocok untuk tugas yang dapat diprediksi dan berulang, tetapi tidak bisa beradaptasi atau mengingat apa pun setelah percakapan selesai.

### Karakteristik

| Karakteristik | Penjelasan |
|---|---|
| **Reaktif** | Merespons langsung input sensor saat ini, tanpa mengambil pengalaman masa lalu atau menyesuaikan hasil di masa depan |
| **Cakupan terbatas** | Cocok untuk tugas sederhana di lingkungan yang dapat diprediksi dengan pola sebab-akibat yang jelas |
| **Respons cepat** | Keputusan dibuat cepat hanya berdasarkan keadaan saat ini sehingga dapat bereaksi segera |
| **Kurang adaptabilitas** | Tidak mampu belajar dari pengalaman atau menyesuaikan diri dengan situasi baru, sehingga kurang efektif di lingkungan dinamis |

### Kapan berguna — dan kapan tidak

Agen refleks sederhana cocok untuk tugas dasar di lingkungan yang stabil, seperti menjawab kueri tertentu yang sudah dikenal. Namun, agen ini bisa gagal ketika input membawa konteks dinamis. Contohnya: *"Saya ingin mengembalikan sepatu biru yang dibeli kemarin."* Permintaan ini mengandung rujukan ke produk tertentu, warna, dan waktu pembelian — informasi yang perlu dilacak, bukan sekadar dicocokkan dengan aturan.

Dalam kasus seperti itu, mengandalkan input saat ini saja tidak cukup. Di sinilah agen refleks berbasis model dibutuhkan, karena agen tersebut mampu mempertahankan informasi antar-interaksi.

## Summary

Agen refleks sederhana adalah jenis agen paling dasar: ia memetakan kondisi saat ini ke tindakan melalui aturan tetap, tanpa memori maupun model internal. Keunggulannya adalah respons instan dan desain yang sederhana; keterbatasannya adalah ketiadaan pembelajaran dan adaptasi. Agen ini tepat dipakai untuk tugas berulang di lingkungan stabil, tetapi akan kesulitan begitu tugas menuntut pemahaman konteks yang terbawa dari waktu ke waktu.
