---
title: "Metrik untuk ketertelusuran"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - ketertelusuran
  - metrik-evaluasi
---

# Metrik untuk ketertelusuran

## Key Points

- Ketertelusuran berfokus pada seberapa baik agen mengikuti langkah-langkah dan menggunakan alat saat menyelesaikan tugas.
- Dua metrik utama: **penggunaan alat** (*tool usage*) dan **kepatuhan tugas** (*task compliance*).
- **Penggunaan alat** mengukur ketepatan memilih alat dan kemampuan memasukkan hasilnya ke dalam output.
- **Kepatuhan tugas** mengukur kedekatan urutan tindakan agen dengan urutan tugas yang seharusnya.
- Keduanya menilai *proses*, bukan benar-salahnya jawaban akhir.

## Notes

### Ringkasan metrik

| Metrik | Apa yang diukur | Catatan / contoh |
|---|---|---|
| **Penggunaan alat** (*tool usage*) | Seberapa efektif agen memilih alat yang tepat untuk sebuah tugas dan memakai alat tersebut untuk memasukkan hasil secara akurat ke dalam output. | Tiga dimensi penilaian: pemilihan alat yang tepat, keberhasilan penggunaan alat, dan output yang bermakna. |
| **Kepatuhan tugas** (*task compliance*) | Seberapa dekat urutan tindakan yang dijalankan agen dengan urutan tugas yang seharusnya. | Memeriksa apakah agen mengikuti urutan, melewatkan tugas penting, atau menambahkan langkah yang tidak relevan/tidak diizinkan. |

### Penggunaan alat (*tool usage*)

Metrik ini menilai apakah agen memilih alat yang tepat, memakainya dengan benar, dan benar-benar mengolah hasil alat tersebut menjadi bagian dari jawabannya. Tiga hal yang dievaluasi:

1. **Pemilihan alat yang tepat** — apakah agen memilih sumber yang sesuai untuk tugasnya.
2. **Keberhasilan penggunaan alat** — apakah pemanggilan alat berhasil dan parameternya wajar.
3. **Output yang bermakna** — apakah hasil alat diintegrasikan ke dalam respons, bukan sekadar dipanggil lalu diabaikan.

Contoh: seorang developer meminta agen mengambil data harga saham terbaru sebuah perusahaan. Developer memeriksa apakah agen memilih alat yang tepat — misalnya mesin pencari atau API data finansial — lalu memakai kueri yang relevan dan rapi, serta benar-benar memasukkan hasil yang diperoleh ke dalam responsnya.

Skor penggunaan alat akan turun jika agen memakai alat yang salah, menulis kueri yang kurang jelas, atau menyampaikan hasil dengan keliru. Sebaliknya, agen yang mampu memakai alat secara efektif dan akurat dapat menangani tugas yang lebih kompleks serta mengakses informasi terbaru atau dari luar, sehingga kegunaannya jauh lebih besar.

### Kepatuhan tugas (*task compliance*)

Metrik ini membandingkan *urutan tindakan aktual* agen dengan *urutan langkah yang diharapkan*. Tiga bentuk penyimpangan yang diperiksa:

- Melewatkan langkah atau tugas penting.
- Menukar urutan langkah.
- Menambahkan langkah yang tidak relevan atau tidak diizinkan.

Contoh: agen belanja diberi tugas melakukan pemesanan. Urutan yang diharapkan mencakup mencari produk yang dibutuhkan, memilih produk, menambahkannya ke keranjang, lalu menyelesaikan checkout. Evaluasi dilakukan dengan menganalisis apakah agen mengikuti urutan tersebut dengan benar — tanpa melewatkan, menukar urutan, atau menambahkan langkah yang tidak perlu — serta memastikan urutannya sesuai dengan tugas yang diharapkan.

### Mengapa dua metrik ini berpasangan

Penggunaan alat menjawab "apakah agen memakai sarana yang benar dengan cara yang benar", sedangkan kepatuhan tugas menjawab "apakah agen berada di jalur yang benar dari awal sampai akhir". Agen bisa memakai alat dengan benar namun tetap menyimpang dari prosedur, atau mengikuti prosedur dengan rapi namun memilih alat yang salah. Karena itu keduanya dipakai bersama untuk menilai ketertelusuran secara utuh.

## Summary

Ketertelusuran menilai seberapa jelas dan dapat ditelusuri tindakan agen AI, dan diukur dengan dua metrik. Penggunaan alat (*tool usage*) mengukur seberapa efektif agen memilih alat yang tepat serta memasukkan hasilnya secara akurat ke dalam output — dinilai dari pemilihan alat, keberhasilan pemakaian, dan kebermaknaan output. Kepatuhan tugas (*task compliance*) mengukur seberapa dekat urutan tindakan agen dengan urutan tugas yang diharapkan, dengan memeriksa langkah yang terlewat, urutan yang tertukar, dan langkah tambahan yang tidak relevan. Bersama-sama, keduanya menunjukkan apakah agen menyelesaikan tugas dengan cara yang benar, bukan hanya menghasilkan jawaban yang tampak benar.
