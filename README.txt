PORTOFOLIO PRIBADI — PANDUAN SINGKAT
=====================================

STRUKTUR FOLDER
----------------
portofolio-website/
├── index.html          -> semua konten halaman
├── css/style.css        -> semua styling & animasi
├── js/script.js         -> interaktivitas (menu, scroll, spotlight, dsb)
├── images/              -> taruh foto profil & screenshot proyek di sini
└── README.txt           -> file ini

CARA MEMBUKA
-------------
Cukup double-click file "index.html", akan terbuka langsung di browser.
Tidak perlu server, tidak perlu install apapun.

MENGGANTI FOTO PROFIL
-----------------------
1. Simpan fotomu di folder images/ dengan nama "profile.jpg"
   (atau .png / .webp — sesuaikan nama file di index.html)
2. Di index.html cari baris:
   <img src="images/profile.jpg" ...>
   Ganti "profile.jpg" sesuai nama file fotomu.
3. Jika file tidak ditemukan, akan otomatis muncul placeholder
   (kotak dengan ikon kamera) supaya layout tidak rusak.

MENGGANTI TEKS (Nama, Tagline, About, dst)
--------------------------------------------
Semua teks ada langsung di index.html, cari dan ganti bagian:
- "Nama Kamu"                -> nama asli kamu
- Bagian <p class="hero-tagline">  -> tagline kamu
- Bagian #about                -> ceritamu sendiri
- Bagian #hobi                 -> ganti/tambah hobi (copy 1 blok .hobi-card)
- Bagian #organisasi           -> ganti riwayat organisasi (copy 1 blok .timeline-item)
- Bagian #proyek               -> ganti proyek + link demo/source code asli
- Bagian #kontak (footer)      -> ganti link GitHub, Instagram, Email, LinkedIn

MENAMBAH PROYEK / HOBI / ORGANISASI BARU
-------------------------------------------
Cukup copy salah satu blok yang sudah ada (misal 1 <article class="project-card">
atau 1 <div class="hobi-card"> atau 1 <div class="timeline-item">), lalu paste
di bawahnya dan ubah isinya. Layout akan otomatis menyesuaikan (grid/timeline).

MENAMBAH SCREENSHOT PROYEK
-----------------------------
Di dalam setiap <div class="project-media"> ada <div class="project-placeholder">.
Ganti dengan:
   <img src="images/proyek1.png" alt="Screenshot Proyek 1">
dan hapus div placeholder-nya.

WARNA & FONT
-------------
Semua warna diatur lewat variabel di bagian paling atas css/style.css
(di dalam :root { ... }). Ubah nilai hex di sana untuk mengubah tema
warna di seluruh halaman sekaligus.

RESPONSIVE
-----------
Sudah diatur otomatis untuk HP (mobile), tablet, dan desktop —
tidak perlu diubah apapun. Menu akan berubah jadi hamburger di layar kecil.

Selamat mengembangkan portofoliomu! 🚀
