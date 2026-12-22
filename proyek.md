# Proyek: Catatan keuangan

Website untuk mencatat uang masuk dan uang keluar, lalu melihat saldo, laporan, dan sisa budget. Catatan Personal dan Bisnis dipisah.

- **Preview:** https://claude.ai/artifact/RfLDSzpQeTavxW1khdD8CX (privat, cuma bisa dibuka pemiliknya)
- **Status:** bisa dipakai sebagai web biasa dengan penyimpanan di perangkat, 22 Desember 2026
- **Kode:** satu file, `index.html`, HTML + CSS + JavaScript biasa tanpa framework

## Yang masih tebakan

Tiga hal ini belum dikonfirmasi Rendi:

1. Dipakai oleh satu orang. Personal dan Bisnis dipisah, tetapi dua-duanya disimpan di tempat yang sama.
2. Bahasa Indonesia dan mata uang rupiah tanpa sen.
3. Lebih sering dibuka dari HP Android daripada laptop.

Kalau nanti dipakai bareng keluarga atau tim, cara simpan datanya perlu diubah.

## Tampilan

Gaya halaman mengikuti gambar contoh dari Rendi: tanggal besar di atas, kartu hijau tua bergelombang, menu berwarna lembut, kartu budget oranye, dan navigasi bawah dengan tombol tambah bulat.

Menu Konsultasi, Zakat, dan NawaHalal di gambar itu tidak dibuat, karena butuh layanan atau aturan hitung yang belum ada di proyek ini. Tempatnya dipakai untuk Transaksi, Uang masuk, dan Uang keluar.

## Fitur di preview

| Fitur | Cara kerjanya |
|---|---|
| Pilih tampilan | Personal atau Bisnis. Semua angka, daftar, dan budget ikut pilihan ini |
| Tambah | Tombol `+`, atau menu "Uang masuk" dan "Uang keluar" |
| Ubah | Ketuk catatan di daftar |
| Hapus | Dari formulir ubah, bisa diurungkan selama 9 detik |
| Total keuangan | Semua pemasukan dikurangi semua pengeluaran sampai hari ini. Tombol mata menyembunyikan angkanya |
| Laporan | Grafik dan tabel masuk, keluar, dan selisih selama 6 bulan terakhir |
| Budget | Batas pengeluaran per bulan, dengan persen terpakai, sisa, dan perkiraan jatah per hari |
| Cadangan | Unduh semua catatan dan budget jadi satu file JSON, atau pulihkan dari file itu |
| Kembali | Panah di kiri atas Laporan, Budget, dan Transaksi kembali ke halaman sebelumnya. Di formulir catatan, panah menutup formulir tanpa menyimpan |
| Transaksi | Total, saldo, dan daftar catatan untuk satu bulan, bisa pindah bulan |

## Isi satu catatan

| Kolom | Isi | Aturan |
|---|---|---|
| `jenis` | `masuk` atau `keluar` | wajib |
| `jumlah` | angka bulat rupiah | wajib, lebih dari 0, paling banyak 12 digit |
| `keterangan` | teks bebas | boleh kosong, paling panjang 80 huruf |
| `tanggal` | `YYYY-MM-DD` | wajib, tidak boleh lewat dari hari ini |
| `buku` | `pribadi` atau `bisnis` | catatan lama tanpa kolom ini dibaca sebagai `pribadi` |
| `dibuat`, `diubah` | waktu simpan | diisi otomatis |

`jumlah` selalu positif. Plus atau minusnya ditentukan oleh `jenis`.

## Tempat data disimpan

Tempatnya tergantung di mana halaman dibuka:

| Dibuka di | Disimpan di | Terlihat di perangkat lain |
|---|---|---|
| Laptop (file) atau GitHub Pages | `localStorage` browser, dengan awalan `catatan-keuangan/` | tidak, pindahkan lewat cadangan |
| claude.ai | database artifact, `data/users/<id akun>/` | ya, dengan akun yang sama |

Bentuk datanya sama di dua tempat. Tiap bulan punya satu dokumen:

```
catatan-keuangan/2026-12
{
  "catatan": {
    "<id catatan>": { "jenis": "keluar", "jumlah": 25000, "keterangan": "Makan siang",
                      "tanggal": "2026-12-22", "buku": "pribadi", "dibuat": 1797945000000, "diubah": 1797945000000 }
  }
}
```

Budget disimpan di satu dokumen terpisah:

```
catatan-keuangan/pengaturan
{ "budget": { "pribadi": 4500000, "bisnis": 0 } }
```

Dokumen dibagi per bulan supaya halaman tetap ringan setelah dipakai bertahun-tahun. Setahun cuma 12 dokumen, sebanyak apa pun catatannya.

## Alur logika

### 1. Halaman dibuka

1. Tampilkan Beranda dengan pilihan Personal atau Bisnis yang terakhir dipakai. Angkanya masih "–" karena data belum terbaca.
2. Kalau dibuka di claude.ai dan akunnya terbaca, pakai database akun. Selain itu, pakai penyimpanan di browser.
3. Kalau browser melarang penyimpanan, misalnya dalam mode samaran tertentu, tampilkan pesan dan matikan tombol catat.
4. Kalau tersambung, baca semua dokumen bulanan dan gabungkan jadi satu daftar, urut dari tanggal terbaru.
5. Hitung total dan saldo, lalu tampilkan.
6. Halaman terus mendengarkan perubahan. Catatan yang ditambah dari tab lain ikut muncul tanpa muat ulang. Di claude.ai, begitu juga dari perangkat lain.

### 2. Menghitung total dan saldo

Hanya catatan dari pilihan yang aktif (Personal atau Bisnis) yang ikut dihitung. Untuk setiap catatan:

1. Tambahkan ke total keuangan kalau `masuk`, atau kurangkan kalau `keluar`.
2. Tambahkan ke rekap bulannya. Rekap ini dipakai oleh Beranda, Laporan, dan Budget.
3. Di halaman Transaksi, saldo menghitung semua catatan sampai akhir bulan yang dipilih, dan daftarnya cuma berisi catatan di bulan itu.

Total dan saldo tidak pernah disimpan. Keduanya selalu dihitung ulang dari catatan, jadi tidak bisa berbeda dari isinya.

Contoh: sisa November Rp2.000.000. Di Desember masuk Rp6.500.000 dan keluar Rp1.362.500.

- Total Desember: masuk Rp6.500.000, keluar Rp1.362.500
- Saldo Desember: 2.000.000 + 6.500.000 − 1.362.500 = Rp7.137.500

### 3. Menambah catatan

1. Buka formulir dengan jenis sesuai tombol, tanggal hari ini, dan Personal atau Bisnis sesuai pilihan yang aktif. Tombol `+` mulai dari pengeluaran.
2. Titik ribuan muncul sendiri saat angka diketik. Tombol `.000` menambah tiga nol.
3. Saat Simpan ditekan, cek jumlah lalu tanggal. Kalau salah, tampilkan pesannya dan jangan simpan.
4. Tulis ke dokumen bulan sesuai tanggalnya. Kalau dokumen bulan itu belum ada, buat dulu.
5. Setelah database menjawab berhasil, tutup formulir, lalu pindah ke bulan dan ke pilihan Personal atau Bisnis tempat catatan itu disimpan.

### 4. Mengubah catatan

1. Buka formulir dengan isi yang lama.
2. Cek dan simpan seperti menambah, dengan id yang sama.
3. Kalau tanggalnya pindah bulan, tulis dulu di bulan baru, baru hapus dari bulan lama. Urutan ini membuat catatan tidak hilang kalau koneksi putus di tengah.
4. Kalau catatan yang sama sempat ada di dua bulan, yang dipakai adalah yang terakhir diubah.

### 5. Menghapus catatan

1. Kosongkan catatan itu dari dokumen bulannya.
2. Tampilkan "Catatan dihapus" dengan tombol Urungkan.
3. Kalau Urungkan ditekan, tulis lagi catatan yang sama.

### 6. Menghitung budget

1. Ambil total pengeluaran bulan ini dan batas budget dari pilihan yang aktif.
2. Persen terpakai = pengeluaran ÷ batas × 100. Sisa = batas − pengeluaran.
3. Jatah per hari = sisa ÷ jumlah hari yang tersisa di bulan ini, termasuk hari ini.
4. Kalau pengeluaran melewati batas, tampilkan "Lewat" dengan warna merah.

Batasnya berlaku sama untuk tiap bulan. Menyimpan budget kosong berarti menghapusnya.

### 7. Kalau gagal menyimpan

1. Gangguan sementara dicoba sekali lagi secara otomatis.
2. Kalau masih gagal, atau tidak ada jawaban dalam 15 detik, formulir tetap terbuka dengan isinya dan alasan gagalnya.
3. Menekan Simpan lagi tidak membuat catatan dobel, karena id-nya sama.

Penyimpanan dilakukan satu per satu, tidak pernah dua sekaligus.

### 8. Memulihkan cadangan

1. Tolak file yang bukan cadangan Catatan keuangan, dan lewati catatan yang isinya tidak sah.
2. Catatan yang belum ada ditambahkan.
3. Kalau catatan yang sama sudah ada, yang dipakai adalah yang terakhir diubah. Memulihkan file yang sama dua kali tidak membuat catatan dobel.
4. Budget dari cadangan cuma dipakai kalau di perangkat itu belum ada budget.

Memulihkan cadangan tidak pernah menghapus catatan yang ada di perangkat.

## Belum ada

- Kategori dan pencarian
- Zakat, konsultasi, dan beberapa dompet atau rekening
- Unduh ke Excel atau CSV
- Sinkron otomatis antara HP dan laptop di luar claude.ai
- Dipakai bersama oleh beberapa orang
