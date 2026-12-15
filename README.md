# APZAL_OPREKER — Portofolio

🌐 **Live:** https://zallxdpe.github.io/apzal-portofolio/

Situs portofolio satu halaman untuk **Afzal Rafael Hafizul Haqi**, developer bot WhatsApp.
HTML + CSS + JS tangan sendiri. Tanpa framework, tanpa build step, tanpa Rust/WASM.

## Isi

```
index.html                 halaman utama (semua CSS + JS ada di dalam file ini)
assets/hero.jpg            foto potret utama
assets/hero-detail.jpg     potret detail (galeri)
assets/avatar.jpg          avatar ilustrasi APZAL_OPREKER
assets/aura.jpg            visual karakter petir (galeri)
assets/og.jpg              gambar kartu share 1200x630
assets/favicon.svg         ikon tab
assets/fonts/*.woff2       font self-hosted (Chakra Petch, Plus Jakarta Sans, JetBrains Mono)
.nojekyll                  supaya GitHub Pages tidak memproses lewat Jekyll
```

## Isi halaman

1. **Hero** — nama besar, peran, tombol WhatsApp, strip fakta.
2. **Tentang** — profil singkat + data diri + avatar APZAL_OPREKER.
3. **Keahlian** — tabel keahlian + contoh log terminal.
4. **Layanan** — 4 kartu: Script Bot WhatsApp, Rename dan Migrasi Bot, Integrasi API dan Otomasi,
   Landing Page dan Desain Web. Tiap kartu ada tombol order ke WhatsApp dengan pesan praterisi.
5. **Galeri** — carousel yang bisa digeser (drag/swipe), tombol panah, dan dukungan panah keyboard.
6. **Kontak** — WhatsApp, TikTok, Instagram, Facebook.

Tema: hitam AMOLED + panel kaca (glassmorphism). Animasi masuk memakai `IntersectionObserver`
dan otomatis dimatikan kalau perangkat memilih `prefers-reduced-motion`.

## Deploy

Repo ini sudah disetel sebagai GitHub Pages dari branch `main`, folder root.
Alamatnya: https://zallxdpe.github.io/apzal-portofolio/

Kalau ada perubahan: edit file, lalu commit dan push ke `main`. Situs ikut ter-update
sendiri dalam 1-2 menit.

## Cara ganti isi

- **Teks**: buka `index.html`, cari bagian yang mau diubah.
- **Foto**: timpa file di `assets/` dengan nama yang sama. Rasio yang dipakai:
  `hero.jpg` 2:3.7 (potret tinggi), `avatar.jpg` 1:1, `aura.jpg` 16:9, `hero-detail.jpg` 1:1.
- **Nomor WhatsApp**: ganti semua `6285185071574` di `index.html` (termasuk `?text=` di tombol layanan).
- **Layanan**: cari blok `<article class="svc svc-a">` di bagian Layanan.
- **Kartu share (og.jpg)**: ganti dengan gambar 1200x630.

## Catatan

Semua tautan kontak ada di `index.html` bagian Kontak: WhatsApp, TikTok, Instagram, Facebook.
