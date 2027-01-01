# Jam Analog Material You (PWA)

Aplikasi web progresif (**PWA**) sederhana yang menghadirkan **Jam Analog**, **Alarm**, dan **Stopwatch** dengan bahasa desain **Material You (Material Design 3 / AOSP)**.

## Isi Paket
- `index.html` — Antarmuka utama, logika jam, alarm (`localStorage` + Web Audio API), stopwatch, serta pendaftaran Service Worker.
- `manifest.json` — Konfigurasi PWA (`standalone`, warna tema, ikon).
- `icon.svg` — Ikon vektor aplikasi.
- `service-worker.js` — Dukungan *offline* dengan strategi *Cache First*.

## Cara Menjalankan
1. Ekstrak file `.zip` ini ke satu folder.
2. Jalankan folder tersebut lewat server lokal (misalnya ekstensi **Live Server** di VS Code, `npx serve`, atau `python3 -m http.server`) atau unggah ke hosting HTTPS seperti **GitHub Pages**, **Netlify**, atau **Vercel**.
3. Buka di browser (Chrome/Edge), lalu pilih **Instal aplikasi** atau **Tambahkan ke layar utama**.
