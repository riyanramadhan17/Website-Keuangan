# Catatan keuangan

Website untuk mencatat pemasukan dan pengeluaran dalam rupiah, lengkap dengan saldo, laporan, dan budget bulanan. Tampilannya dibuat untuk HP dulu, dan tetap nyaman di laptop.

<img src="tampilan.png" alt="Halaman Catatan keuangan di layar HP: total keuangan, pemasukan dan pengeluaran bulan ini, menu, dan sisa budget" width="300">

_Angka di gambar ini cuma contoh._

## Fitur

- Tambah, ubah, dan hapus catatan. Catatan yang terhapus bisa diurungkan.
- Catatan Personal dan Bisnis dipisah, termasuk saldo dan budgetnya
- Laporan pemasukan dan pengeluaran selama 6 bulan, dalam grafik dan tabel
- Budget bulanan dengan persen terpakai, sisa, dan jatah per hari
- Daftar transaksi per bulan
- Tombol kembali di tiap halaman dan formulir
- Tombol untuk menyembunyikan angka di kartu total
- Titik ribuan muncul sendiri saat mengetik angka, dan ada tombol `.000` supaya lebih cepat
- Catatan tersimpan di browser HP atau laptop, tanpa server dan tanpa daftar akun
- Unduh dan pulihkan cadangan, juga untuk memindahkan catatan ke perangkat lain
- Tampilan terang dan gelap mengikuti setelan perangkat

## Cara menjalankan

Tidak ada yang perlu dipasang. Pilih salah satu:

- **Di laptop:** unduh `index.html`, lalu buka dengan browser.
- **Lewat GitHub Pages:** buka Settings > Pages di repository ini, pilih branch `main` dan folder `/ (root)`, lalu simpan. Buka alamat yang muncul dari HP atau laptop.
- **Di claude.ai:** buat artifact dari `index.html` dan aktifkan `{ "db": {}, "user": {}, "downloads": true, "ui": { "claims": "all" } }`. Di sana catatan disimpan di akun Claude.

> [!IMPORTANT]
> Di laptop dan GitHub Pages, catatan disimpan di browser perangkat itu. HP dan laptop punya catatan masing-masing, dan menghapus data browser ikut menghapus catatannya. Pakai **Unduh cadangan** secara rutin, dan **Pulihkan cadangan** untuk memindahkan catatan ke perangkat lain.

## Isi repository

| File | Isi |
|---|---|
| `index.html` | Seluruh website: HTML, CSS, dan JavaScript |
| `proyek.md` | Gambaran proyek, bentuk data, dan alur logika |
| `tampilan.png` | Gambar untuk README ini |

Tidak ada framework, langkah build, atau paket yang perlu dipasang. Satu-satunya yang diambil dari luar adalah font Inter dari Google Fonts.

## Data dan privasi

Catatan tidak dikirim ke server mana pun kalau halaman dibuka di laptop atau lewat GitHub Pages. Semuanya tetap di browser. Kalau GitHub Pages dipakai, orang lain bisa membuka halamannya, tetapi yang mereka lihat catatan mereka sendiri.

File cadangan berisi seluruh catatan keuangan, jadi jangan diunggah ke repository ini.

Bentuk data dan alur logika lengkapnya ada di [proyek.md](proyek.md).

## Belum ada

- Kategori dan pencarian
- Unduh ke Excel atau CSV
- Pemakaian bersama oleh beberapa orang
