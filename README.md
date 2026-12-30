# AYOKERJA! - Full-Stack Web App

Repositori proyek akhir (Tugas Besar II / UAS) Pemrograman Web aplikasi portal lowongan kerja **AYOKERJA!** beserta fitur ekstraksi draf lowongan berbasis AI (Groq API).

## Link Aplikasi Publik

- **Frontend (Vercel):** https://ayokerja-web.vercel.app
- **Backend REST API (Vercel Serverless):** https://ayokerja-api.vercel.app
- **Swagger OpenAPI Docs:** https://ayokerja-api.vercel.app/docs
- **Healthcheck Endpoint:** https://ayokerja-api.vercel.app/health

## Struktur Folder

Proyek ini dipisah menjadi dua bagian utama dalam satu repositori:

- `backend/` : REST API berbasis NestJS 12 (Node ESM), Prisma ORM, PostgreSQL (Neon), autentikasi JWT, dan endpoint `/ai/parse-job`.
- `frontend/` : Single Page Application (SPA) berbasis React 19, Vite 8, React Router v7, dan Tailwind CSS.
- `docs/` : Laporan akhir deployment, catatan audit konfigurasi environment, serta tangkapan layar pengujian live.

## Konfigurasi Environment Variable

File `.env` tidak disertakan ke repositori. Salin `.env.example` di masing-masing folder sebelum menjalankan aplikasi di lokal.

**Backend (`backend/.env`):**
- `DATABASE_URL` : Connection string PostgreSQL (tambahkan `?sslmode=require` untuk database cloud).
- `JWT_SECRET` : Secret key acak minimal 32 karakter untuk penandatanganan token JWT.
- `JWT_EXPIRES_IN` : Masa berlaku token, default `7d`.
- `CORS_ORIGIN` : Origin frontend yang diizinkan mengakses API (`https://ayokerja-web.vercel.app`).
- `GROQ_API_KEY` : API key Groq Cloud untuk fitur AI Auto-Fill di halaman pasang lowongan perusahaan.
- `PORT` & `HOST` : Port dan host server lokal (default `3000` dan `0.0.0.0`).

**Frontend (`frontend/.env`):**
- `VITE_API_URL` : Base URL backend REST API (contoh lokal `http://localhost:3000`, di production `https://ayokerja-api.vercel.app`).

## Menjalankan di Lokal

1. Masuk ke folder `backend`, pasang dependensi, jalankan migrasi database, lalu nyalakan server:
   ```bash
   cd backend
   npm install
   npx prisma migrate dev
   npm run start:dev
   ```
   Cek endpoint `http://localhost:3000/health` untuk memastikan API dan koneksi database aktif.

2. Buka terminal baru untuk `frontend`:
   ```bash
   cd frontend
   npm install
   npm run dev
   ```

## Perintah Build Production

- **Backend:**
  ```bash
  cd backend
  npm run build
  npm run db:migrate
  npm run start:prod
  ```
  Untuk deployment ke Vercel Serverless, konfigurasi build dan routing otomatis memakai `backend/vercel.json` dan `backend/api/index.js`.

- **Frontend:**
  ```bash
  cd frontend
  npm run build
  ```
  Aturan rewrite SPA sudah disiapkan di `frontend/vercel.json` dan `frontend/public/_redirects` supaya akses langsung ke route seperti `/jobs` atau `/company-dashboard` tidak menghasilkan error 404 saat halaman di-refresh.
