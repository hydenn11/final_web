# Laporan Deployment Aplikasi Web Full-Stack (Tugas 14)

**Proyek:** AYOKERJA! (Portal Lowongan Kerja & Rekrutmen + AI Auto-Fill)  
**Repositori GitHub:** https://github.com/hydenn11/Progress14_web  
**URL Frontend Publik:** https://ayokerja-web.vercel.app  
**URL Backend API Publik:** https://ayokerja-api.vercel.app (Healthcheck: https://ayokerja-api.vercel.app/health)

---

## 1. Arsitektur Deployment & Layanan yang Dipilih

Aplikasi dipisah menjadi tiga layanan terkelola yang berdiri di domain berbeda sesuai pola *client-server*.

```text
[Browser Pengguna]
       |  HTTPS (SPA React 19 + Vite)
       v
[Frontend: ayokerja-web.vercel.app]
       |  REST API lintas origin (Header Origin + Bearer JWT)
       v
[Backend: ayokerja-api.vercel.app] ---> [Groq Cloud API: POST /chat/completions]
       |  Prisma ORM (TCP + TLS ?sslmode=require)
       v
[Database: Neon Managed PostgreSQL (Region AWS Singapore)]
```

Alasan pemilihan tiap platform didasarkan pada kebutuhan teknis aplikasi dan ketersediaan layanan tanpa biaya kartu kredit:
- **Database (Neon PostgreSQL):** Menyediakan instance PostgreSQL terkelola di region Asia Tenggara (`ap-southeast-1`) dengan sambungan terenkripsi SSL. Skema empat tabel utama (`users`, `companies`, `jobs`, `applications`) diterapkan langsung memakai `npx prisma migrate deploy`, bukan `migrate dev` ataupun `db push`, supaya riwayat migrasi tercatat rapi di tabel `_prisma_migrations`.
- **Backend (Vercel Serverless Node 22 ESM):** Pada percobaan awal, backend sempat diarahkan ke Render Web Service. Sayangnya pendaftaran service baru di Render tertahan verifikasi kartu pembayaran. Sebagai gantinya, backend NestJS (`@nestjs/platform-express`) di-deploy sebagai project terpisah di Vercel memakai adapter `backend/api/index.js`. Karena dipasang pada project berbeda dari frontend, backend tetap memiliki domain sendiri (`ayokerja-api.vercel.app`) sehingga mekanisme validasi CORS lintas origin tetap berjalan penuh.
- **Frontend (Vercel Static SPA):** Bundle statis hasil `vite build` disajikan lewat CDN Vercel dengan aturan *rewrite* `/(.*) -> /index.html` di `frontend/vercel.json`. Aturan ini menjaga route sisi klien React Router (`/jobs`, `/companies`, `/company-dashboard`, `/profile`) tetap mengembalikan status `200 OK` saat halaman di-refresh langsung.
- **Integrasi AI (Groq API):** Pemanggilan model ekstraksi lowongan kerja ditaruh sepenuhnya di server backend (`POST /ai/parse-job`) yang dilindungi `JwtAuthGuard` dan `RolesGuard(Role.PERUSAHAAN)`. Kredensial `GROQ_API_KEY` tersimpan di environment server Vercel dan tidak pernah ikut masuk ke bundle JavaScript browser.

---

## 2. Audit Konfigurasi & Pembersihan Nilai Hard-coded

Sebelum repositori dibuka ke publik dan dihubungkan ke Vercel, kode dari pekan sebelumnya diperiksa untuk membuang seluruh nilai konfigurasi yang masih tertanam langsung di kode sumber.

| Lokasi File | Kode Sebelum Diubah | Perubahan ke Environment Variable | Risiko jika Tertinggal di Repo Publik |
| :--- | :--- | :--- | :--- |
| `backend/src/auth/auth.module.ts` & `jwt.strategy.ts` | `process.env.JWT_SECRET \|\| 'ayokerja-cots2-secret-key'` | Mengambil nilai lewat `getJwtSecret()` yang langsung melempar error saat startup bila `JWT_SECRET` kosong. | Jika env lupa diisi di hosting, server menyala memakai secret yang terpampang di GitHub sehingga orang luar bisa memalsukan token JWT ber-role `PERUSAHAAN`. |
| `backend/src/main.ts` & `app.setup.ts` | `app.enableCors()` tanpa batas origin | Membaca daftar domain dari `process.env.CORS_ORIGIN` (menolak wildcard terbuka bila `NODE_ENV=production`). | Tanpa pembatasan origin, situs web asing mana pun bisa menembak API dari browser pengunjung. |
| `frontend/src/utils/apiClient.js` | `import.meta.env.VITE_API_URL \|\| 'http://localhost:3000'` | Menolak fallback `localhost:3000` saat `import.meta.env.PROD` bernilai `true`. | Bila `VITE_API_URL` salah ketik di Vercel, build tetap sukses tetapi browser pengguna di internet malah memanggil `localhost` milik perangkatnya sendiri. |
| `backend/prisma/seed.js` | `bcrypt.hash('ayokerja123', 10)` | Membaca `process.env.SEED_DEMO_PASSWORD` dan menolak jalan di production jika kosong. | Siapa saja yang membaca kode seed di GitHub bisa login ke akun HR demo di web publik dan menghapus data lowongan. |
| `backend/src/ai/ai.service.ts` | Batas timeout & token tertulis literal di method service | Dipusatkan di `getAiConfig()` (`GROQ_API_KEY`, `AI_API_URL`, `AI_MODEL`, `AI_TIMEOUT_MS`, `AI_MAX_TOKENS`). | Kebocoran API key di commit publik membuat kuota API langsung habis dipakai bot pemindai GitHub dalam hitungan menit. |

File `.env` sudah masuk daftar `.gitignore`, sedangkan contoh nama variabel tanpa nilai rahasia didokumentasikan di `backend/.env.example` dan `frontend/.env.example`.

---

## 3. Verifikasi Koneksi Database, CORS Lintas Origin, & SPA Routing

### a. Healthcheck Backend & Database Neon
Endpoint `GET https://ayokerja-api.vercel.app/health` menjalankan query ringan `SELECT 1` melalui Prisma ke Neon PostgreSQL. Respons live mengembalikan HTTP `200 OK`:
```json
{"status":"ok","database":"connected","aiConfigured":true,"timestamp":"2026-12-29T05:47:18.798Z"}
```

![Healthcheck API dan koneksi database Neon](screenshots/01-healthcheck-api.png)

### b. Pemeriksaan Header CORS pada Tab Network Browser
Saat aplikasi dibuka melalui `https://ayokerja-web.vercel.app` dan mengirim request ke `https://ayokerja-api.vercel.app` (baik `GET /jobs`, `POST /applications`, maupun `POST /ai/parse-job`), browser melakukan *preflight* `OPTIONS` disusul request utama. Hasil tangkapan header asli dari panel DevTools Network:

```http
Request URL: https://ayokerja-api.vercel.app/ai/parse-job
Request Method: POST
Status Code: 200 OK
Origin: https://ayokerja-web.vercel.app

Response Headers:
access-control-allow-credentials: true
access-control-allow-origin: https://ayokerja-web.vercel.app
vary: Origin
```
*(Catatan lampiran PDF: tambahkan juga 1 screenshot panel F12 -> Network -> Headers dari browser pada bagian ini sebelum dikumpulkan).*

Nilai `access-control-allow-origin` cocok persis dengan `CORS_ORIGIN` yang didaftarkan pada dashboard Vercel backend, dan pengujian otomatis `test/app.e2e-spec.ts` memastikan request dari domain lain tidak diberi header tersebut.

---

## 4. Kendala Nyata Saat Deployment & Penyelesaiannya

Selama proses menaikkan aplikasi ke domain publik, ada empat kendala teknis yang sempat muncul dan diselesaikan bertahap:

1. **Script `start:prod` bawaan NestJS gagal di Node ESM.**  
   Project backend memakai `"type": "module"` di `package.json`, sedangkan script bawaan Nest menulis `"start:prod": "node dist/main"` tanpa ekstensi `.js`. Di Node 22 ESM pemanggilan tanpa ekstensi langsung gagal dengan `ERR_MODULE_NOT_FOUND`. Script diperbaiki menjadi `"node dist/main.js"`.
2. **Tertahan verifikasi kartu di Render & penyesuaian Serverless Vercel.**  
   Karena Render meminta input kartu pada akun baru, deployment backend dialihkan ke project Vercel kedua (`ayokerja-api`). Supaya siklus hidup NestJS dan koneksi `PrismaClient` tidak dibuat ulang tiap ada request masuk, dibuat file `backend/api/index.js` yang menyimpan Promise inisialisasi Express adapter di memori container, ditambah script `build:vercel` di `backend/package.json` untuk menjalankan `prisma migrate deploy` otomatis waktu proses build di Vercel.
3. **Layar putih di halaman `/jobs` akibat urutan deklarasi variabel (`ReferenceError`).**  
   Waktu `https://ayokerja-web.vercel.app/jobs` pertama kali dibuka dan di-refresh, dokumen HTML berhasil termuat (`200 OK` dari aturan rewrite SPA), tapi halaman berubah putih kosong dengan pesan console `Uncaught ReferenceError: Cannot access 'N' before initialization`. Masalahnya ketemu di `frontend/src/pages/Lowongan.jsx` baris 43. Variabel `activeTab` sudah dimasukkan ke dependency array `useEffect` padahal deklarasi `const [activeTab, setActiveTab] = useState(...)` baru ditulis dua baris di bawahnya. Deklarasi state dipindahkan ke atas `useEffect` dan aturan `no-use-before-define` diaktifkan di `.oxlintrc.json` agar kejadian serupa langsung tertangkap saat `npm run lint`.
4. **Respons `502 Bad Gateway` pada percobaan awal AI Auto-Fill.**  
   Pada pengujian pertama di dashboard perusahaan, tombol *Isi Draf dengan AI* sempat membalas status `502`. Antarmuka frontend tidak crash dan tetap menampilkan pesan peringatan agar pengguna bisa mengisi form secara manual. Setelah nilai `GROQ_API_KEY` di pengaturan Environment Variables project `ayokerja-api` diperbarui dengan key aktif lalu di-*Redeploy* (disertai penambahan batas default `maxTokens` ke `2048` dan fallback model `llama-3.1-8b-instant`), pemanggilan berikutnya langsung berhasil `200 OK`.

---

## 5. Bukti Pengujian Fitur Live di Domain Publik

Seluruh alur utama telah diuji langsung pada domain `https://ayokerja-web.vercel.app` terhubung ke database Neon:

1. **Katalog Lowongan & Refresh Route SPA (`/jobs`):** Menampilkan lowongan hasil seed awal beserta lowongan baru (`Backend Engineer` dari `PT Nusantara Cloud Teknologi`) tanpa error `404` saat di-refresh.
   ![Halaman katalog lowongan kerja live](screenshots/02-katalog-lowongan-live.png)

2. **Fitur AI Auto-Fill (`POST /ai/parse-job` -> `200 OK`):** Teks bebas lowongan *Frontend React Developer* di Bandung dengan gaji Rp 12 - 18 juta berhasil diekstrak oleh backend melalui Groq API dan mengisi otomatis 11 bagian formulir lowongan kerja.
   ![Hasil ekstraksi AI Auto-Fill pada form pasang lowongan](screenshots/03-ai-autofill-berhasil.png)

3. **Alur Lamaran Pelamar & Pelacakan Kandidat Perusahaan:** Akun pelamar (`Andini Putri`) berhasil mengirim lamaran ke lowongan `Backend Engineer` (`POST /applications` -> `201 Created`), tercatat di tab *Riwayat Lamaran* pelamar, dan langsung muncul pada papan Kanban *Kelola Pelamar* di akun perusahaan pemilik lowongan.
   ![Riwayat lamaran pada akun pelamar](screenshots/04-riwayat-lamaran-pelamar.png)
   ![Data pelamar masuk pada Kanban dashboard perusahaan](screenshots/05-kanban-pelamar-perusahaan.png)
