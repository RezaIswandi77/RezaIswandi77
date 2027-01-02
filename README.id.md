<p align="center">
  <img src="https://raw.githubusercontent.com/RezaIswandi77/RezaIswandi77/main/assets/stark-interface.svg" alt="Reza Iswandi — Engineering Interface" width="100%" />
</p>

<h3 align="center">Full-Stack Developer · Aplikasi Bisnis · Sistem Backend</h3>

<p align="center">
  Saya membangun aplikasi full-stack dan sistem bisnis dengan fokus pada arsitektur backend, integritas data, alur kerja yang aman, serta pengembangan produk yang mudah dipelihara.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/reza-iswandi-777092405/">LinkedIn</a>
  ·
  <a href="https://github.com/RezaIswandi77?tab=repositories">Repositori</a>
  ·
  <a href="README.md">English</a>
</p>

---

## Proyek unggulan

### [SETTLE — Payment Reconciliation & Discrepancy Investigation](https://github.com/RezaIswandi77/SETTLE)

Aplikasi rekonsiliasi full-stack untuk mengimpor laporan transaksi POS dan Xendit, memvalidasi serta menyiapkan data, mencocokkan pembayaran menggunakan aturan deterministik, menyelidiki selisih, dan menghasilkan laporan yang dapat ditelusuri.

- **Fokus engineering:** Pemrosesan CSV, pemetaan data eksplisit, pengelolaan nominal uang tanpa kesalahan floating-point, impor idempoten, pencocokan deterministik, otorisasi berbasis workspace, dan riwayat audit.
- **Teknologi:** React, TypeScript, Vite, Node.js, Express, PostgreSQL, Prisma, Zod, Playwright.
- **Pendekatan kualitas:** Unit dan integration test, browser E2E, simulasi migrasi database, pemeriksaan tipe, production build, dan validasi CI.
- **Status:** Engineering MVP dengan environment deployment yang sedang melalui validasi end-to-end. Belum diklaim sebagai sistem akuntansi tersertifikasi atau layanan produksi yang telah divalidasi oleh merchant.
- **Jelajahi:** [Arsitektur](https://github.com/RezaIswandi77/SETTLE/blob/main/docs/ARCHITECTURE.md) · [Pengujian](https://github.com/RezaIswandi77/SETTLE/blob/main/docs/TESTING.md) · [Keamanan](https://github.com/RezaIswandi77/SETTLE/blob/main/docs/SECURITY.md) · [Kesiapan deployment](https://github.com/RezaIswandi77/SETTLE/blob/main/docs/deployment.md)

<p align="center">
  <a href="https://settle-two-eta.vercel.app"><strong>Demo langsung</strong></a>
  ·
  <a href="https://github.com/RezaIswandi77/SETTLE">Repositori</a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/RezaIswandi77/SETTLE/main/screenshots/Screenshot_2027-01-03-02-17-53-94.jpg" alt="Screenshot aplikasi SETTLE 1" width="32%" />
  <img src="https://raw.githubusercontent.com/RezaIswandi77/SETTLE/main/screenshots/Screenshot_2027-01-03-02-31-54-81.jpg" alt="Screenshot aplikasi SETTLE 2" width="32%" />
  <img src="https://raw.githubusercontent.com/RezaIswandi77/SETTLE/main/screenshots/Screenshot_2027-01-03-02-45-48-17.jpg" alt="Screenshot aplikasi SETTLE 3" width="32%" />
</p>

<sub>Engineering MVP yang telah di-deploy dan diuji menggunakan sampel CSV; belum membuktikan kompatibilitas dengan ekspor merchant nyata atau kesiapan operasional penuh.</sub>


## Proyek lainnya

### [Pocket Dev Studio](https://github.com/RezaIswandi77/pocket-dev-studio)

Workspace pengembangan Android native untuk mengelola proyek lokal, memeriksa source code, dan meninjau perubahan yang diusulkan AI sebelum diterapkan.

- **Fokus engineering:** Pengelolaan proyek lokal, pemeriksaan source code, alur kerja berbantuan AI, dan penerapan perubahan dengan tinjauan developer.
- **Teknologi:** Kotlin, Jetpack Compose, Android SDK.
- **Status:** Dalam pengembangan aktif.
- **Jelajahi:** [Arsitektur](https://github.com/RezaIswandi77/pocket-dev-studio/blob/main/docs/ARCHITECTURE.md) · [Keputusan engineering](https://github.com/RezaIswandi77/pocket-dev-studio/tree/main/docs/decisions)

### [Nexus Business Intelligence](https://github.com/RezaIswandi77/nexus-business-intelligence)

Platform operasional bisnis multi-tenant yang dikembangkan untuk mendukung alur kerja agensi, fondasi CRM, akses tim, dan visibilitas operasional.

- **Fokus engineering:** Data terisolasi per organisasi, autentikasi, PostgreSQL Row Level Security, role-based access, dan audit event.
- **Teknologi:** Next.js, React, TypeScript, Supabase, PostgreSQL.
- **Status:** Dalam pengembangan aktif; belum dinyatakan siap produksi.
- **Jelajahi:** [Arsitektur](https://github.com/RezaIswandi77/nexus-business-intelligence/blob/main/docs/ARCHITECTURE.md) · [Roadmap engineering](https://github.com/RezaIswandi77/nexus-business-intelligence/blob/main/docs/ENGINEERING_ROADMAP.md)

### [Galaxy Engine](https://github.com/RezaIswandi77/galaxy-engine)

Aplikasi Android untuk membuat dan menjelajahi visualisasi galaksi 3D prosedural dengan parameter visual yang dapat diatur dan konfigurasi lokal.

- **Fokus engineering:** Procedural generation, rendering 3D interaktif, state aplikasi, dan penyimpanan lokal.
- **Teknologi:** TypeScript, React Native, Expo, Three.js, React Three Fiber.
- **Status:** Engineering alpha; masih memerlukan validasi lebih luas pada perangkat fisik.
- **Jelajahi:** [Kode sumber](https://github.com/RezaIswandi77/galaxy-engine) · [Screenshot](https://github.com/RezaIswandi77/galaxy-engine/tree/main/assets/screenshots)

<p align="center">
  <img src="https://raw.githubusercontent.com/RezaIswandi77/galaxy-engine/main/assets/screenshots/Screenshot_2026-12-27-12-16-43-33_70cd7e485c2bee4442cd3c096e8cbb68.jpg" alt="Galaxy Engine — visualisasi galaksi prosedural" width="48%" />
  <img src="https://raw.githubusercontent.com/RezaIswandi77/galaxy-engine/main/assets/screenshots/Screenshot_2026-12-27-12-17-20-76_70cd7e485c2bee4442cd3c096e8cbb68.jpg" alt="Galaxy Engine — tampilan galaksi 3D interaktif" width="48%" />
</p>

## Fokus engineering

- **Aplikasi bisnis:** Alur operasional, dashboard, dan produk berbasis data.
- **Sistem backend:** REST API, batas layanan, autentikasi, otorisasi, dan integrasi.
- **Data:** Pemodelan relasional, PostgreSQL, Prisma, Supabase, dan integritas data.
- **Pengembangan full-stack:** Menghubungkan antarmuka, logika bisnis, API, dan penyimpanan data.
- **Kualitas software:** Desain modular, validasi input, penanganan error yang terprediksi, automated testing, dan maintainability.

## Teknologi

- **Bahasa:** TypeScript, JavaScript, Kotlin
- **Web dan mobile:** React, Next.js, React Native, Jetpack Compose
- **Backend dan API:** Node.js, Express, REST API
- **Data:** PostgreSQL, Prisma, Supabase
- **Engineering tools:** Git, GitHub Actions, Playwright

Teknologi digunakan sesuai kebutuhan tiap produk dan proyek. Repositori menjadi bukti paling relevan untuk melihat implementasi dan status pengembangannya.

## Pendekatan engineering

Saya memulai dengan memahami masalah dan batasannya, kemudian menetapkan tanggung jawab serta kontrak yang jelas antarkomponen. Prioritas saya adalah integritas data, batas otorisasi yang aman, aturan domain yang eksplisit, perilaku yang dapat diuji, serta trade-off teknis yang terdokumentasi.

Saya lebih memilih desain sederhana yang menyelesaikan kebutuhan nyata daripada abstraksi berlebihan atau kompleksitas yang hanya didorong oleh pilihan teknologi.

## Pekerjaan dan kolaborasi

Saya terbuka untuk pekerjaan full-stack yang mencakup aplikasi bisnis, sistem internal, dashboard, API, dan produk berbasis data. Saya juga terbuka berkontribusi dalam tim software dan berkolaborasi dengan bisnis yang menghargai implementasi yang matang serta sistem yang mudah dipelihara.

**Kontak:** [Hubungi saya melalui LinkedIn](https://www.linkedin.com/in/reza-iswandi-777092405/).
