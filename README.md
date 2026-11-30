# Badminton API (Eksperimen Awal Laravel)

Repositori eksperimen tahap awal perancangan backend **Laravel** untuk sistem pemesanan lapangan badminton.

> **Versi Final & Lengkap:** Untuk implementasi REST API penuh (JWT Auth, manajemen lapangan, booking anti-bentrok, upload & verifikasi bukti bayar, serta activity logs), silakan kunjungi repositori finalnya di **[QiuuDev/booking-badminton](https://github.com/QiuuDev/booking-badminton)**.

## Tentang Repositori Ini

Proyek ini disimpan sebagai catatan riwayat eksplorasi awal setup Laravel sebelum arsitektur final REST API disusun secara utuh di repositori `booking-badminton`.

## Tech Stack

- **Framework:** PHP / Laravel, Blade, Vite

## Cara Menjalankan

```bash
git clone https://github.com/QiuuDev/badminton-api.git
cd badminton-api
composer install
cp .env.example .env
php artisan key:generate
php artisan serve
```

---

Proyek oleh [Muhammad Qodri (@QiuuDev)](https://github.com/QiuuDev)
