# MPL Manager Career 2026/27 (Landscape Edition)

Game simulasi manajer esports MOBA berbasis web & Android (mode *landscape*) dengan **29 tim asli dunia**, **skuad murni musim 2026**, dan **seluruh 133 hero resmi Mobile Legends: Bang Bang** sesuai role.

[poster.jpg]

## Tentang Game
**MPL Manager Career 2026/27** menempatkan kamu sebagai pelatih sekaligus manajer tim esports profesional. Pimpin tim favoritmu mulai dari **Regular Season**, lolos ke **Playoffs**, hingga bertarung memperebutkan trofi **M8 World Championship Istanbul**.

## Fitur Utama
- **29 Tim Asli Dunia & Roster Murni 2026:**
  - **MPL Indonesia Season 18** (Bigetron by Vitality, NAVI, Team Liquid ID, ONIC Esports, Alter Ego, EVOS, RRQ Hoshi, Dewa United, Geek Fam)
  - **MPL Philippines 2026** (Aurora Gaming PH, Team Falcons PH, Team Liquid PH, ONIC PH, AP Bren, Smart Omega, TNC Pro Team, Twisted Minds PH)
  - **Global / M8 Istanbul** (Selangor Red Giants, Team Rey, Falcon Esports, Vigor Apex, Team Spirit, Team Yandex, Aurevia Team, Aurora Gaming TR, FUT Esports, The MongolZ, DreamMax Esports, Team Falcons MENA)
- **Logo Emblem Vektor Kustom:** Setiap tim menggunakan emblem SVG yang disesuaikan dengan warna dan identitas visual khas klubnya.
- **133 Hero Resmi MLBB Lengkap:** Dikelompokkan berdasarkan 6 role resmi — **Tank (25)**, **Fighter (44)**, **Assassin (29)**, **Mage (32)**, **Marksman (23)**, dan **Support (15)** — termasuk 35 hero dual-role beserta lane rekomendasi.
- **Draft Pick Interaktif:** Fase **Ban & Pick** dengan pencarian cepat, filter role, dan bonus prioritas META.
- **Simulasi Pertandingan Live (Bo3 & Bo5):** Mini-map Land of Dawn interaktif (`<canvas>`), skor kill/turret/Lord/gold, live kill feed berbahasa Indonesia, penentuan MVP, efek suara Web Audio API, dan pilihan kecepatan `1x`, `2x`, atau `Skip`.
- **Manajemen Skuad & Bursa Transfer:** Tukar pemain starter dan cadangan, ubah gaya bermain tim, lakukan latihan/scrim/recovery, pantau klasemen & bracket Playoffs/M8, serta rekrut pemain asli dari tim lain.
- **Auto-Save & Landscape Mode:** Progres karir tersimpan otomatis di browser/aplikasi (`localStorage`) dan dioptimalkan untuk layar lebar (`sensorLandscape`).

## Struktur Proyek
```text
.
├── .github/
│   └── workflows/
│       └── build-apk.yml       # Workflow otomatis build Android APK
├── www/
│   ├── index.html              # File game utama (standalone HTML5)
│   └── manifest.json           # Konfigurasi layar penuh landscape
├── capacitor.config.json       # Konfigurasi Capacitor Android
├── package.json                # Dependensi build APK
└── README.md                   # Dokumentasi proyek
