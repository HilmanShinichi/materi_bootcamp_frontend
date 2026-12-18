# Materi Bootcamp Frontend: Portal Telco Self-Care

Halaman materi satu file untuk student bootcamp frontend. Isinya roadmap pembangunan Portal Telco Self-Care, mulai dari Register, Login, Dashboard, fitur utama, Profile, sampai wizard Beli Kartu di tahap akhir.

## Isi materi

1. Overview dan flowchart alur pengguna
2. Rundown bootcamp 2 hari dengan pencarian, filter, dan checklist progress
3. Tech stack dan tautan dokumentasi resmi
4. Konsep Atomic Design
5. Struktur folder modular, Redux Toolkit, dan RTK Query
6. Blueprint dan wireframe interaktif
7. Contoh kode, termasuk setup React + Vite lewat CLI interaktif, dan checklist audit keamanan
8. [Materi Install & Konfigurasi Library](materi-setup-library.html) untuk sesi Hari 1 pukul 11:00, berisi CLI, konfigurasi, alasan dan waktu pemakaian, contoh Portal Telco, serta checkpoint RTK, RTK Query, React Router, React Hook Form + Zod, dan Recharts. Visual Redux Toolkit eksternal ditampilkan pada awal bagian RTK.

Hari pertama tidak memakai boilerplate atau starter custom dari pengajar. Student menjalankan `npm create vite@latest` tanpa opsi template, memilih nama project `portal-telco-self-care`, framework React, dan variant TypeScript lewat prompt CLI, memilih No untuk rolldown-vite experimental dan install-and-start bila ditanyakan, lalu memasang Tailwind secara terpisah dengan `npm install tailwindcss @tailwindcss/vite`, menambahkan plugin `tailwindcss()` di `vite.config.ts`, dan `@import "tailwindcss"` di `src/index.css`. Sesi akhir Hari 2 dipakai untuk polishing UX, loading/empty/error state, dan build check.

## Cara mengakses

- Buka file `index.html` langsung di browser. Tidak ada proses build dan tidak perlu memasang dependency.
- Materi pendamping setup library dapat dibuka dari tautan di bagian Tech Stack atau langsung melalui file `materi-setup-library.html`.
- Jika GitHub Pages diaktifkan untuk repository ini, halaman yang sama dapat dibuka dari alamat GitHub Pages repository.
- Bagian materi dapat dibagikan dengan hash pada URL, contohnya `index.html#rundown`, `index.html#wireframe`, dan `index.html#code`.

## Fitur halaman

- Navigasi tab yang dapat dipakai dengan mouse, sentuhan, dan keyboard.
- Pencarian serta filter rundown berdasarkan hari dan kategori.
- Checklist progress yang tersimpan di browser student.
- Mode terang dan gelap, mengikuti preferensi sistem pada kunjungan pertama.
- Tampilan responsif untuk desktop, tablet, dan ponsel.
- Tombol cetak atau simpan PDF untuk handout.
- Wireframe interaktif untuk Register, Login, Dashboard, Katalog, Wallet, Profile, dan Beli Kartu.

## Catatan data

Nama, nomor, alamat, NIK, nomor KK, voucher, saldo, dan kuota pada wireframe adalah data contoh untuk pembelajaran. Materi menekankan bahwa password, OTP, data kartu, NIK, dan nomor KK tidak disimpan di browser storage.
