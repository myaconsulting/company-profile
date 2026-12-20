# MYA Consulting — Website

Website resmi **MYA Consulting** (PT. Mitra Yasa Amanah): konsultan akuntansi, laporan keuangan, dan koperasi di Bogor.

Situs statis (HTML + CSS + sedikit JavaScript), tanpa proses build.

## Struktur

```
index.html                 Halaman utama
layanan/<nama-layanan>/    Enam halaman layanan (masing-masing index.html)
logo.png, og-image.png     Logo dan gambar pratinjau saat tautan dibagikan
favicon-32.png, favicon-192.png, apple-touch-icon.png
robots.txt, sitemap.xml    Berkas untuk mesin pencari
CNAME                      Domain kustom untuk GitHub Pages
```

## Menayangkan lewat GitHub Pages

1. Unggah seluruh isi folder ini ke repositori (file berada di root, bukan di dalam subfolder).
2. Settings → Pages → Source: *Deploy from a branch* → branch `main`, folder `/ (root)`.
3. Di kolom *Custom domain*, isi `myaconsulting.xyz`, lalu Save. Lakukan ini **sebelum** mengatur DNS.
4. Di penyedia domain, buat 4 A record untuk `@`:
   `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
5. Buat CNAME untuk `www` yang menunjuk ke `<username>.github.io` (tanpa nama repositori).
6. Setelah DNS aktif (bisa sampai 24 jam), centang **Enforce HTTPS**.
7. Daftarkan situs di Google Search Console dan kirim `https://myaconsulting.xyz/sitemap.xml`.

Catatan: GitHub Free hanya menyediakan Pages untuk repositori publik.

## Mengubah isi

- Teks dan layanan halaman utama: `index.html`.
- Halaman layanan: `layanan/<nama>/index.html`.
- Nomor WhatsApp: `6287731655758` (cari di semua berkas HTML).
- Alamat domain pada canonical, gambar pratinjau, dan sitemap memakai `https://myaconsulting.xyz`.
- Setelah menambah atau menghapus halaman, perbarui `sitemap.xml`.

## Kontak

PT. Mitra Yasa Amanah · Jl. Raya Wangun No. 10, Kel. Sindangsari, Kec. Bogor Timur, Kota Bogor 16146
WhatsApp +62 877-3165-5758 · mya.consulting57@gmail.com
