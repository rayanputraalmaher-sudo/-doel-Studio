# @doelPro Studio

Aplikasi web **AI Document, Legal Drafting, KBBI/EYD V & Proposal RAB Studio** bertema **hijau armi donker**, sudah siap *deploy* otomatis melalui **GitHub Actions** ke **GitHub Pages** dan mendukung instalasi sebagai **PWA** (Android, iOS, Windows, macOS).

## Struktur Repository

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml          # Workflow GitHub Actions (Validasi + Deploy otomatis)
├── assets/
│   ├── apple-touch-icon.png    # Ikon iOS (180x180)
│   ├── favicon.png             # Favicon browser (64x64)
│   ├── icon-192.png            # Ikon PWA (192x192)
│   ├── icon-512.png            # Ikon PWA besar (512x512)
│   └── logo_doelpro_studio.svg # Logo vektor SVG
├── .nojekyll                   # Nonaktifkan Jekyll di GitHub Pages
├── icon.png                    # Ikon utama aplikasi (512x512 PNG)
├── index.html                  # Aplikasi web lengkap @doelPro Studio
├── manifest.json               # Konfigurasi PWA (installable app)
├── sw.js                       # Service Worker dasar
└── README.md
```

## Cara Upload & Jalankan via GitHub Actions

1. Buat *repository* baru di GitHub (misal: `doelpro-studio`), pastikan statusnya **Public** (atau Private jika paket mendukung GitHub Pages).
2. Ekstrak file ZIP ini, lalu upload seluruh isinya (termasuk folder **`.github`**, **`assets`**, **`icon.png`**, **`index.html`**, **`manifest.json`**, dan **`sw.js`**) ke branch **`main`**.
   - Jika memakai Git di komputer:
     ```bash
     git init
     git add .
     git commit -m "Initial release @doelPro Studio"
     git branch -M main
     git remote add origin https://github.com/USERNAME/doelpro-studio.git
     git push -u origin main
     ```
3. Buka tab **Settings → Pages** di repository GitHub Anda.
4. Pada bagian **Build and deployment → Source**, pilih **GitHub Actions**.
5. Buka tab **Actions** — workflow **`Deploy @doelPro Studio ke GitHub Pages`** akan otomatis berjalan memvalidasi `index.html`, `icon.png`, `manifest.json`, dan `sw.js`, lalu menayangkan aplikasi Anda di:
   `https://USERNAME.github.io/doelpro-studio/`

## Cara Install Jadi Aplikasi (PWA)

Setelah tautan GitHub Pages aktif:
- **Android (Chrome):** Buka URL → klik menu titik tiga → **Tambahkan ke layar utama / Install app**.
- **iPhone/iPad (Safari):** Buka URL → ikon Bagikan → **Tambahkan ke Layar Utama**.
- **Laptop/PC (Chrome/Edge):** Buka URL → klik ikon **Install** di bilah alamat kanan atas.
