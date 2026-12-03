---
title: "Aktivitas: Mengidentifikasi metrik evaluasi yang tepat"
date: 2026-12-03
tags:
  - learning
  - ibm-skill-build
  - aktivitas
  - metrik-evaluasi
---

# Aktivitas: Mengidentifikasi metrik evaluasi yang tepat

## Key Points

- Jenis aktivitas: latihan **pilihan ganda berbasis skenario** dengan lima kasus nyata.
- Tujuan: mencocokkan skenario dengan metrik evaluasi yang paling sesuai.
- Jumlah jawaban bervariasi: ada soal yang meminta **dua** pilihan dan ada yang meminta **tiga**.
- Umpan balik diberikan setelah jawaban dikirim; jika salah, peserta memilih **COBA LAGI**.
- Setiap skenario menguji satu aspek berbeda: ketertelusuran, kualitas output, recall, dan efisiensi operasional.

## Notes

### Bentuk dan tujuan aktivitas

Aktivitas ini meninjau beberapa skenario nyata dan meminta peserta memilih metrik evaluasi yang paling tepat untuk masing-masing skenario. Tujuannya bukan menghafal definisi, melainkan melatih penalaran: membaca konteks, mengenali aspek kinerja yang disorot, lalu memilih metrik yang menjawab pertanyaan tersebut.

### Cara mengerjakan

1. Baca setiap skenario sampai selesai — perhatikan apa yang ingin diukur oleh tim.
2. Pilih jawaban yang dianggap benar (satu, dua, atau tiga pilihan sesuai instruksi soal).
3. Kirim jawaban untuk mendapat umpan balik.
4. Jika jawaban belum tepat, baca petunjuk yang muncul, lalu coba lagi.
5. Ulangi sampai seluruh skenario selesai.

### Skenario dan metrik yang dituju

| Skenario | Konteks | Yang ingin diukur | Jumlah jawaban | Arah jawaban |
|---|---|---|---|---|
| **1** | Perusahaan logistik memakai agen AI untuk mengelola pengiriman paket. | Ketertelusuran tindakan: apakah agen mengikuti langkah yang benar untuk setiap pengiriman dan memakai sumber daya yang diperlukan di tiap langkah. | Dua | Kepatuhan tugas dan penggunaan alat |
| **2** | Pusat layanan pelanggan memakai agen AI untuk menjawab kueri pengguna. | Sejauh mana respons memenuhi kebutuhan pengguna dan ketepatan jawabannya. | Dua | Akurasi dan keberhasilan pengguna |
| **3** | Rumah sakit memakai agen AI untuk deteksi dini retinopati diabetik dari pemindaian retina. | Kemampuan mengidentifikasi sebanyak mungkin pasien dengan kondisi tersebut, meskipun harus meninjau lebih banyak kasus untuk konfirmasi. | Satu | Recall |
| **4** | Bank memakai agen AI untuk memproses aplikasi pinjaman. | Keandalan dan kecepatan pemrosesan tanpa sering mengalami error. | Tiga | Rasio error, latensi, waktu aktif |
| **5** | Perusahaan mengukur efektivitas asisten AI dalam membantu orang menyelesaikan tugas. | Seberapa sering asisten membantu individu mencapai hasil yang diinginkan. | Satu | Keberhasilan pengguna |

### Peta aspek yang diuji

- **Skenario 1** menyorot ketertelusuran: proses dan penggunaan sumber daya, bukan hasil akhir.
- **Skenario 2** menyorot kualitas output dari dua sudut: ketepatan (akurasi) dan kegunaan bagi pengguna (keberhasilan pengguna).
- **Skenario 3** menyorot trade-off presisi–recall. Kalimat kunci "sebanyak mungkin pasien" dan kesediaan meninjau lebih banyak kasus menandakan bahwa negatif palsu lebih berbahaya, sehingga recall dipilih di atas presisi.
- **Skenario 4** menyorot efisiensi operasional secara menyeluruh: kecepatan (latensi), ketersediaan (waktu aktif), dan keandalan (rasio error).
- **Skenario 5** menyorot keberhasilan pengguna, yaitu metrik yang menilai hasil interaksi dari sudut pandang pengguna.

### Mekanisme umpan balik dan pengulangan

Setelah jawaban dikirim, sistem menilai pilihan peserta. Jika belum tepat, muncul umpan balik yang tidak langsung menyebut jawaban, melainkan mengarahkan perhatian ke ciri metrik yang dicari. Contohnya:

- Skenario 1: peserta diarahkan mempertimbangkan metrik yang menilai apakah agen menghasilkan output secara konsisten dan memilih tindakan yang tepat sepanjang proses.
- Skenario 2: peserta diarahkan pada metrik yang menunjukkan seberapa baik agen membantu seseorang menyelesaikan tugas atau mengatasi masalah.
- Skenario 3: peserta diarahkan pada metrik yang berfokus menangkap semua kasus relevan, meskipun ada beberapa tambahan yang ikut terdeteksi.
- Skenario 4: peserta diarahkan pada metrik yang menunjukkan apakah sistem berjalan lancar di bawah beban kerja normal.
- Skenario 5: peserta diarahkan pada metrik yang mengevaluasi hasil interaksi dari sudut pandang pengguna.

Karena petunjuknya bersifat mengarahkan, bukan membocorkan kunci, peserta didorong untuk menghubungkan kembali definisi metrik dengan konteks skenario — persis keterampilan yang dibutuhkan saat mengevaluasi agen sungguhan.

## Summary

Aktivitas ini berupa latihan pilihan ganda berbasis lima skenario nyata: agen logistik, layanan pelanggan, deteksi retinopati diabetik, pemrosesan pinjaman bank, dan asisten produktivitas. Peserta membaca tiap skenario, memilih satu hingga tiga metrik yang sesuai, mengirim jawaban, lalu menerima umpan balik yang mengarahkan tanpa membocorkan kunci. Jika jawaban belum tepat, peserta mengulang dengan petunjuk tersebut. Skenario-skenario ini melatih pemetaan dari konteks ke aspek kinerja — ketertelusuran pada skenario 1, kualitas output pada skenario 2 dan 5, trade-off presisi–recall pada skenario 3, serta efisiensi operasional pada skenario 4 — sehingga peserta terbiasa memilih metrik berdasarkan tujuan dan risiko, bukan sekadar ingatan.
