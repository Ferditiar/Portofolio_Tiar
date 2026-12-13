# Portofolio — Muhammad Ferditiar Yusuf

Website portofolio pribadi **Muhammad Ferditiar Yusuf** yang menampilkan profil singkat, daftar project, riwayat pendidikan, pengalaman magang, serta tautan CV dengan tampilan **Glassmorphism** bernuansa **Biru / Cyan modern**.

🌐 **Live Website (GitHub Pages):** [https://ferditiar.github.io/Portofolio_Tiar/](https://ferditiar.github.io/Portofolio_Tiar/)

---

## ✨ Fitur Utama

- **Sidebar Profil & Kontak Interaktif** — Menampilkan foto profil, bidang (*Teknologi Informasi*), kontak (Email, Telepon, Tanggal Lahir, Lokasi), tautan LinkedIn, serta tombol *Show Contacts* pada tampilan mobile.
- **Navigasi Halaman Tanpa Reload** — Perpindahan tab **Tentang** dan **Pendidikan** secara instan menggunakan Vanilla JavaScript (`assets/js/script.js`).
- **Daftar Project** — Menampilkan 4 project utama:
  1. **Seblak Sambalado Padang** — Sistem informasi penjualan berbasis web dengan katalog menu, pemesanan online, dan pengelolaan data penjualan.
  2. **Sistem Pakar Penyakit Pada Anak** — Aplikasi web deteksi dan diagnosa penyakit anak berbasis sistem pakar dan analisis gejala.
  3. **Teman Lansia** — Aplikasi layanan pendampingan lansia berbasis web untuk pemesanan layanan, manajemen jadwal pendamping, dan administrasi data.
  4. **Deteksi Hama Pada Tanaman** — Aplikasi Computer Vision berbasis web menggunakan model YOLOv11 untuk deteksi hama melalui foto, kamera, maupun *live stream*.
- **Riwayat Pendidikan, Magang & CV** — Timeline riwayat pendidikan (Universitas Gunadarma & SMAN 1 Tambun Utara), pengalaman magang di Lembaga Pemasyarakatan Kelas 2A Bekasi (*Pengelola BMN*), serta tombol akses langsung ke file CV PDF.
- **Desain Glassmorphism Responsif** — Kartu kaca transparan (`backdrop-filter: blur`), latar belakang ambient orb & grid, tipografi *Plus Jakarta Sans* & *Space Grotesk*, serta navbar mengambang yang menyesuaikan ukuran layar desktop dan mobile.

---

## 🛠️ Teknologi yang Digunakan

- **HTML5**
- **CSS3** (Custom Properties, Glassmorphism, Flexbox, CSS Grid, Media Queries)
- **JavaScript (Vanilla JS)**
- **Google Fonts** (*Plus Jakarta Sans* & *Space Grotesk*)
- **Ionicons**

---

## 📁 Struktur Proyek

```text
portofolioferdi/
├── index.html
├── README.md
└── assets/
    ├── css/
    │   └── style.css
    ├── js/
    │   └── script.js
    ├── images/
    │   ├── Pas Foto 4x6.jpg
    │   ├── blog-1.jpg
    │   ├── blog-2.jpg
    │   ├── blog-3.jpg
    │   └── blog-4.jpg
    └── pdf/
        └── CV_Muhammad_Ferditiar_Yusuf_EN.pdf
```

---

## 🚀 Cara Menjalankan Secara Lokal

1. Clone repository ini:
   ```bash
   git clone https://github.com/Ferditiar/Portofolio_Tiar.git
   ```
2. Buka file `index.html` langsung di browser, atau letakkan folder di `htdocs` (XAMPP) lalu akses melalui `http://localhost/portofolioferdi/`.
