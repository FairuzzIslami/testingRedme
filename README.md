# WaruMa (Warung Mama)

WaruMa adalah aplikasi **Point of Sale (POS) dan manajemen inventaris** untuk membantu operasional warung. Aplikasi ini menyediakan kasir, pengelolaan barang dan stok, katalog publik, serta pemantauan penjualan, laba, dan biaya operasional.

## Fitur Utama

- **Kasir / POS** — cari dan filter barang berdasarkan kategori, kelola keranjang, hitung total dan kembalian, simpan transaksi, kurangi stok, serta tampilkan dan cetak struk.
- **Dashboard** — pantau ringkasan penjualan hari ini, HPP, biaya operasional, laba bersih, margin, stok yang perlu ditambah, transaksi terbaru, dan tiga produk terlaris.
- **Manajemen barang dan inventaris** — tambah, ubah, dan hapus barang; kelola foto, harga, stok minimum, dan tanggal kedaluwarsa; cari barang serta filter kategori dan status stok.
- **Restok dan pencatatan biaya** — penambahan stok dari halaman inventaris tercatat sebagai riwayat restok dan otomatis dicatat sebagai biaya operasional; biaya manual dapat dicatat, diubah, dan dihapus.
- **Kategori dan satuan** — kelola kategori bertingkat (kategori induk dan subkategori) serta satuan barang sebagai data referensi inventaris.
- **Katalog publik** — pengunjung dapat melihat, mencari, dan memfilter barang berdasarkan kategori tanpa masuk ke halaman admin.
- **Laporan laba rugi dan transaksi** — lihat omzet, HPP, biaya operasional, laba kotor dan bersih, serta grafik laba berdasarkan kategori utama. Filter tersedia untuk hari ini, minggu ini, bulan ini, semua data, dan rentang tanggal kustom; riwayat transaksi dapat dicari berdasarkan kode struk atau nama barang.
- **Ekspor laporan Excel** — unduh rincian transaksi untuk periode laporan yang dipilih dalam format `.xlsx`.
- **Penanganan barang kedaluwarsa** — saat halaman inventaris atau laporan diproses, barang yang sudah kedaluwarsa dan masih memiliki stok akan di-nol-kan; nilai modalnya dicatat sebagai biaya operasional.
- **Manajemen profil** — lihat dan ubah username, unggah foto profil, serta ubah password.

## Tech Stack

Versi berikut adalah batas versi yang ditentukan di manifest proyek, bukan klaim versi patch yang terpasang.

| Teknologi | Versi/ketentuan di manifest |
|---|---|
| PHP | `^8.2` |
| Laravel Framework | `^11.0` |
| Livewire | `^4.4` |
| Laravel Excel (`maatwebsite/excel`) | `^3.1` |
| Tailwind CSS | `^3.4.19` |
| Vite | `^5.0` |
| Chart.js | `^4.6.1` |
| Database | MySQL sebagai database utama. SQLite juga tersedia; konfigurasi aplikasi saat ini menggunakan SQLite sebagai fallback jika `DB_CONNECTION` tidak disetel. |

## Struktur Database

Migrasi aplikasi membuat tabel berikut:

| Tabel | Fungsi |
|---|---|
| `users` | Akun aplikasi dengan username, password, foto profil opsional, dan timestamp. |
| `kategori` | Kategori barang yang dapat memiliki kategori induk melalui `parent_id`. |
| `satuan` | Data nama satuan barang. |
| `barang` | Data barang, foto, kode, kategori, satuan, harga beli/jual, stok, batas minimum stok, dan tanggal kedaluwarsa opsional. |
| `restok` | Riwayat penambahan stok, barang, pengguna, jumlah, harga beli satuan, total biaya, dan catatan opsional. |
| `transaksi` | Data transaksi penjualan, kasir, total, pembayaran, kembalian, dan waktu transaksi. |
| `detail_transaksi` | Rincian barang per transaksi, jumlah, snapshot harga beli dan harga jual, serta subtotal. |
| `operasional` | Catatan biaya operasional beserta pengguna, keperluan, nominal, waktu, catatan, dan relasi restok opsional. |

Laravel juga membuat tabel `migrations` untuk mencatat migrasi yang telah dijalankan. Tabel cache, sesi, dan antrean tidak dibuat oleh migrasi aplikasi yang tersedia.

## Instalasi dan Konfigurasi Lokal

### Prasyarat

- PHP **8.2 atau versi kompatibel dengan `^8.2`**.
- Composer.
- Node.js dan npm.
- MySQL sebagai database utama yang digunakan pada konfigurasi lokal.
- SQLite dapat digunakan sebagai alternatif.
- Git.

### Langkah instalasi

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

3. **Siapkan konfigurasi aplikasi**:

   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

   `.env.example` mengatur aplikasi untuk lingkungan lokal, locale Indonesia, sesi berbasis file, cache berbasis file, dan antrean sinkron. Variabel koneksi MySQL tersedia sebagai contoh komentar; isi variabel tersebut di `.env` lokal untuk menggunakan MySQL sebagai database utama. Jangan memasukkan kredensial database atau nilai rahasia ke README maupun repository.

   **MySQL (database utama):** buat database, misalnya:

   ```sql
   CREATE DATABASE waruma_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   ```

   Atur koneksi pada `.env` lokal dengan kredensial MySQL Anda:

   ```dotenv
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=waruma_db
   DB_USERNAME=root
   DB_PASSWORD=
   ```

   Jika `DB_CONNECTION` tidak disetel, konfigurasi aplikasi saat ini fallback ke SQLite. Untuk menggunakan SQLite, pastikan file `database/database.sqlite` tersedia:

   ```bash
   touch database/database.sqlite
   ```

4. **Jalankan migrasi dan seeder**:

   ```bash
   php artisan migrate --seed
   ```

   `DatabaseSeeder` menjalankan `UserSeeder`, `KategoriSeeder`, `SatuanSeeder`, dan `BarangSeeder` untuk mengisi akun, kategori bertingkat, satuan, dan data barang. Seeder tidak mengisi transaksi atau catatan operasional.

   Akun lokal yang dibuat oleh `UserSeeder`:

   | Username | Password |
   |---|---|
   | `ani` | `admin123` |

   Kredensial ini hanya untuk pengembangan lokal. Ganti password setelah login dan jangan gunakan kredensial seed di lingkungan produksi.

5. **Buat tautan storage** untuk foto barang dan profil yang disimpan pada disk `public`:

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

   Buka alamat lokal yang ditampilkan oleh `php artisan serve` di browser. Untuk membangun aset statis, jalankan `npm run build`.

## Tim Pengembang

- **Fairuz Aqila Islami** — Backend Developer & Database Architecture
- **Muhammad Hanif Irsyad** — Project Manager, Architecture Coordinator & Use Case Designer
- **Taufiq Agustian** — System Requirements Analyst & Frontend Developer
- **Asyfa Rainy** — Business Analyst & Requirements Identification
- **Rizky** — Backend Support & Initial Layout Designer
