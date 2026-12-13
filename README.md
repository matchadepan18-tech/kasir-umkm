# KasirPro UMKM

Aplikasi kasir, produk dan stok, invoice, pembayaran DP, serta laporan keuangan UMKM.

## Fitur akses akun

- Pendaftaran dan login memakai email serta kata sandi pribadi.
- Saat Firebase belum dikonfigurasi, akun dan data disimpan pada browser saat ini dengan localStorage.
- Saat Firebase dikonfigurasi, autentikasi dan data dapat tersinkron melalui akun pengguna.

## Batasan situs statis

Akun dan data pada mode lokal tidak disinkronkan antarperangkat dan dapat hilang saat data browser dihapus. Jangan menyimpan kata sandi atau data sensitif di akun demo lokal. Untuk penggunaan lintas perangkat dan perlindungan data produksi, aktifkan Firebase Authentication dan Firestore dengan aturan akses per pengguna.
