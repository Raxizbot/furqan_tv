# Furkan TV (ফুরকান টিভি) — Complete Al-Quran & Islamic Companion PWA

**Furkan TV** is a 100% offline-capable Islamic Progressive Web App (PWA) featuring the **complete, verified 114-Surah Al-Quran (6,236 Ayahs)** in Uthmani Arabic script (Tanzil) and Bengali translation (Muhiuddin Khan), along with audio tilawat, Bangladesh district prayer times, Masnun Duas, Sahih Hadiths, Digital Tasbih, Amal Tracker, BDT Zakat Calculator, Qibla Compass, and Asmaul Husna (99 Names of Allah).

## Included Files
- `index.html` — Complete Furkan TV app (zero external CSS/JS dependencies, light/dark mode, offline PWA)
- `quran-data.js` — Verified complete Quran (114 Surahs, 6,236 Ayahs, Uthmani Arabic + Muhiuddin Khan Bangla)
- `manifest.json` — PWA manifest for Android, iOS & Desktop installation
- `sw.js` — Offline-first Service Worker
- `icon.svg`, `icon-192.png`, `icon-512.png` — Furkan TV app icons
- `.github/workflows/deploy-pages.yml` — Automatic GitHub Pages deployment on every push to `main`

## Automatic Deployment (GitHub Pages)
1. Push this repository to GitHub on the `main` branch.
2. In your GitHub repo, open **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**.
3. Every commit pushed to `main` automatically publishes the live Furkan TV app!
4. To package an Android `.apk`, paste your live GitHub Pages URL into https://www.pwabuilder.com/.
