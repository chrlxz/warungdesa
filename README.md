**Warung Desa — Web E-Commerce UMKM Lokal**

Tentang Proyek
Warung Desa adalah platform e-commerce berbasis web yang dirancang untuk mendukung digitalisasi UMKM lokal melalui katalog produk digital dan sistem pemesanan online yang sederhana dan cepat.
Melalui aplikasi ini, pelanggan dapat menjelajahi kategori produk, mencari produk secara dinamis, dan melakukan pemesanan langsung melalui WhatsApp. Di sisi pengelola, tersedia dashboard administrator untuk mengelola data produk dan informasi toko secara terpusat.

Fitur Utama
Halaman Pengguna (Customer)
- Katalog Produk & Produk Terbaru: Menampilkan daftar produk lengkap beserta foto, nama produk, dan harga (Rupiah).
- Kategori Produk: Pengelompokan produk untuk memudahkan navigasi (seperti Alat Elektronik, Pakaian, Minuman, dan Makanan).
- Pencarian Produk Dinamis: Kolom pencarian untuk menemukan produk dengan cepat berdasarkan kata kunci.
- Pemesanan Langsung via WhatsApp: Integrasi pemesanan langsung ke WhatsApp penjual agar proses transaksi lebih praktis.

Halaman Administrator (Admin)
- Dashboard Admin: Halaman pengelolaan toko yang terpisah dari halaman publik.
- Manajemen Data (CRUD): Tambah, lihat, ubah, dan hapus data produk serta pengelolaan kategori.
- Manajemen Informasi Toko: Memperbarui informasi toko dan kontak yang digunakan untuk pemesanan.

Teknologi yang Digunakan
- Backend: PHP
- Database: MySQL
- Frontend: HTML5, CSS3 (tambahkan Bootstrap/JavaScript jika digunakan)
- Web Server Lokal: Apache (XAMPP)
- Integrasi: WhatsApp Direct Link (wa.me)

Prasyarat
Pastikan perangkat Anda sudah terpasang:
- XAMPP
 (Apache & MySQL) atau web server lokal lain (Laragon/WAMP)
- Web browser modern (Chrome, Edge, Firefox)
- Git (opsional, untuk clone repository)

Cara Menjalankan di Lokal (XAMPP)
1.  Clone atau unduh repository ini ke dalam folder htdocs XAMPP:
    cd C:\xampp\htdocs
    git clone https://github.com/<username>/warungdesa.git
    (Atau ekstrak file ZIP ke C:\xampp\htdocs\warungdesa.)
2. Jalankan Apache dan MySQL melalui XAMPP Control Panel.
3. Buat database dan import file SQL:
    - Buka http://localhost/phpmyadmin di browser.
    - Buat database baru (misalnya db_warungdesa).
    - Pilih tab Import, lalu pilih file .sql yang tersedia di dalam folder proyek (misalnya database/db_warungdesa.sql).
    - Klik Import / Go.
4. Sesuaikan konfigurasi database: Buka file koneksi database di proyek Anda (misalnya db.php atau config/koneksi.php), lalu sesuaikan nilainya:
    $hostname = 'localhost';
    $username = 'root';
    $password = '';
    $dbname   = 'db_warungdesa';
5. Buka aplikasi di browser:
    http://localhost/warungdesa/


Cara Deploy ke Hosting (Production)
Jika ingin mengonlinekan Warung Desa menggunakan shared hosting (cPanel):
1. Kompres & upload file proyek
- Kompres isi folder warungdesa menjadi .zip.
- Upload ke folder public_html (atau subdomain) melalui File Manager di cPanel, lalu ekstrak.
2. Buat database di hosting
- Buka menu MySQL Databases di cPanel.
- Buat database baru, buat user database, lalu hubungkan user ke database dengan All Privileges.
3. Import database
- Buka phpMyAdmin dari cPanel.
- Pilih database yang baru dibuat, lalu import file .sql proyek Anda.
4. Perbarui file koneksi database
- Edit file koneksi (db.php / koneksi.php) sesuai nama database, username, dan password dari cPanel.
5. Cek konfigurasi akhir
- Pastikan nomor WhatsApp penjual sudah menggunakan format internasional (contoh: 6281234567890).
- Pastikan folder upload gambar memiliki izin tulis (write permission) yang sesuai.
- Aktifkan SSL/HTTPS di hosting agar website aman diakses.


Struktur Folder 

warungdesa/

├── css/                # File stylesheet

├── img/                # Aset gambar / ikon

├── produk/             # Folder penyimpanan foto produk

├── db.php              # Koneksi database MySQL

├── index.php           # Halaman utama (katalog, kategori, pencarian)

├── produk.php          # Halaman daftar produk

├── detail-produk.php   # Halaman detail produk & pesan via WhatsApp

├── login.php           # Login administrator

├── keluar.php          # Logout administrator

├── dashboard.php       # Dashboard admin

├── data-kategori.php   # Data kategori produk (admin)

├── edit-kategori.php   # Edit kategori produk (admin)

├── data-produk.php     # Data produk (admin)

├── edit-produk.php     # Edit produk (admin)

└── README.md

Catatan Pengembangan Selanjutnya
Beberapa ide pengembangan ke depan:
- Keranjang belanja (multi-produk dalam satu pesanan WhatsApp)
- Halaman riwayat transaksi dan laporan penjualan
- Autentikasi password admin yang lebih aman (enkripsi password_hash)
- Optimasi tampilan responsif penuh untuk perangkat mobile
