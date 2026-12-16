<h1 align="center">Sistem Informasi Manajemen Keuangan Usaha</h1>

<p align="center"><b>Pencatatan penjualan, pengeluaran, stok barang, dan laporan laba/rugi dalam satu aplikasi web</b></p>

<p align="center">
Aplikasi berbasis web untuk membantu pemilik usaha mencatat transaksi harian dan memantau keuangan usaha, dengan hak akses yang berbeda untuk setiap peran.
</p>

---

## Tentang Sistem Informasi Manajemen Keuangan Usaha

Sistem Informasi Manajemen Keuangan Usaha merupakan aplikasi web yang dikembangkan untuk mendukung pengelolaan keuangan sebuah usaha. Kasir dapat mencatat penjualan, bagian keuangan dapat mencatat pengeluaran operasional, bagian gudang dapat mengelola barang dan stok, dan pemilik usaha dapat mengelola pengguna serta melihat laporan laba/rugi.

Aplikasi ini dibuat sebagai tugas besar mata kuliah Rekayasa Perangkat Lunak, Program Studi Teknik Informatika, Fakultas Teknik dan Ilmu Komputer, Universitas Indraprasta PGRI (Unindra).

## Fitur Aplikasi

### Semua Peran
- Login dan logout
- Dashboard yang menyesuaikan peran

### Pemilik
- Mengelola pengguna (tambah, ubah, hapus akun)
- Mengatur hak akses atau peran pengguna
- Melihat laporan laba/rugi per rentang tanggal

### Kasir
- Mencatat penjualan barang
- Total harga dihitung otomatis
- Stok dicek dan dikurangi otomatis saat penjualan tersimpan

### Keuangan
- Mencatat pengeluaran operasional
- Mengelola kategori keuangan (tambah, ubah, hapus)

### Gudang
- Mengelola data barang (tambah, ubah, hapus)
- Memperbarui jumlah stok barang

## Teknologi yang Digunakan

| Teknologi | Kegunaan |
|---|---|
| PHP Native 8 | Logika aplikasi di sisi server |
| MySQL / MariaDB | Penyimpanan data |
| PDO | Koneksi database dengan prepared statement |
| HTML | Struktur halaman |
| CSS dan Bootstrap 5 | Tampilan aplikasi (Bootstrap dimuat lewat CDN) |
| JavaScript | Popup konfirmasi dan notifikasi |
| XAMPP | Server lokal (Apache dan MySQL) |

## Struktur Repository

```
keuangan-usaha/
├── assets/
│   ├── css/style.css
│   └── js/app.js
├── config/
│   ├── auth.php
│   └── koneksi.php
├── includes/
│   ├── footer.php
│   └── header.php
├── barang.php
├── dashboard.php
├── database.sql
├── index.php
├── kategori.php
├── laporan.php
├── login.php
├── logout.php
├── pengeluaran.php
├── pengguna.php
├── penjualan.php
├── stok.php
└── README.md
```

## Basis Data

Nama database: `keuangan_usaha`

| Tabel | Isi Utama |
|---|---|
| `users` | nama lengkap, username, password (hash), peran |
| `barang` | kode barang (unik), nama barang, harga jual, stok |
| `kategori` | nama kategori pengeluaran |
| `penjualan` | tanggal, barang, jumlah, total harga, kasir |
| `pengeluaran` | tanggal, kategori, nominal, keterangan, pencatat |

## Cara Menjalankan Aplikasi

### 1. Siapkan XAMPP
Pasang XAMPP, lalu buka XAMPP Control Panel dan klik **Start** pada **Apache** dan **MySQL** sampai keduanya berwarna hijau.

### 2. Ambil Project
Clone repository atau unduh sebagai ZIP:

```bash
git clone https://github.com/zakhyviando/Sistem-informasi-keuangan-usaha.git
```

Salin folder `keuangan-usaha` ke `C:\xampp\htdocs\`. Pastikan `login.php` berada langsung di `C:\xampp\htdocs\keuangan-usaha\`.

### 3. Impor Database
1. Buka `http://localhost/phpmyadmin`.
2. Klik tab **SQL**, tempel seluruh isi file `database.sql`, lalu klik **Kirim**.
3. Pastikan database `keuangan_usaha` muncul dengan 5 tabel.

Jika MySQL memakai password, sesuaikan di `config/koneksi.php`.

### 4. Jalankan Aplikasi
Buka browser:

```
http://localhost/keuangan-usaha/
```

### Akun Contoh

| Peran | Username | Password |
|---|---|---|
| Pemilik | `pemilik` | `pemilik123` |
| Kasir | `kasir` | `kasir123` |
| Keuangan | `keuangan` | `keuangan123` |
| Gudang | `gudang` | `gudang123` |

## Pengujian

| Jenis | Cakupan | Hasil |
|---|---|---|
| Black-box | 50 test case untuk 8 fitur (Equivalence Partitioning, Boundary Value Analysis, Use Case Testing) | 50 PASS, 0 FAIL |

## Dokumentasi Proyek

| Dokumentasi | Keterangan / Link |
|---|---|
| Dokumen SRS | `SRS_Manajemen_Keuangan_Usaha.docx` |
| Use Case Description | `Use_Case_Description_Manajemen_Keuangan_Usaha.docx` |
| Use Case Diagram | `Use_Case_Diagram_Kel7.pdf` |
| Activity Diagram | `Activity_Diagram_Kel7.pdf` |
| Sequence Diagram | `Sequence_Diagram_Kel7.pdf` |
| State Machine Diagram | `State_Machine_Diagram_Kel7.pdf` |
| Laporan Pengujian Black-box | `Pengujian_BlackBox_Kel7.pdf` |
| Laporan Pengujian White-box | `Pengujian_WhiteBox_Kel7.pdf` |
| Desain UI/UX | [Desain](https://www.figma.com/design/jYErTkGjmGfy8gBCJdww4x/kel-RPL?node-id=0-1&t=AAopyT96JH5EjeGj-1) |
| Implementasi | [Implementasi](https://drive.google.com/file/d/1Mz02bmZx4onMJiaBCB-TT5c5HQy6wn34/view?usp=sharing)|

## Keamanan

- Password disimpan sebagai hash (`password_hash` dan `password_verify`).
- Semua query memakai prepared statement.
- Akses halaman dibatasi sesuai peran.
- Form dilindungi token CSRF.
- Akun contoh hanya untuk demo. Ganti password sebelum aplikasi dipakai sungguhan, dan jangan menyimpan password database asli di repository publik.

## Tim Pengembang

Sistem Informasi Manajemen Keuangan Usaha, Kelompok 7

| Nama | NPM |
|---|---|
| Hafsah Dewi | 202343501620 |
| Fikri Fathurrahman | 202343501633 |
| M Zacky Priatama Viando | 202343501711 |
| M Parhan Nur Fuadi | 202343501587 |

## Repository

[GitHub, Sistem Informasi Manajemen Keuangan Usaha](https://github.com/zakhyviando/Sistem-informasi-keuangan-usaha)

<p align="center"><b>Sistem Informasi Manajemen Keuangan Usaha</b></p>

<p align="center">Pencatatan keuangan usaha jadi lebih mudah dan terorganisir.</p>
