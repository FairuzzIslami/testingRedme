# WaruMa (Warung Mama)

WaruMa adalah aplikasi **Point of Sale (POS) dan manajemen inventaris** untuk membantu operasional warung. Aplikasi ini menyediakan fitur kasir, pengelolaan barang dan stok, katalog publik, serta pemantauan penjualan, laba, dan biaya operasional.

## Fitur Utama

* **Kasir / POS** — cari dan filter barang berdasarkan kategori, kelola keranjang, hitung total dan kembalian, simpan transaksi, kurangi stok secara otomatis, serta tampilkan dan cetak struk.
* **Dashboard** — pantau ringkasan penjualan hari ini, HPP, biaya operasional, laba bersih, margin, daftar stok kritis yang perlu ditambah, transaksi terbaru, dan tiga produk terlaris.
* **Manajemen barang dan inventaris** — tambah, ubah, dan hapus barang; kelola foto, harga beli/jual, stok minimum, dan tanggal kedaluwarsa; cari barang serta filter berdasarkan kategori dan status stok.
* **Restok dan pencatatan biaya** — penambahan stok dari halaman inventaris tercatat sebagai riwayat restok dan otomatis masuk sebagai biaya operasional; biaya operasional manual juga dapat dicatat, diubah, dan dihapus.
* **Kategori dan satuan** — kelola kategori bertingkat (kategori induk dan subkategori) serta satuan barang sebagai data referensi inventaris.
* **Katalog publik** — pengunjung dapat melihat, mencari, dan memfilter barang berdasarkan kategori tanpa perlu masuk ke halaman admin.
* **Laporan laba rugi dan transaksi** — lihat omzet, HPP, biaya operasional, laba kotor dan bersih, serta grafik laba berdasarkan kategori utama. Filter tersedia untuk hari ini, minggu ini, bulan ini, semua data, dan rentang tanggal kustom; riwayat transaksi dapat dicari berdasarkan kode struk atau nama barang.
* **Ekspor laporan Excel** — unduh rincian transaksi untuk periode laporan yang dipilih dalam format `.xlsx`.
* **Penanganan barang kedaluwarsa** — saat halaman inventaris atau laporan diproses, barang yang sudah kedaluwarsa dan masih memiliki stok akan di-nol-kan secara otomatis, dan nilai modalnya dicatat sebagai biaya operasional.
* **Manajemen profil** — lihat dan ubah username, unggah foto profil, serta ubah password.

## Tech Stack

Versi berikut adalah batas versi yang ditentukan di manifest proyek (`composer.json` dan `package.json`), bukan klaim versi patch yang terpasang.

| Teknologi | Versi/ketentuan di manifest |
| --- | --- |
| PHP | `^8.2` |
| Laravel Framework | `^11.0` |
| Livewire | `^4.4` |
| Laravel Excel (`maatwebsite/excel`) | `^3.1` |
| Tailwind CSS | `^3.4.19` |
| Vite | `^5.0` |
| Chart.js | `^4.6.1` |
| Database | MySQL |

## Struktur Database

Migrasi aplikasi membuat tabel berikut:

| Tabel | Fungsi |
| --- | --- |
| `users` | Akun pengguna aplikasi dengan username, password, foto profil opsional, dan timestamp. |
| `kategori` | Kategori barang yang mendukung struktur bertingkat melalui kolom `parent_id`. |
| `satuan` | Data referensi nama satuan barang. |
| `barang` | Data barang, foto, kode, kategori, satuan, harga beli/jual, stok, batas minimum stok, dan tanggal kedaluwarsa opsional. |
| `restok` | Riwayat penambahan stok, barang, pengguna, jumlah, harga beli satuan, total biaya, dan catatan opsional. |
| `transaksi` | Data utama transaksi penjualan, kasir, total, pembayaran, kembalian, dan waktu transaksi. |
| `detail_transaksi` | Rincian barang per transaksi, jumlah, snapshot harga beli dan harga jual, serta subtotal. |
| `operasional` | Catatan biaya operasional beserta pengguna, keperluan, nominal, waktu, catatan, dan relasi restok opsional. |

Laravel juga membuat tabel `migrations` untuk mencatat migrasi yang telah dijalankan.

## Instalasi dan Konfigurasi Lokal

### Prasyarat

* PHP **8.2 atau versi yang kompatibel dengan `^8.2`**.
* Composer.
* Node.js dan npm.
* MySQL.
* Git.

### Langkah Instalasi

1. **Clone repository**:

   ```bash
   git clone https://github.com/FairuzzIslami/waruma-app.git
   cd waruma-app
   ```

2. **Pasang dependensi PHP dan JavaScript**:

   ```bash
   composer install
   npm install
   ```

   *(Catatan: Jika melakukan instalasi paket tambahan secara manual, gunakan perintah berikut:)*

   ```bash
   composer require maatwebsite/excel
   npm install chart.js
   ```

3. **Siapkan konfigurasi aplikasi**:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

   Buat database MySQL baru di server lokal Anda, misalnya:

   ```sql
   CREATE DATABASE waruma_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

   Atur koneksi database pada file `.env` lokal sesuai kredensial MySQL Anda (jangan pernah menyimpan kredensial produksi ke dalam repository):

   ```dotenv
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=waruma_db
   DB_USERNAME=root
   DB_PASSWORD=
   ```

4. **Jalankan migrasi dan seeder**:

   ```bash
   php artisan migrate --seed
   ```

   `DatabaseSeeder` menjalankan `UserSeeder`, `KategoriSeeder`, `SatuanSeeder`, dan `BarangSeeder` untuk mengisi akun awal, kategori bertingkat, satuan, dan data barang.

   Akun lokal bawaan yang dibuat oleh `UserSeeder`:

   | Username | Password |
   | --- | --- |
   | `ani` | `admin123` |

   Kredensial ini hanya untuk keperluan pengembangan lokal. Segera ganti password setelah login dan jangan gunakan kredensial bawaan di lingkungan produksi.

5. **Buat tautan storage** untuk menampilkan foto barang dan profil yang disimpan pada disk `public`:

   ```bash
   php artisan storage:link
   ```

6. **Jalankan aplikasi**. Buka dua terminal di direktori proyek:

   ```bash
   npm run dev
   ```

   ```bash
   php artisan serve
   ```

   Buka alamat lokal yang ditampilkan oleh `php artisan serve` di browser. Untuk membangun aset produksi, jalankan `npm run build`.

## Tim Pengembang

* **Fairuz Aqila Islami** — Backend Developer & Database Architecture
* **Muhammad Hanif Irsyad** — Project Manager, Architecture Coordinator & Use Case Designer
* **Taufiq Agustian** — System Requirements Analyst & Frontend Developer
* **Asyfa Rainy** — Business Analyst & Requirements Identification
* **Rizky** — Backend Support & Initial Layout Designer
