# Plan Landing Page Masjid Baituttabi'in

## 1. Ringkasan Project

Project ini adalah landing page untuk **Masjid Baituttabi'in** dengan konsep desain:

- Modern
- Islamic
- Religius
- Elegan
- Bersih
- Responsive
- Mudah dikembangkan

Website dibangun menggunakan:

```txt
HTML
Tailwind CSS CDN
JavaScript Vanilla
Google Fonts
Google Maps Embed
```

Target output awal:

```txt
1 file utama: index.html
```

Namun struktur kode tetap harus rapi agar mudah dikembangkan ke banyak file di kemudian hari.

---

## 2. Tujuan Website

Landing page ini dibuat untuk:

1. Mengenalkan Masjid Baituttabi'in kepada masyarakat.
2. Menampilkan jadwal sholat wilayah Kota Banjar, Jawa Barat.
3. Menjelaskan sejarah berdirinya masjid.
4. Menampilkan profil pendiri masjid.
5. Menampilkan kegiatan masjid.
6. Memudahkan pengunjung menemukan alamat dan menghubungi pengurus.

---

## 3. Struktur Halaman Final

Section yang digunakan:

```txt
1. Navbar
2. Hero Section
3. Jadwal Sholat
4. Sejarah Berdirinya Masjid
5. Profil Pendiri Masjid
6. Kegiatan Masjid
7. Kontak, Alamat, dan Google Maps
8. Footer
```

Section yang tidak digunakan:

```txt
- Tentang Masjid
- Galeri
```

---

## 4. Style Guide

### 4.1 Warna Utama

Gunakan palet warna berikut:

```txt
Primary Green     : #064E3B
Dark Green        : #022C22
Soft Green        : #ECFDF5
Gold              : #D4AF37
Soft Gold         : #F3E8B2
Cream Background  : #F8F5EE
White             : #FFFFFF
Dark Text         : #1F2937
Muted Text        : #6B7280
```

### 4.2 Nuansa Visual

Desain harus terasa:

```txt
Modern Islamic
Clean
Religius
Tidak terlalu ramai
Elegan
Nyaman dibaca
```

### 4.3 Font

Gunakan Google Fonts:

```html
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Poppins:wght@600;700;800&display=swap" rel="stylesheet">
```

Aturan font:

```txt
Heading : Poppins
Body    : Inter
```

### 4.4 Ornamen

Gunakan ornamen Islamic pattern secara halus.

Contoh penerapan:

```txt
- Background pattern opacity 5% - 10%
- Border card dengan aksen emas
- Divider berbentuk motif sederhana
- Tidak terlalu banyak dekorasi
```

---

## 5. Struktur Folder Rekomendasi

Walaupun output awal cukup satu file `index.html`, struktur project idealnya seperti ini:

```txt
masjid-baituttabiin/
│
├── index.html
│
├── assets/
│   ├── images/
│   │   ├── hero-masjid.jpg
│   │   ├── pendiri.jpg
│   │   └── pattern-islamic.svg
│   │
│   └── icons/
│
├── css/
│   └── style.css
│
└── js/
    └── app.js
```

Untuk tahap awal, semua CSS dan JS boleh ditulis di dalam `index.html`.

---

## 6. Detail Per Section

---

# Section 1: Navbar

## Tujuan

Navbar digunakan untuk navigasi cepat ke setiap section landing page.

## Isi Navbar

Menu:

```txt
Beranda
Jadwal Sholat
Sejarah
Pendiri
Kegiatan
Kontak
```

Button kanan:

```txt
Hubungi Kami
```

## Desain Navbar

Desktop:

```txt
- Fixed di atas
- Transparan saat berada di hero section
- Berubah menjadi background putih / hijau tua saat scroll
- Logo di kiri
- Menu di tengah atau kanan
- CTA button di kanan
```

Mobile:

```txt
- Logo di kiri
- Hamburger menu di kanan
- Menu dropdown saat hamburger diklik
```

## Behavior JavaScript

```txt
1. Saat halaman discroll lebih dari 50px:
   - Navbar berubah background
   - Tambahkan shadow halus

2. Saat klik hamburger:
   - Tampilkan / sembunyikan mobile menu

3. Saat klik menu:
   - Smooth scroll ke section tujuan
   - Mobile menu tertutup otomatis
```

## Contoh Logo Text

```txt
Masjid Baituttabi'in
```

Subtext kecil:

```txt
Kota Banjar, Jawa Barat
```

---

# Section 2: Hero Section

## Tujuan

Hero section menjadi kesan pertama pengunjung.

## Layout

Desktop:

```txt
- Background foto masjid full screen
- Overlay gelap transparan
- Konten teks di sebelah kiri
- Tinggi minimal 100vh
```

Mobile:

```txt
- Teks rata tengah
- Padding atas cukup besar karena navbar fixed
```

## Konten Hero

Judul utama:

```txt
Masjid Baituttabi'in
```

Subtitle:

```txt
Pusat Ibadah, Dakwah, dan Kebersamaan Umat
```

Deskripsi:

```txt
Masjid Baituttabi'in hadir sebagai tempat ibadah, pembinaan umat, dan pusat kegiatan keislaman masyarakat dengan semangat ukhuwah Islamiyah.
```

CTA Button:

```txt
1. Lihat Jadwal Sholat
2. Hubungi Pengurus
```

## Elemen Tambahan

Tambahkan quote Islami kecil:

```txt
"Dan sesungguhnya masjid-masjid itu adalah milik Allah."
```

## Desain

```txt
- Background image: assets/images/hero-masjid.jpg
- Overlay: bg-black/60
- Judul besar: text-4xl sampai text-6xl
- Aksen warna emas pada sebagian teks
- Button utama hijau/emas
```

---

# Section 3: Jadwal Sholat

## Tujuan

Menampilkan jadwal sholat untuk wilayah:

```txt
Kota Banjar, Jawa Barat
```

## Data Jadwal

Untuk tahap awal gunakan data manual di JavaScript.

Contoh:

```js
const prayerTimes = {
  subuh: "04:32",
  dzuhur: "11:52",
  ashar: "15:13",
  maghrib: "17:48",
  isya: "19:00"
};
```

Nanti bisa diganti menjadi data API.

## Opsi Integrasi API

Codex boleh menyiapkan struktur fungsi seperti:

```js
async function fetchPrayerTimes() {
  // TODO:
  // Ambil data jadwal sholat dari API
  // Untuk sementara gunakan fallback data manual
}
```

API jadwal sholat bersifat sebagai opsi lanjutan. API adalah mekanisme yang memungkinkan aplikasi saling berkomunikasi dan bertukar data, sehingga jadwal sholat bisa diambil otomatis dari sumber eksternal.

## Komponen yang Ditampilkan

```txt
- Judul section: Jadwal Sholat
- Lokasi: Kota Banjar, Jawa Barat
- Tanggal hari ini
- Jam digital realtime
- Countdown menuju waktu sholat berikutnya
- Card jadwal:
  - Subuh
  - Dzuhur
  - Ashar
  - Maghrib
  - Isya
```

## Behavior JavaScript

```txt
1. Menampilkan jam digital realtime.
2. Menampilkan tanggal hari ini dalam format Indonesia.
3. Menentukan waktu sholat berikutnya.
4. Menampilkan countdown menuju sholat berikutnya.
5. Highlight card waktu sholat berikutnya.
```

## Tampilan Card

Desktop:

```txt
5 card sejajar
```

Tablet:

```txt
2-3 kolom
```

Mobile:

```txt
1 kolom
```

## Contoh Label

```txt
Sholat berikutnya:
Dzuhur

Menuju adzan:
02:15:30
```

---

# Section 4: Sejarah Berdirinya Masjid

## Tujuan

Memberikan cerita historis tentang berdirinya Masjid Baituttabi'in.

## Layout

Desktop:

```txt
- Kiri: gambar masjid / ilustrasi sejarah
- Kanan: teks sejarah
```

Mobile:

```txt
- Gambar di atas
- Teks di bawah
```

## Sample Konten

```txt
Masjid Baituttabi'in berdiri atas dasar semangat masyarakat dalam membangun tempat ibadah yang nyaman, terbuka, dan bermanfaat bagi umat.

Berawal dari kebutuhan masyarakat akan pusat kegiatan keagamaan, para tokoh dan warga setempat bergotong royong mewujudkan pembangunan masjid ini.

Seiring waktu, Masjid Baituttabi'in terus berkembang menjadi pusat ibadah, dakwah, pendidikan Al-Qur'an, serta kegiatan sosial masyarakat.
```

## Elemen Tambahan

Bisa tambahkan timeline kecil:

```txt
Awal Gagasan
Gotong Royong Warga
Pembangunan Masjid
Pusat Kegiatan Umat
```

## Catatan

Konten sejarah masih sample dan harus mudah diganti.

---

# Section 5: Profil Pendiri Masjid

## Tujuan

Menampilkan tokoh pendiri masjid secara terhormat dan elegan.

## Layout

Desktop:

```txt
- Card besar
- Foto pendiri di kiri
- Informasi pendiri di kanan
```

Mobile:

```txt
- Foto di atas
- Informasi di bawah
```

## Sample Konten

Nama:

```txt
KH. Ahmad Baituttabi'in
```

Label:

```txt
Tokoh Pendiri Masjid
```

Deskripsi:

```txt
Beliau merupakan salah satu tokoh masyarakat yang memiliki perhatian besar terhadap perkembangan agama Islam dan pembinaan umat. Dengan semangat dakwah, kepedulian sosial, dan kebersamaan warga, beliau menjadi bagian penting dalam proses berdirinya Masjid Baituttabi'in.
```

## Foto

Gunakan placeholder:

```txt
assets/images/pendiri.jpg
```

Jika belum ada foto, gunakan placeholder avatar elegan.

---

# Section 6: Kegiatan Masjid

## Tujuan

Menampilkan aktivitas masjid agar terlihat aktif dan bermanfaat.

## Layout

Desktop:

```txt
Grid 4 kolom atau 3 kolom
```

Tablet:

```txt
2 kolom
```

Mobile:

```txt
1 kolom
```

## Daftar Kegiatan

```txt
1. Sholat Berjamaah
2. Pengajian Rutin
3. Kajian Islam
4. TPQ Anak-anak
5. Peringatan Hari Besar Islam
6. Santunan Anak Yatim
7. Kerja Bakti Masjid
8. Remaja Masjid
```

## Format Card

Setiap card berisi:

```txt
- Icon
- Judul kegiatan
- Deskripsi pendek
```

## Sample Deskripsi

### Sholat Berjamaah

```txt
Pelaksanaan sholat lima waktu secara berjamaah untuk mempererat ukhuwah antarjamaah.
```

### Pengajian Rutin

```txt
Kajian dan pengajian rutin sebagai sarana menambah ilmu agama dan memperkuat keimanan.
```

### TPQ Anak-anak

```txt
Pembelajaran membaca Al-Qur'an dan pendidikan dasar keislaman untuk anak-anak.
```

### Santunan Anak Yatim

```txt
Kegiatan sosial sebagai bentuk kepedulian masjid terhadap anak yatim dan masyarakat sekitar.
```

---

# Section 7: Kontak, Alamat, dan Google Maps

## Tujuan

Memudahkan pengunjung menemukan lokasi masjid dan menghubungi pengurus.

## Layout

Desktop:

```txt
- Kiri: informasi kontak
- Kanan: Google Maps embed
```

Mobile:

```txt
- Kontak di atas
- Maps di bawah
```

## Informasi Kontak

Sample:

```txt
Alamat:
Masjid Baituttabi'in
Kota Banjar, Jawa Barat

WhatsApp:
08xx-xxxx-xxxx

Email:
info@baituttabiin.or.id
```

## Button

```txt
1. Hubungi via WhatsApp
2. Buka di Google Maps
```

## Google Maps Embed

Gunakan iframe placeholder:

```html
<iframe
  src="https://www.google.com/maps/embed?pb=PLACEHOLDER"
  width="100%"
  height="350"
  style="border:0;"
  allowfullscreen=""
  loading="lazy"
  referrerpolicy="no-referrer-when-downgrade">
</iframe>
```

Catatan:

```txt
Link embed maps akan diganti nanti sesuai lokasi Masjid Baituttabi'in.
```

---

# Section 8: Footer

## Tujuan

Menutup halaman dengan informasi ringkas dan profesional.

## Isi Footer

```txt
- Nama Masjid
- Deskripsi singkat
- Menu cepat
- Kontak
- Copyright
```

## Contoh Copyright

```txt
© 2026 Masjid Baituttabi'in. Semua hak dilindungi.
```

---

## 7. Floating WhatsApp Button

Tambahkan floating button di kanan bawah.

## Tampilan

```txt
- Fixed bottom-right
- Icon WhatsApp
- Warna hijau
- Hover scale
```

## Link

```html
<a href="https://wa.me/628xxxxxxxxxx" target="_blank">
  Hubungi Pengurus
</a>
```

---

## 8. Fitur JavaScript yang Harus Ada

Minimal JavaScript:

```txt
1. Navbar berubah saat scroll
2. Mobile menu toggle
3. Smooth scroll
4. Jam digital realtime
5. Tanggal hari ini
6. Countdown sholat berikutnya
7. Highlight card sholat berikutnya
```

Optional:

```txt
1. Animasi reveal on scroll
2. Back to top button
3. Quote Islami berganti otomatis
```

---

## 9. Responsive Rules

### Desktop

```txt
- Container max width 1200px
- Hero text di kiri
- Grid kegiatan 4 kolom
- Jadwal sholat 5 card sejajar
```

### Tablet

```txt
- Grid kegiatan 2 kolom
- Jadwal sholat 2-3 kolom
```

### Mobile

```txt
- Navbar hamburger
- Hero text center
- Semua section 1 kolom
- Padding lebih kecil
- Button full width jika perlu
```

---

## 10. SEO Basic

Tambahkan meta tag dasar:

```html
<title>Masjid Baituttabi'in - Kota Banjar, Jawa Barat</title>
<meta name="description" content="Landing page resmi Masjid Baituttabi'in Kota Banjar, Jawa Barat. Informasi jadwal sholat, sejarah masjid, kegiatan, kontak, dan lokasi.">
<meta name="keywords" content="Masjid Baituttabi'in, Masjid Kota Banjar, Jadwal Sholat Banjar, Masjid Jawa Barat">
<meta name="author" content="Masjid Baituttabi'in">
```

Open Graph:

```html
<meta property="og:title" content="Masjid Baituttabi'in">
<meta property="og:description" content="Pusat ibadah, dakwah, dan kebersamaan umat di Kota Banjar, Jawa Barat.">
<meta property="og:image" content="assets/images/hero-masjid.jpg">
<meta property="og:type" content="website">
```

---

## 11. Accessibility

Pastikan:

```txt
- Semua gambar memiliki alt text
- Kontras warna cukup
- Button mudah diklik di mobile
- Font tidak terlalu kecil
- Navigasi bisa dipahami
- Iframe maps memiliki title
```

Contoh:

```html
<img src="assets/images/pendiri.jpg" alt="Foto pendiri Masjid Baituttabi'in">
```

---

## 12. Performance

Aturan:

```txt
- Gunakan image dengan ukuran terkompresi
- Gunakan lazy loading untuk gambar di bawah hero
- Jangan terlalu banyak library
- Tailwind CDN boleh untuk tahap awal
- JavaScript dibuat ringan
```

Contoh:

```html
<img src="assets/images/pendiri.jpg" loading="lazy" alt="Foto pendiri">
```

---

## 13. Animasi

Gunakan animasi sederhana:

```txt
- Hover card naik sedikit
- Button hover scale
- Smooth transition
- Reveal on scroll optional
```

Jangan menggunakan animasi berlebihan.

---

## 14. Checklist Implementasi Codex

Codex harus membuat:

```txt
[ ] File index.html
[ ] Struktur HTML semantic
[ ] Tailwind CDN
[ ] Google Fonts
[ ] Navbar responsive
[ ] Hero section dengan background image
[ ] Jadwal sholat dengan realtime clock
[ ] Countdown sholat berikutnya
[ ] Highlight sholat berikutnya
[ ] Section sejarah
[ ] Section profil pendiri
[ ] Section kegiatan
[ ] Section kontak dan maps
[ ] Floating WhatsApp button
[ ] Footer
[ ] Smooth scroll
[ ] Mobile menu
[ ] SEO meta tag
[ ] Responsive design
[ ] Komentar kode secukupnya
```

---

## 15. Prompt Eksekusi untuk Codex

Gunakan prompt berikut untuk meminta Codex membuat landing page:

```txt
Buatkan landing page Masjid Baituttabi'in menggunakan HTML, Tailwind CSS CDN, dan JavaScript vanilla dalam satu file index.html.

Ikuti plan berikut:

1. Buat desain modern Islamic, religius, clean, elegan, dan responsive.
2. Gunakan warna utama hijau tua #064E3B, dark green #022C22, gold #D4AF37, cream #F8F5EE, putih, dan text gelap.
3. Gunakan font Poppins untuk heading dan Inter untuk body.
4. Buat navbar fixed responsive:
   - Logo teks Masjid Baituttabi'in
   - Menu Beranda, Jadwal Sholat, Sejarah, Pendiri, Kegiatan, Kontak
   - Button Hubungi Kami
   - Mobile hamburger menu
   - Navbar berubah background saat scroll
5. Buat hero section full screen:
   - Background foto masjid
   - Overlay gelap
   - Text di sebelah kiri desktop dan center di mobile
   - Judul Masjid Baituttabi'in
   - Subtitle Pusat Ibadah, Dakwah, dan Kebersamaan Umat
   - Dua tombol CTA: Lihat Jadwal Sholat dan Hubungi Pengurus
6. Buat section Jadwal Sholat Kota Banjar, Jawa Barat:
   - Tampilkan tanggal hari ini
   - Tampilkan jam digital realtime
   - Tampilkan card Subuh, Dzuhur, Ashar, Maghrib, Isya
   - Gunakan data manual JavaScript sebagai fallback
   - Buat fungsi yang mudah diganti ke API nanti
   - Highlight waktu sholat berikutnya
   - Tampilkan countdown menuju sholat berikutnya
7. Buat section Sejarah Berdirinya Masjid:
   - Gunakan sample text sementara
   - Layout gambar + teks
   - Tambahkan timeline sederhana
8. Buat section Profil Pendiri:
   - Foto placeholder
   - Nama sample KH. Ahmad Baituttabi'in
   - Label Tokoh Pendiri Masjid
   - Deskripsi sample
9. Buat section Kegiatan Masjid:
   - Grid card responsive
   - Isi kegiatan: Sholat Berjamaah, Pengajian Rutin, Kajian Islam, TPQ Anak-anak, PHBI, Santunan Anak Yatim, Kerja Bakti, Remaja Masjid
   - Setiap card punya icon, judul, dan deskripsi pendek
10. Buat section Kontak dan Alamat:
   - Alamat Masjid Baituttabi'in, Kota Banjar, Jawa Barat
   - WhatsApp placeholder
   - Email placeholder
   - Button WhatsApp
   - Button buka Google Maps
   - Google Maps iframe placeholder
11. Buat footer elegan.
12. Tambahkan floating WhatsApp button di kanan bawah.
13. Tambahkan smooth scroll.
14. Tambahkan hover effect dan transition yang halus.
15. Pastikan responsive di desktop, tablet, dan mobile.
16. Tambahkan SEO meta tag dan Open Graph basic.
17. Kode harus rapi, mudah dibaca, dan diberi komentar seperlunya.
18. Jangan membuat section Tentang Masjid dan jangan membuat section Galeri.
```

---

## 16. Catatan Konten yang Perlu Diganti Nanti

Konten placeholder yang harus diganti setelah data asli tersedia:

```txt
1. Foto background hero masjid
2. Foto pendiri
3. Nama asli pendiri
4. Cerita sejarah asli
5. Nomor WhatsApp pengurus
6. Email
7. Alamat lengkap
8. Link Google Maps embed
9. Jadwal sholat dari API atau sumber resmi
```

---

## 17. Catatan Penting untuk Codex

```txt
- Jangan terlalu banyak efek visual.
- Fokus pada tampilan yang nyaman dan religius.
- Pastikan warna emas hanya sebagai aksen, bukan warna dominan.
- Pastikan hero tetap terbaca walaupun background foto ramai.
- Gunakan overlay gelap pada background hero.
- Jadwal sholat harus menjadi salah satu section paling menonjol.
- Mobile view harus rapi dan mudah digunakan.
- Semua link tombol boleh menggunakan placeholder terlebih dahulu.
```
