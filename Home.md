# 🏋️‍♂️ FitID Gym App - Wiki

Selamat datang di dokumentasi **FitID Gym App REST API**!

Proyek ini adalah backend profesional untuk aplikasi gym dan fitness, dibangun dengan **Express.js** dan **Prisma ORM**.  
Wiki ini menyediakan panduan lengkap penggunaan API, arsitektur, setup, dan tips integrasi untuk developer maupun user.

---

## 📚 Daftar Isi

- [Tentang Proyek](#tentang-proyek)
- [Fitur Utama](#fitur-utama)
- [Panduan Instalasi & Setup](#panduan-instalasi--setup)
- [Panduan Penggunaan API](#panduan-penggunaan-api)
- [Tips & FAQ](#tips--faq)
- [Lisensi](#lisensi)

---

## Tentang Proyek

**FitID Gym App** adalah REST API yang scalable, aman, dan mudah diintegrasikan dengan aplikasi frontend atau mobile.  
Cocok untuk aplikasi fitness, membership gym, sistem rewards, hingga pengecekan form latihan berbasis AI.

---

## Fitur Utama

- 🔐 Autentikasi user & manajemen profil
- 📄 Artikel & komentar
- 💳 Membership & transaksi otomatis
- 🎁 Sistem rewards & poin
- 🧠 AI exercise form checker
- 🏅 Program latihan & rekomendasi
- 📘 Dokumentasi Swagger API (`/api-docs`)

---

## Panduan Instalasi & Setup

1. **Clone repository**
    ```bash
    git clone https://github.com/bayudani/Rest_api_gym.git
    cd Rest_api_gym
    ```

2. **Install dependency**
    ```bash
    npm install
    ```

3. **Setup environment variable**
    - Buat file `.env` sesuai contoh di repo.

4. **Setup database & Prisma**
    ```bash
    npx prisma migrate dev --name init
    npx prisma generate
    ```

5. **Jalankan server**
    ```bash
    npm run dev
    ```

---

## Panduan Penggunaan API

- Cek endpoint utama di dokumentasi Swagger:  
  [`/api-docs`](http://localhost:3001/api-docs)
- Contoh endpoint:
    - `POST /api/auth/register` — registrasi user
    - `POST /api/auth/login` — login user
    - `GET /api/posts/` — list artikel
    - ...dan lain-lain

---

## Tips & FAQ

- Jika terjadi error koneksi database, cek variabel `DATABASE_URL` di `.env`.
- Untuk deployment production, pastikan environment sudah aman (jangan expose JWT secret, dsb).
- Lihat [README](../blob/main/README.md) untuk penjelasan ringkas.

---


## Lisensi

MIT License — © 2025, Bayu Dani

---