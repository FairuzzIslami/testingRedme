<h1 align="center">WaruMa</h1> <h3 align="center">Warung Mama — Sistem Point of Sale (POS) & Manajemen Inventaris</h3>

<p align="center"> Aplikasi kasir (POS) dan manajemen inventaris berbasis web untuk membantu operasional warung dalam mengelola stok barang, mencatat transaksi penjualan, memantau laba rugi, serta menampilkan katalog publik. </p>

<p align="center"> <a href="#-deskripsi-aplikasi">Deskripsi</a> • <a href="#-fitur-aplikasi">Fitur</a> • <a href="#-cara-setup-di-lokal">Instalasi</a> • <a href="#-cara-mengakses">Akses</a> • <a href="#-teknologi-yang-digunakan">Teknologi</a> • <a href="#-struktur-database">Database</a> </p>

---

## 📖 Deskripsi Aplikasi

**WaruMa (Warung Mama)** dirancang untuk menyederhanakan pencatatan harian warung secara digital. Aplikasi ini mengintegrasikan proses transaksi kasir dengan pembaruan stok otomatis, pencatatan restok, pelacakan barang kedaluwarsa, hingga laporan laba bersih yang siap diekspor.

### 🎯 Tujuan

* Mempercepat proses transaksi penjualan di kasir dan pencetakan struk.
* Memantau ketersediaan stok barang secara real-time, termasuk peringatan stok minimum dan barang kedaluwarsa.
* Menyajikan laporan keuangan (omzet, HPP, biaya operasional, dan laba bersih) secara akurat dan mudah dipahami.

### 👥 Pengguna

| Aktor | Deskripsi |
| --- | --- |
| **Admin / Kasir** | Mengelola transaksi penjualan, inventaris barang, restok, biaya operasional, laporan keuangan, serta pengaturan profil. |
| **Pengunjung (Publik)** | Melihat, mencari, dan memfilter daftar barang yang tersedia melalui halaman katalog publik tanpa perlu login. |

---

## ✨ Fitur Aplikasi

### 🛒 Admin & Kasir

| Fitur | Deskripsi |
| --- | --- |
| **Dashboard** | Ringkasan penjualan harian, HPP, biaya operasional, laba bersih, margin, daftar stok kritis, transaksi terbaru, dan 3 produk terlaris. |
| **Kasir / POS** | Pencarian dan filter barang per kategori, manajemen keranjang, kalkulasi total & kembalian, pemotongan stok otomatis, serta cetak struk. |
| **Manajemen Inventaris** | Tambah, ubah, dan hapus barang lengkap dengan foto, harga beli/jual, stok minimum, serta tanggal kedaluwarsa. |
| **Restok & Operasional** | Riwayat penambahan stok yang otomatis tercatat sebagai biaya operasional, ditambah pencatatan biaya operasional manual. |
| **Kategori & Satuan** | Pengelolaan kategori bertingkat (kategori induk & subkategori) serta satuan barang sebagai referensi inventaris. |
| **Penanganan Kedaluwarsa** | Otomatis meng-nol-kan stok barang yang melewati tanggal kedaluwarsa dan mencatat nilai modalnya ke biaya operasional. |
| **Laporan & Ekspor Excel** | Laporan laba rugi dan grafik laba per kategori utama dengan filter periode, pencarian riwayat struk, serta unduh laporan format `.xlsx`. |
| **Manajemen Profil** | Pengaturan username, unggah foto profil, dan pembaruan password akun. |

### 🌐 Pengunjung (Publik)

| Fitur | Deskripsi |
| --- | --- |
| **Katalog Publik** | Menampilkan daftar produk warung dengan fitur pencarian dan filter kategori secara langsung tanpa autentikasi. |

---

## 🛠️ Cara Setup di Lokal

### Prasyarat

* [PHP](https://www.php.net/) `^8.2`
* [Composer](https://getcomposer.org/)
* [Node.js](https://nodejs.org/) & npm
* [MySQL](https://www.mysql.com/)
* [Git](https://git-scm.com/)

### Instalasi

```bash
# 1. Clone repository
git clone https://github.com/FairuzzIslami/waruma-app.git

# 2. Masuk ke folder project
cd waruma-app

# 3. Install dependency PHP & JavaScript
composer install
npm install

# (Opsional) Jika menginstal package tambahan secara manual:
# composer require maatwebsite/excel
# npm install chart.js

# 4. Salin file konfigurasi environment
cp .env.example .env

# 5. Generate application key
php artisan key:generate

# 6. Buat database MySQL (contoh: waruma_db) dan sesuaikan file .env:
#    DB_CONNECTION=mysql
#    DB_HOST=127.0.0.1
#    DB_PORT=3306
#    DB_DATABASE=waruma_db
#    DB_USERNAME=root
#    DB_PASSWORD=

# 7. Jalankan migrasi dan seeder data awal
php artisan migrate --seed

# 8. Buat symbolic link untuk storage foto barang & profil
php artisan storage:link

# 9. Jalankan Vite untuk compile aset frontend (terminal terpisah)
npm run dev

# 10. Jalankan server Laravel (terminal terpisah)
php artisan serve
```

> 💡 **Tips:** Jalankan `npm run dev` dan `php artisan serve` di dua terminal terpisah agar perubahan tampilan dan server berjalan bersamaan.

---

## 🔑 Cara Mengakses

Buka browser dan akses aplikasi melalui alamat lokal berikut:

```
http://127.0.0.1:8000
```

### Akun Seeder

Setelah menjalankan `php artisan migrate --seed`, gunakan kredensial bawaan berikut untuk masuk ke halaman admin/kasir:

| Aktor | Username | Password |
| --- | --- | --- |
| Admin / Kasir | `ani` | `admin123` |

> ⚠️ **Catatan:** Kredensial di atas hanya ditujukan untuk pengembangan lokal. Segera ubah password setelah login dan jangan gunakan kredensial bawaan di lingkungan produksi.

---

## 🧰 Teknologi yang Digunakan

### Backend & Database

| Teknologi | Versi | Keterangan |
| --- | --- | --- |
| PHP | `^8.2` | Bahasa pemrograman utama |
| Laravel Framework | `^11.0` | Framework aplikasi web |
| Livewire | `^4.4` | Komponen antarmuka reaktif full-stack |
| MySQL | \- | Database relasional utama |

### Frontend

| Teknologi | Versi | Keterangan |
| --- | --- | --- |
| Tailwind CSS | `^3.4.19` | Utility-first CSS framework |
| Vite | `^5.0` | Build tool aset frontend |

### Package Tambahan

| Package | Versi | Keterangan |
| --- | --- | --- |
| `maatwebsite/excel` | `^3.1` | Ekspor laporan transaksi ke format Excel (`.xlsx`) |
| `chart.js` | `^4.6.1` | Visualisasi grafik laba per kategori pada halaman laporan |

---

## 🗄️ Struktur Database

| Tabel | Fungsi |
| --- | --- |
| `users` | Akun pengguna aplikasi (`username`, `password`, foto profil opsional, dan timestamp). |
| `kategori` | Kategori barang yang mendukung hierarki induk-subkategori melalui `parent_id`. |
| `satuan` | Data referensi nama satuan barang. |
| `barang` | Data master barang, foto, kode, kategori, satuan, harga beli/jual, stok, batas minimum, dan tanggal kedaluwarsa. |
| `restok` | Riwayat penambahan stok beserta jumlah, harga beli satuan, total biaya, dan catatan. |
| `transaksi` | Data utama transaksi penjualan, kasir, total belanja, nominal bayar, kembalian, dan waktu transaksi. |
| `detail_transaksi` | Rincian item per transaksi beserta jumlah, snapshot harga beli/jual, dan subtotal. |
| `operasional` | Catatan pengeluaran operasional toko, nominal, waktu, catatan, dan relasi otomatis dari restok/kedaluwarsa. |

---

## 👨‍💻 Tim Pengembang

* **Fairuz Aqila Islami** — Backend Developer & Database Architecture
* **Muhammad Hanif Irsyad** — Project Manager, Architecture Coordinator & Use Case Designer
* **Taufiq Agustian** — System Requirements Analyst & Frontend Developer
* **Asyfa Rainy** — Business Analyst & Requirements Identification
* **Rizky** — Backend Support & Initial Layout Designer
