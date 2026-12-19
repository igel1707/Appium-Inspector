# Mapping foto Karcis Antrean ke baris Doc (tab "Karcis Antrean", kolom Bukti Visual)

Folder: /mnt/project-files/appium/foto_karcis2/  (tiap elemen: _panel = Box Model + atribut tajam, _penuh = layar Inspector utuh)
Nama singkat di bawah = awalan file `KarcisAntrean_...`

| No | File (panel) | Elemen | Ukuran |
|----|--------------|--------|--------|
| 1 | Back_1_Back_126x126 | Panah Back | 126x126 |
| 2 | Peserta_2_DropdownPeserta_970x63 | Dropdown Peserta | 970x63 |
| 3 | MuatUlang_3_MuatUlang_242x55 | Muat ulang | 242x55 |
| 4 | Faskes_4_ChevronFaskes_126x126 | Chevron Faskes (tanpa label) | 126x126 |
| 5 | Faskes_5_KartuFaskes_1028x285 | Kartu Faskes | 1028x285 |
| 6 | Batalkan_6_Batalkan_870x131 | Batalkan | 870x131 |
| 7 | Status_7_RuangTunggu_922x189 | Kartu Ruang Tunggu | 922x189 |
| 8 | Status_8_PoliUmum5_922x189 | Kartu POLI UMUM 5 | 922x189 |
| 9 | Status_9_Selesai_922x252 | Kartu Selesai | 922x252 |
| 10 | Scroll_10_ScrollView_scrollable-true_1080x2193 | ScrollView | 1080x2193 |

## Per baris checklist
- Gunakan tombol berukuran besar (>=14 mm) [B9]: 3, 2, 1, 4, 6, 5
- Hindari tombol yang dekat dengan tepi layar [D17]: 1 (x=0), 5 (x=26), 2 (x=55), 6 (x=105)
- Gunakan antarmuka tap-only [B10]: 10
- Tambahkan back button: 1
- Kurangi opsi menu (7 clickable=true): 1, 2, 7, 8, 9, 6 (+ 3 dan 4 sebagai pembanding: clickable=false)
- Hindari gestur yang kompleks: 10, 3
- Tambahkan label teks pada semua ikon: 1, 4
- Sorot tombol navigasi: 1
- Gunakan pola yang konsisten: 2, 5, 7, 6
- Hindari banyaknya elemen dan opsi: 10 (+ layar penuh Back_1_..._penuh yang menampilkan pohon source)
