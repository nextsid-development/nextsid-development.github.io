# Wiki pengguna NextSID

Panduan untuk operator desa, administrator, dan warga. NextSID dimulai pada 1 Desember 2026 dan belum memiliki rilis atau paket instalasi resmi.

## Memulai

- Baca [panduan instalasi](../wiki/index.html) dan periksa persyaratan hosting sebelum menyiapkan database.
- Installer web `/install` tersedia di source aplikasi, tetapi paketnya harus sudah memiliki dependency PHP `vendor/` dan aset `public/build/`.
- Gunakan database kosong yang dibuat khusus untuk tenant. Jangan memakai database produksi OpenSID atau membagikan data penduduk.

## Peran dan fitur

Administrator mengatur identitas tenant, akun operator, dan fitur desa. Operator menggunakan modul sesuai izin yang diberikan. Warga dapat menggunakan Layanan Mandiri jika layanan tersebut sudah dikonfigurasi dan tersedia pada instalasi.

Fitur dan workflow masih berkembang. Lihat README aplikasi untuk daftar fitur yang tersedia dan yang belum tersedia; kemiripan nama atau tampilan bukan jaminan parity.
