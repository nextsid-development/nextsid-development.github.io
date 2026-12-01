# NextSID Wiki

Bismillah. Ini adalah source situs dokumentasi statis untuk pengguna dan pengembang NextSID. Repository dibuat terpisah dari aplikasi supaya panduan dapat dibaca melalui GitHub Pages.

## Struktur

- `index.html` — pengenalan proyek dan pintasan dokumentasi.
- `wiki/` — panduan pengguna/operator desa.
- `tema/` — panduan pengembangan tema.
- `modul/` — status dan kontrak modul.
- `widget/` — status dan kontrak widget.
- `api/` — status dokumentasi API.
- `assets/` — logo aplikasi dan stylesheet situs.

## Menayangkan melalui GitHub Pages

1. Buka **Settings → Pages** pada repository ini.
2. Pada **Build and deployment**, pilih **Deploy from a branch**.
3. Pilih branch `main`, folder `/ (root)`, lalu simpan.
4. Tunggu status deploy selesai dan gunakan URL Pages yang ditampilkan GitHub.

Situs ini HTML/CSS statis, tidak memerlukan build, secret, domain tenant, atau data aplikasi. Belum ada GitHub Release untuk NextSID; halaman ini tidak menyatakan aplikasi siap produksi.

## Memperbarui dokumentasi

Perbarui halaman HTML dan README pada kategori yang sama. Gunakan hanya contoh data generik. Jangan unggah `.env`, konfigurasi tenant, kredensial Tunnel, database, backup, unggahan desa, NIK, atau data warga.
