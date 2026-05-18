# Secret Admirer Website

Website romantis anonim dengan tiga halaman yang dirancang khusus untuk menyampaikan perasaan secara diam-diam. Menggunakan estetika pink yang lembut, dekorasi yang manis, dan catatan cinta yang bittersweet.

## Fitur Utama

Website ini dibangun dengan pendekatan mobile-first dan dioptimalkan untuk layar smartphone mulai dari 390px ke atas. Terdiri dari tiga halaman utama yang saling terhubung: landing page, halaman home, dan halaman surat cinta.

Setiap halaman dilengkapi dengan background gradient pink yang berbeda, dekorasi mengambang dengan animasi smooth, dan efek interaktif seperti partikel hati yang jatuh, jejak sparkle saat mouse bergerak, serta custom cursor berbentuk hati.

Audio player terintegrasi di footer dengan dua lagu romantis Indonesia yang bisa diputar langsung dari website. Semua elemen visual menggunakan glass morphism effect dengan shadow yang lembut dan animasi yang halus.

Yang paling penting, website ini sepenuhnya anonim. Tidak ada identitas pengirim di manapun dalam konten atau kode.

## Struktur Folder

```
meyra-website/
├── index.html          # Halaman landing dengan loading screen
├── home.html           # Halaman utama dengan greeting dan love notes
├── open.html           # Halaman surat cinta dan playlist
└── assets/
    ├── css/style.css   # Styling global dan animasi
    ├── images/
    │   ├── papp*.jpg   # Foto-foto
    │   └── deco/       # Gambar dekorasi
    └── song/
        ├── lagu1.mp3   # Fall In Love Alone – Stacey Ryan
        └── lagu2.mp3   # Sempurna – Andra and The Backbone
```

## Cara Menggunakan

Cukup clone atau download repository ini, lalu buka file `index.html` di browser. Tidak perlu build process atau instalasi dependencies apapun karena website ini menggunakan HTML, CSS, dan vanilla JavaScript murni.

Navigasi antar halaman dilakukan dengan klik tombol atau card yang tersedia. Audio player di footer bisa diklik untuk memutar atau pause lagu.

## Desain dan Estetika

Website menggunakan palet warna pink yang hangat: blush pink, rose, peach, dan lavender pink. Typography menggunakan kombinasi Playfair Display untuk heading dan Nunito untuk body text, memberikan kesan elegan namun tetap friendly.

Style visual menerapkan glass morphism dengan backdrop blur, border transparan, dan shadow yang soft. Semua animasi dibuat smooth dengan timing yang natural. Tone keseluruhan adalah mysterious, poetic, bittersweet, namun tetap soft dan cute.

## Detail Halaman

**index.html** adalah halaman pertama yang pengunjung lihat. Dimulai dengan loading screen yang menampilkan animasi typewriter effect, kemudian muncul pesan mystery dengan dekorasi mengambang di sekitarnya. Ada tombol call-to-action yang mengarah ke halaman home.

**home.html** menampilkan greeting yang berubah sesuai waktu (pagi, siang, sore, atau malam). Terdapat tiga card foto dengan caption yang sweet, delapan love notes yang bisa di-scroll horizontal, gallery foto dengan masonry layout, dan berbagai badge lucu. Footer dilengkapi audio player untuk lagu Sempurna.

**open.html** adalah halaman inti yang berisi surat cinta lengkap. Dimulai dengan profile header, dilanjutkan dengan letter card yang berisi paragraf-paragraf perasaan yang ditulis dengan hati-hati. Ada tabel playlist yang bisa diklik untuk memutar lagu, gallery foto tambahan, dan ending quote yang menyentuh. Footer menampilkan audio player untuk lagu Fall In Love Alone.

## Teknologi yang Digunakan

Website ini dibangun dengan HTML5 dan CSS3 modern yang memanfaatkan CSS variables dan keyframe animations. JavaScript vanilla digunakan untuk semua interaksi dan efek dinamis tanpa framework tambahan.

Bootstrap 5.2 digunakan hanya untuk grid system dan utility classes, bukan untuk komponen UI. AOS 2.3.1 ditambahkan untuk scroll animations yang smooth. Font dari Google Fonts: Playfair Display dan Nunito.

## Kompatibilitas Browser

Website ini telah diuji dan berjalan dengan baik di Chrome, Edge, Firefox, dan Safari. Juga kompatibel dengan browser mobile di iOS dan Android. Untuk pengalaman terbaik, disarankan menggunakan Chrome atau Edge versi terbaru.

## Catatan Penting

Website ini dibuat sebagai media penyampaian perasaan secara anonim. Tidak ada informasi pengirim yang disertakan di dalam kode maupun konten. Semua referensi menggunakan kata "seseorang" atau "someone" untuk menjaga anonimitas.

---

Dibuat dengan penuh perhatian untuk seseorang yang spesial.
