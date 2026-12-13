# KasirPro UMKM - Kasir Online, Invoice & Laporan

Aplikasi kasir sederhana untuk usaha UMKM. Kelola transaksi, produk dan stok, buat invoice cetak, dan lihat laporan penjualan.

## Mulai
1. Aktifkan GitHub Pages melalui **Settings → Pages** pada repository ini.
2. Buat akun usaha pada tab **Daftar**. Kata sandi wajib memiliki minimal 12 karakter dengan huruf besar, angka, dan simbol.
3. Login menggunakan akun yang telah dibuat.

## Penyimpanan dan keamanan
Aplikasi statis ini menyimpan akun, produk, transaksi, dan invoice di browser perangkat yang digunakan. Data tidak disinkronkan antardevais atau server dan dapat hilang jika data browser dihapus. PBKDF2 melindungi penyimpanan kata sandi lokal, tetapi ini bukan autentikasi backend. Jangan gunakan untuk data bisnis sensitif atau sistem multi-pengguna.
