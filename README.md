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
- Catatan tetap ada saat halaman dibuka lagi, juga dari perangkat lain dengan akun yang sama
- Tampilan terang dan gelap mengikuti setelan perangkat

## Cara menjalankan

Halaman ini berjalan sebagai artifact di [claude.ai](https://claude.ai) dan memakai database bawaan artifact untuk menyimpan catatan.

1. Buat artifact baru dari `index.html`.
2. Aktifkan kemampuan berikut untuk artifact itu:

   ```json
   { "db": {}, "user": {}, "ui": { "claims": "all" } }
   ```

3. Buka artifact dengan akun Claude, lalu mulai mencatat.

> [!IMPORTANT]
> Kalau `index.html` dibuka langsung dari komputer atau lewat GitHub Pages, tampilannya muncul tetapi tombol catatnya mati, karena database-nya cuma ada di claude.ai. Supaya bisa jalan di luar claude.ai, bagian penyimpanannya perlu diganti.

## Isi repository

| File | Isi |
|---|---|
| `index.html` | Seluruh website: HTML, CSS, dan JavaScript |
| `proyek.md` | Gambaran proyek, bentuk data, dan alur logika |
| `tampilan.png` | Gambar untuk README ini |

Tidak ada framework, langkah build, atau paket yang perlu dipasang. Satu-satunya yang diambil dari luar adalah font Inter dari Google Fonts.

## Data dan privasi

Tiap akun cuma bisa melihat catatannya sendiri. Catatan disimpan di ruang pribadi akun itu, dan tidak ada data keuangan di dalam kode atau repository ini.

Bentuk data dan alur logika lengkapnya ada di [proyek.md](proyek.md).

## Belum ada

- Kategori dan pencarian
- Unduh ke Excel atau CSV
- Pemakaian bersama oleh beberapa orang
