<div align="center">
  <img src="icon.svg" alt="Logo SanzzAI" width="80" height="80" />
  <h1>SanzzAI</h1>
  <p><strong>Chat AI, QR Code Generator & Scanner, Password Aman, dan Tools Praktis dalam Satu Aplikasi Ringan.</strong></p>

  <p>
    <a href="https://sanzzai.pages.dev/">
      <img src="https://img.shields.io/badge/Demo-sanzzai.pages.dev-1A56DB?style=for-the-badge&logo=cloudflarepages&logoColor=white" alt="Live Demo" />
    </a>
    <img src="https://img.shields.io/badge/Platform-Web%20%7C%20PWA%20%7C%20Android-2EA44F?style=for-the-badge" alt="Platform" />
    <img src="https://img.shields.io/badge/UI-Tailwind%20CSS%20%7C%20Material%203-38B2AC?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  </p>
</div>

---

## 📖 Tentang Proyek

**SanzzAI** adalah aplikasi web progresif (PWA) serbaguna yang dirancang ringan, cepat, dan gratis untuk digunakan sehari-hari. Mengusung tampilan modern bergaya **Material Design 3**, SanzzAI menggabungkan asisten Chat AI dengan berbagai alat utilitas penting—mulai dari pembuat dan pemindai QR Code hingga generator kata sandi—yang berjalan mulus baik di browser maupun sebagai aplikasi Android.

🌐 **Coba Langsung:** [https://sanzzai.pages.dev/](https://sanzzai.pages.dev/)

---

## ✨ Fitur Utama

- 🤖 **Chat AI Interaktif**
  Mendukung format balasan **Markdown** secara penuh (blok kode, tabel, daftar, teks tebal/miring) dengan sanitasi HTML otomatis untuk menjaga keamanan dari celah XSS.
- 📷 **QR Code Generator & Scanner**
  Buat kode QR secara instan maupun pindai QR Code langsung secara *client-side* tanpa perlu mengunggah data ke server eksternal.
- 🔐 **Generator Password Aman**
  Buat kombinasi kata sandi yang kuat dan acak untuk melindungi berbagai akun digital Anda.
- 🛠️ **Tools Utilitas Lainnya**
  Kumpulan alat bantu praktis dalam satu antarmuka yang ringkas dan responsif di berbagai ukuran layar.
- 📱 **PWA & Jembatan Native Android (`SanzzNative`)**
  Dapat diinstal langsung ke layar utama (*Add to Home Screen*) atau dibungkus menjadi APK Android dengan dukungan fitur *native* perangkat:
  - *Haptic feedback* / getaran (`navigator.vibrate`)
  - *Native Share Sheet* untuk membagikan teks maupun file (`navigator.share`)
  - Unduh file langsung dari `blob:` atau `data:` URL ke penyimpanan perangkat Android.

---

## 🧰 Teknologi & Library

| Kategori | Teknologi / Library | Kegunaan |
| :--- | :--- | :--- |
| **Frontend & Styling** | HTML5, Vanilla JS, Tailwind CSS `v3.4.17` | Struktur aplikasi & tata letak responsif |
| **Tipografi & Desain** | Google Fonts (`Inter` & `Roboto`) | Estetika antarmuka ala Android Material Design 3 |
| **Markdown & Keamanan** | `Marked.js v12.0.2` & `DOMPurify v3.2.6` | *Rendering* teks balasan AI & sanitasi XSS |
| **Pemindai QR** | `jsQR` | Dekode dan pembacaan QR Code secara *real-time* |
| **Mobile & Offline** | Web App Manifest & `SanzzNative` Bridge | Dukungan PWA dan integrasi WebView Android |
| **Hosting** | Cloudflare Pages | Deployment cepat dengan CDN global |

---

## 🚀 Cara Menjalankan di Lokal

Karena proyek ini dibangun tanpa *build step* yang rumit, Anda bisa langsung menjalankannya menggunakan server statis apa pun:

1. **Clone repositori ini**
   ```bash
   git clone [https://github.com/username-kamu/sanzzai.git](https://github.com/username-kamu/sanzzai.git)
   cd sanzzai
   ```

2. **Jalankan menggunakan local server**
   Anda bisa menggunakan ekstensi **Live Server** di VS Code, atau menjalankan perintah berikut di terminal:
   ```bash
   # Menggunakan Node.js (serve)
   npx serve .

   # Atau menggunakan Python
   python -m http.server 8080
   ```

3. **Buka di browser**
   Akses `http://localhost:8080` (atau port yang muncul di terminal).

---

## 📁 Struktur Aset Utama

```text
├── index.html              # Halaman utama, UI, dan Android Native Bridge
├── manifest.webmanifest    # Konfigurasi Progressive Web App (PWA)
├── icon.svg                # Ikon utama aplikasi (vektor)
├── favicon-32.png          # Favicon browser
├── apple-touch-icon.png    # Ikon perangkat iOS
└── og-image.png            # Banner preview untuk media sosial (Open Graph)
```

---

## 🤝 Kontribusi

Kontribusi, laporan *bug*, dan saran fitur baru sangat terbuka! Silakan buat *Issue* atau ajukan *Pull Request* di repositori ini.

## 📄 Lisensi

Proyek ini dirilis di bawah lisensi [MIT](LICENSE) — bebas digunakan dan dikembangkan lebih lanjut.
