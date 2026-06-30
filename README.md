# Portfolio Website — Bagus Taufik Hidayat

Website personal branding profesional untuk IT Support & Network Engineer, dibangun dengan HTML, CSS, dan JavaScript murni (tanpa framework, tanpa proses build) supaya ringan dan mudah di-deploy ke mana saja.

## Struktur Folder

```
portfolio-website/
├── index.html              # Semua konten & struktur halaman
├── css/style.css            # Styling (tema gelap elegan)
├── js/script.js             # Interaksi: menu mobile, animasi scroll, dll
└── assets/
    ├── Bagus-Taufik-Hidayat-CV.pdf   # File CV untuk tombol "Download CV"
    └── images/
        ├── profile.jpg               # ⚠️ GANTI dengan foto profesional Anda
        └── favicon.svg
```

## Sebelum Deploy: Ganti Foto Profil

Foto jas hitam yang Anda lampirkan di chat belum tersimpan sebagai file di komputer, jadi saat ini website memakai avatar inisial "BTH" sebagai cadangan otomatis. Untuk memasang foto asli:

1. Simpan foto Anda (format `.jpg`) ke folder `assets/images/`.
2. Beri nama persis **`profile.jpg`** (timpa file yang sudah ada).
3. Refresh halaman — foto akan otomatis muncul menggantikan avatar "BTH".

Rekomendasi: foto rasio persegi (1:1), minimal 600x600px, pencahayaan jelas seperti foto jas yang Anda kirim — itu sudah sangat profesional.

## Menjalankan di Lokal (Opsional, untuk cek tampilan)

Cukup buka `index.html` langsung di browser, atau jalankan local server:

```bash
cd portfolio-website
python -m http.server 5500
```

Lalu buka `http://localhost:5500` di browser.

## Cara Deploy (Pilih Salah Satu)

### Opsi 1 — Netlify Drop (Paling Mudah, Tanpa Akun Git)

1. Buka https://app.netlify.com/drop
2. Drag & drop folder `portfolio-website` ke halaman tersebut.
3. Selesai — Netlify langsung memberi URL publik (mis. `nama-acak.netlify.app`).
4. Untuk custom domain atau nama subdomain yang lebih rapi: masuk ke **Site settings → Change site name**, atau hubungkan domain sendiri di **Domain settings**.

### Opsi 2 — Vercel (Lewat CLI, gratis)

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```
2. Masuk ke folder project:
   ```bash
   cd portfolio-website
   vercel login
   vercel
   ```
3. Ikuti instruksi di terminal (pilih default untuk semua pertanyaan). Setelah selesai, Vercel akan memberi URL publik.
4. Untuk update di kemudian hari, cukup jalankan `vercel --prod` lagi dari folder yang sama.

### Opsi 3 — GitHub Pages (Cocok jika ingin tersambung ke GitHub)

1. Buat repository baru di GitHub, misalnya `portfolio-website`.
2. Inisialisasi git dan push:
   ```bash
   cd portfolio-website
   git init
   git add .
   git commit -m "Initial commit: personal portfolio website"
   git branch -M main
   git remote add origin https://github.com/USERNAME/portfolio-website.git
   git push -u origin main
   ```
3. Di GitHub: buka repo → **Settings → Pages** → pada **Source** pilih branch `main` dan folder `/ (root)` → **Save**.
4. Tunggu 1–2 menit, situs akan aktif di `https://USERNAME.github.io/portfolio-website/`.

### Opsi 4 — Custom Domain (jika sudah punya domain sendiri)

Setelah deploy via Netlify atau Vercel:
- **Netlify**: Site settings → Domain management → Add custom domain → ikuti instruksi untuk mengarahkan DNS (biasanya menambahkan record `CNAME` atau `A`).
- **Vercel**: Project → Settings → Domains → masukkan domain → ikuti instruksi DNS yang muncul.

Proses propagasi DNS biasanya memakan waktu beberapa menit hingga 24 jam.

## Mengisi Link Sosial Media

Beberapa link di `index.html` masih perlu disesuaikan:
- **LinkedIn** — cari elemen dengan class `link-linkedin` di `index.html`, ganti `href="#"` dengan URL profil LinkedIn Anda.
- **WhatsApp, Email, YouTube, Instagram** — sudah otomatis terisi sesuai data dari CV (`bagusth26@gmail.com`, `+62 857 1021 6163`, `Digitals_Minds`, `@techjourney_id`). Cek kembali apakah sudah sesuai.

## Update Konten di Kemudian Hari

Semua teks (pengalaman kerja, sertifikasi, skill, dll.) ada langsung di `index.html` dalam bentuk HTML biasa — tinggal cari section yang sesuai (mis. `<section id="experience">`) dan edit teksnya, tidak perlu proses build apa pun. Setelah edit, deploy ulang dengan cara yang sama seperti di atas.
