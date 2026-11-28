# SmartAC.my.id — Dashboard Simulasi Monitoring AC Ruangan

Website simulasi monitoring dan kontrol AC ruangan berbasis web statis (`index.html`), siap di-deploy ke **GitHub** dan **Vercel** serta dihubungkan ke domain `.my.id`.

## Struktur File
- `index.html`: File utama website (HTML + Tailwind CSS CDN + Chart.js CDN + JavaScript simulasi).
- `vercel.json`: Konfigurasi routing statis untuk Vercel.

## Cara Deploy ke GitHub & Vercel
1. Ekstrak file ZIP ini.
2. Buat repository baru di GitHub dan upload seluruh isi folder (`index.html`, `vercel.json`, `README.md`) ke branch `main`.
3. Buka [Vercel](https://vercel.com), klik **Add New -> Project**, lalu import repository GitHub tersebut.
4. Klik **Deploy** (Framework Preset: `Other`).
5. Buka **Settings -> Domains** di proyek Vercel Anda untuk menambahkan domain `.my.id`.
