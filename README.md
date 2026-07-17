# Excellent — Exelent Tiket

Landing page satu halaman untuk **Exelent Tiket** (jasa tiket pesawat, pemesanan via WhatsApp).

## Live Site

- **URL utama:** https://Excellent.zasha.online
- **URL default GitHub Pages:** https://muzadidil.github.io/Excellent/

## Struktur

- `index.html` — seluruh halaman (HTML + CSS + JS inline, tidak ada build step)
- `CNAME` — menunjuk ke `Excellent.zasha.online`, dipakai GitHub Pages untuk custom domain

## Hosting

Situs ini di-hosting via **GitHub Pages**, deploy langsung dari branch `main` folder root. Tidak ada proses build — cukup edit `index.html` dan push, perubahan otomatis live dalam beberapa menit.

## Cara update konten

1. Edit `index.html` langsung (bisa lewat GitHub web editor atau clone lokal)
2. Commit & push ke branch `main`
3. GitHub Pages otomatis rebuild — cek progres di tab **Actions** repo

## Pengaturan penting (kalau perlu setup ulang di kemudian hari)

- **Repo Settings → Pages**: Source = Deploy from branch `main` / root, Custom domain = `Excellent.zasha.online`, Enforce HTTPS = aktif
- **DNS**: subdomain `Excellent` di `zasha.online` di-CNAME-kan ke `muzadidil.github.io`
