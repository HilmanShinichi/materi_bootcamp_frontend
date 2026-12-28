# Materi Bootcamp Frontend Engineering — Portal Telco Self-Care

Fokus pembelajaran: **integrasi frontend–backend yang benar**, bukan hanya generate UI. AI dan desain UI dipakai untuk mempercepat praktik dan meningkatkan UX, bukan menggantikan kontrak data dan security review.

## Materi

- [Materi utama peserta](index.html)
- [Setup library](materi-setup-library.html)
- [Referensi desain & wireframe UI](referensi-ui.html#wireframe) — referensi visual dari materi sebelumnya, bukan acuan security atau kontrak terbaru.

| Hari | Empat section | Guided lab |
|---|---|---|
| 1 | HTTP/JSON/DTO; authentication; authorization; integrasi API/state | Katalog & kontrak data; login/session/logout |
| 2 | Formatting/null; validation/error; mutasi/transaksi; security/AI review | Wallet/checkout; voucher/profile |

Alur: materi pagi → guided lab siang → security point + build → quiz menjelang penutupan → worklog. Tidak ada quiz review materi kemarin di pembukaan. Materi utama memuat 15 pertanyaan dengan feedback dan tiga refleksi, simulasi formatting dan response state, serta checklist acceptance.

## Cara membuka

Buka index.html di browser. HTML statis, tanpa build. Gunakan link ke setup atau referensi UI. Simulasi di halaman tidak melakukan request sungguhan.

## Source latihan

- [UI trainer](https://github.com/HilmanShinichi/ui_portal_telco_trainer)
- [Backend Java trainer](https://github.com/HilmanShinichi/be_portal_telco_java)
- Backend NestJS sebelumnya masih tersedia sebagai alternatif: [be_portal_telco_trainer](https://github.com/HilmanShinichi/be_portal_telco_trainer)

Konfirmasi endpoint dengan backend masing-masing. Backend Java demo memakai session cookie dengan login/logout/session, belum memiliki refresh endpoint dan enforcement authorization/isolasi pelanggan di seluruh endpoint. Ini **bukan sistem produksi**. Gunakan data dummy, jangan memasukkan identitas pelanggan asli atau credential ke repo/AI. Materi membedakan praktik produksi yang harus diverifikasi dari perilaku backend demo.

Materi setup tetap menjelaskan Vite, Tailwind, Redux Toolkit, RTK Query, React Router, React Hook Form + Zod dan Recharts. Kode integrasi disesuaikan dengan struktur envelope dan sesi backend trainer; blueprint desain lama tetap tersedia sebagai referensi tambahan. Rundown trainer bukan bagian materi peserta dan tidak diedit dalam perubahan ini.
