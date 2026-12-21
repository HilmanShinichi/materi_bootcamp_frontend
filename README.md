# Materi Bootcamp Frontend: Portal Telco Self-Care

Halaman materi satu file untuk student bootcamp frontend. Isinya roadmap pembangunan Portal Telco Self-Care, mulai dari Landing Page, Register, Login/Logout, Dashboard, fitur utama dan Beli Paket, Profile, sampai wizard Beli Kartu di tahap akhir.

## Isi materi

1. Overview dan flowchart alur pengguna
2. Tech stack dan tautan dokumentasi resmi
3. Konsep Atomic Design
4. Struktur folder modular, Redux Toolkit, dan RTK Query
5. Blueprint dan wireframe interaktif
6. Contoh kode, termasuk setup React + Vite lewat CLI interaktif, dan checklist audit keamanan
7. [Materi Install & Konfigurasi Library](materi-setup-library.html) berisi CLI, konfigurasi, alasan dan waktu pemakaian, contoh Portal Telco, serta checkpoint RTK, RTK Query, React Router, React Hook Form + Zod, dan Recharts. Visual Redux Toolkit eksternal ditampilkan pada awal bagian RTK.

Setup awal tidak memakai boilerplate atau starter custom dari pengajar. Student menjalankan `npm create vite@latest` tanpa opsi template, memilih nama project `portal-telco-self-care`, framework React, dan variant TypeScript lewat prompt CLI, memilih No untuk rolldown-vite experimental dan install-and-start bila ditanyakan, lalu memasang Tailwind secara terpisah dengan `npm install tailwindcss @tailwindcss/vite`, menambahkan plugin `tailwindcss()` di `vite.config.ts`, dan `@import "tailwindcss"` di `src/index.css`. Student memakai REST API mereka sendiri melalui kontrak endpoint dan `VITE_API_BASE_URL` dari `.env` lokal, dengan `.env.example` sebagai contoh tanpa URL yang di-hardcode di kode. Responsive dan aksesibilitas dasar dibangun sejak fondasi Atomic Design, setiap lab mempunyai acceptance criteria, dan tahap akhir dipakai untuk audit acceptance, polishing UX, loading/empty/error state, dan build check.

## Cara mengakses

- Buka file `index.html` langsung di browser. Tidak ada proses build dan tidak perlu memasang dependency.
- Materi pendamping setup library dapat dibuka dari tautan di bagian Tech Stack atau langsung melalui file `materi-setup-library.html`.
- Bagian materi dapat dibagikan dengan hash pada URL, contohnya `index.html#wireframe` dan `index.html#code`.

## Fitur halaman

- Navigasi tab yang dapat dipakai dengan mouse, sentuhan, dan keyboard.
- Mode terang dan gelap, mengikuti preferensi sistem pada kunjungan pertama.
- Tampilan responsif untuk desktop, tablet, dan ponsel.
- Tombol cetak atau simpan PDF untuk handout.
- Wireframe interaktif untuk Register, Login, Dashboard, Katalog, Wallet, Profile, dan Beli Kartu; Landing Page dibahas sebagai lab pembuka alur utama.

## Catatan data

Nama, nomor, alamat, NIK, nomor KK, voucher, saldo, dan kuota pada wireframe adalah data contoh untuk pembelajaran. Materi menekankan bahwa password, OTP, data kartu, NIK, dan nomor KK tidak disimpan di browser storage.
