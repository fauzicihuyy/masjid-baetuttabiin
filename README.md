# Masjid Baituttabi'in Landing Page

Landing page resmi Masjid Baituttabi'in (Kota Banjar, Jawa Barat) berbasis **HTML**, **Tailwind CSS CDN**, dan **JavaScript Vanilla** dalam satu file `index.html`.

## Fitur

- Desain modern Islamic, clean, elegan, dan responsive
- Navbar fixed + perubahan style saat scroll
- Mobile menu (hamburger) + smooth scroll
- Hero section dengan background masjid
- Jadwal sholat dengan:
  - Jam digital realtime
  - Tanggal Indonesia
  - Penentuan sholat berikutnya
  - Countdown menuju adzan
  - Highlight card waktu terdekat
- Section sejarah, profil pendiri, kegiatan masjid
- Section kontak + embed Google Maps
- Floating WhatsApp button
- SEO meta tag dasar + Open Graph
- Accessibility dasar (`alt` gambar, `title` iframe)

## Struktur Project

```txt
masjid-baetuttabiin/
├── index.html
└── images/
    ├── masjid.webp
    └── mosque.ico
```

## Cara Menjalankan

Karena ini project statis, cukup buka file berikut di browser:

- `index.html`

Untuk pengalaman development yang lebih nyaman, bisa menggunakan local server sederhana (mis. VS Code Live Server).

## Kustomisasi Konten

Bagian berikut disiapkan agar mudah diganti:

1. Nomor WhatsApp pengurus
2. Email resmi
3. Data profil pendiri
4. Narasi sejarah masjid
5. Data jadwal sholat (saat ini fallback manual di JavaScript)
6. Link/maps jika ada pembaruan lokasi

## Integrasi Jadwal Sholat API (Opsional)

Di `index.html` sudah ada struktur fungsi berikut:

- `fetchPrayerTimes()`

Saat ini fungsi tersebut mengembalikan data fallback manual. Anda bisa menggantinya dengan fetch dari API jadwal sholat resmi tanpa mengubah struktur UI utama.

## Catatan Teknis

- Font:
  - Heading: **Poppins**
  - Body: **Inter**
- Framework CSS: **Tailwind CDN**
- JavaScript: **Vanilla** (tanpa library tambahan)

## Lisensi

Konten dan penggunaan project mengikuti kebijakan internal pengelola Masjid Baituttabi'in.
