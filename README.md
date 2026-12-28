# Materi Bootcamp — Java Basic & Spring Boot Portal Pelanggan Telco

Membangun WEB UI modern Portal Pelanggan Telco (katalog paket, dompet pulsa, redeem voucher, customer profile) secara cepat via AI prompt engineering. Fokus utama mengikuti silabus Java Basic; UI sebagai media praktik integrasi JSON dan error.

## Materi dan rundown

- [Materi utama peserta](index.html)
- [Rundown trainer](rundown-trainer-bootcamp-frontend.html)
- [Setup library UI (opsional)](materi-setup-library.html)
- [Referensi desain UI dan wireframe (opsional)](referensi-ui.html#wireframe)

| Hari | Prasyarat (10 mnt) & materi (50 mnt) | Praktik (60 mnt) | Output |
|---|---|---|---|
| 1 | record, try/catch, JSON, HTTP; NullPointerException, Optional, ErrorResponse, enum, pesan error aman | cariCustomer → Optional → response sukses/error → UI | Enum kode error, ErrorResponse, UI menampilkan pesan error |
| 2 | interface, constructor, record; Spring Boot main, anotasi, Controller-Service-Repository, IoC/DI, validasi DTO, pom.xml, Lombok | Migrasi TopupService, controller registrasi/topup, uji HTTP 400, diagram IoC | Aplikasi Spring Boot berlapis, diagram sebelum/sesudah |

Sesi inti resmi 120 menit per hari. Rundown mempertahankan kerangka 09.00–18.00 WIB untuk kelas penuh; demo dan pendampingan di luar 120 menit fleksibel. Tidak ada Kahoot pembuka. Quiz akhir sekali menjelang penutupan hari 2 (15 PG, 3 refleksi). Authentication dan authorization bukan materi atau evaluasi wajib silabus ini.

## Bahan latihan

- [UI trainer](https://github.com/HilmanShinichi/ui_portal_telco_trainer)
- [Backend Java trainer](https://github.com/HilmanShinichi/be_portal_telco_java)
- [Spring Initializr](https://start.spring.io/): proyek Java Maven dengan Spring Web dan Validation.
- [Backend NestJS sebelumnya](https://github.com/HilmanShinichi/be_portal_telco_trainer) (referensi, bukan bahan utama Java).

Buka index.html di browser, tanpa build. Simulasi HTML bersifat lokal. Potongan Java dan endpoint contoh merupakan bahan ajar, bukan klaim sudah diimplementasikan dalam repo backend trainer; sesuaikan dengan proyek aktual dan uji via curl/Postman. Gateway dan repository in-memory hanya simulasi, bukan produksi. Gunakan data dummy.

Referensi UI dan setup library dipertahankan sebagai bahan tambahan dari materi sebelumnya; bagian login, route guard dan sesi di sana bukan target wajib dan tidak masuk quiz.
