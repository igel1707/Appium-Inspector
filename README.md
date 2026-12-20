# Appium Inspector: bukti pengukuran Mobile JKN

Screenshot Appium Inspector (aplikasi `app.bpjs.mobile`, layar 1080x2400 px) sebagai bukti ukuran dan atribut elemen untuk analisis checklist skripsi (tab 4.3).

Konversi: 1 mm = 15,46 px, 1 dp = 2,625 px, 14 mm = 216 px.

## Struktur

| Fitur | Halaman | Folder |
|---|---|---|
| Pendaftaran Pelayanan | Beranda | [Pendaftaran-Pelayanan/Beranda](Pendaftaran-Pelayanan/Beranda) |
| Pendaftaran Pelayanan | Bottom Sheet | [Pendaftaran-Pelayanan/Bottom-Sheet](Pendaftaran-Pelayanan/Bottom-Sheet) |
| Pendaftaran Pelayanan | Formulir Pendaftaran (termasuk dropdown Peserta, Poli, Tanggal, keyboard terbuka, dropdown Jadwal) | [Pendaftaran-Pelayanan/Formulir-Pendaftaran](Pendaftaran-Pelayanan/Formulir-Pendaftaran) |
| Pendaftaran Pelayanan | Karcis Antrean | [Pendaftaran-Pelayanan/Karcis-Antrean](Pendaftaran-Pelayanan/Karcis-Antrean) |
| Pendaftaran Pelayanan | Menu Lainnya | [Pendaftaran-Pelayanan/Menu-Lainnya](Pendaftaran-Pelayanan/Menu-Lainnya) |
| Info Peserta | Kepesertaan Terdaftar | [Info-Peserta/Kepesertaan](Info-Peserta/Kepesertaan) |
| Info Peserta | Kartu Keluarga (KK) | [Info-Peserta/KK](Info-Peserta/KK) |
| Skrining Riwayat Kesehatan | 1. Halaman Awal | [Skrining-Riwayat-Kesehatan/1-Halaman-Awal](Skrining-Riwayat-Kesehatan/1-Halaman-Awal) |
| Skrining Riwayat Kesehatan | 2. Dialog Persetujuan | [Skrining-Riwayat-Kesehatan/2-Dialog-Persetujuan](Skrining-Riwayat-Kesehatan/2-Dialog-Persetujuan) |
| Skrining Riwayat Kesehatan | 3. Data Diri | [Skrining-Riwayat-Kesehatan/3-Data-Diri](Skrining-Riwayat-Kesehatan/3-Data-Diri) |
| Skrining Riwayat Kesehatan | 4. Formulir Skrining | [Skrining-Riwayat-Kesehatan/4-Formulir-Skrining](Skrining-Riwayat-Kesehatan/4-Formulir-Skrining) |
| Skrining Riwayat Kesehatan | 5. Hasil Skrining | [Skrining-Riwayat-Kesehatan/5-Hasil-Skrining](Skrining-Riwayat-Kesehatan/5-Hasil-Skrining) |
| Skrining Riwayat Kesehatan | 6. Review Jawaban | [Skrining-Riwayat-Kesehatan/6-Review-Jawaban](Skrining-Riwayat-Kesehatan/6-Review-Jawaban) |

Halaman yang diukur ulang punya `JumlahElemenClickable.md` dan gambar bernomor (gambar bantu buatan sendiri dari page source Appium, bukan screenshot Inspector asli).

## Ringkasan jumlah elemen clickable

Dihitung dari page source Appium (`clickable=true`), keadaan layar saat diukur 19 Des 2026.

| Halaman | Jumlah clickable |
|---|---|
| Beranda | 26 |
| Bottom Sheet | 4 |
| Formulir Pendaftaran (halaman utama) | 9 |
| Formulir Pendaftaran, keyboard terbuka | 7 |
| Dropdown Peserta | 4 |
| Dropdown Poli | 8 |
| Dropdown Tanggal | 3 |
| Dropdown Jadwal (Daftar Tenaga Medis) | 4 |
| Karcis Antrean (gabungan atas dan bawah) | 7 |
| Review Jawaban | 2 |

Semua halaman yang direncanakan sudah punya hitungan. Lihat [catatan/TODO.md](catatan/TODO.md).

## Penamaan file

`[Halaman]_[Kode]_[NomorUrut]_[Elemen]_[ukuran].jpg`

Kode item checklist: B9 = tombol besar (>= 14 mm), B10 = antarmuka tap-only, D17 = tombol dekat tepi layar, D1/B4 = back button, dan seterusnya.

Catatan tambahan ada di [catatan](catatan) dan di tiap folder halaman.
