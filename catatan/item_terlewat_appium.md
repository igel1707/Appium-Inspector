# Item yang bisa dibuktikan Appium tapi belum (draf, dari pembacaan Doc 2026-12-02)

Metode: baca teks Doc, cek tiap baris checklist apakah Keterangan sudah menyebut Appium/bounds. Warna biru tidak terbaca lewat jalur ini, jadi daftar ini perlu dicocokkan dengan penanda biru kamu.
13 tab: Beranda, Bottom Sheet, Formulir, Karcis, Menu Lainnya, Info Peserta (Kepesertaan), Info Peserta (KK), Halaman Awal Skrining, Dialog Persetujuan, Data Diri, Formulir Skrining, Hasil Skrining, Review Jawaban.

## A. Kuat (atribut/bounds jelas)
| Item | Cara Appium | Belum ada Appium di |
|---|---|---|
| Kurangi opsi menu | hitung elemen clickable=true | semua 13 tab |
| Hindari banyaknya elemen | jumlah elemen/target sentuh dari source | semua 13 tab |
| Hindari gestur kompleks | atribut scrollable, ada tidaknya pull-to-refresh/carousel | semua 13 tab |
| Label teks pada semua ikon | content-desc/text tiap ikon | 12 tab (hanya Halaman Awal Skrining sudah) |
| Antarmuka tap-only | atribut scrollable | 9 tab (sudah: Bottom Sheet, KK, Halaman Awal, Data Diri) |
| Tambahkan back button | bounds + content-desc Back | Bottom Sheet, Formulir, Kepesertaan, Data Diri; Karcis masih angka lama |
| Pola yang konsisten | lebar dan x kartu/isian/tombol | Beranda, Bottom Sheet, Formulir, Kepesertaan, Dialog, Formulir Skrining, Hasil |

## B. Sedang (butuh dicek kasus per kasus)
- Tambahkan help button: ukuran dan keberadaan elemen (13 tab, belum ada Appium)
- Sorot tombol navigasi: atribut selected/checked (10 tab)
- Dropdown vs input teks manual dan Hindari penyuntingan teks: class Spinner/EditText (tab berisi form)
- Fungsi pencarian sederhana: keberadaan EditText (Menu Lainnya)

## C. Sudah tercakup
Gunakan tombol >=14 mm dan Hindari tombol dekat tepi sudah menyebut Appium di semua tab.

## D. Tetap bukan Appium
Ukuran font, line spacing, kontras warna, transparansi, gaya font, pressed state visual.
