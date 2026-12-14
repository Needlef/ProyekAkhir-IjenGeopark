# Ijen Geopark — Sistem Informasi & Manajemen Konten

Aplikasi web berbasis Laravel untuk menyajikan informasi kawasan Ijen Geopark kepada publik sekaligus menyediakan panel admin untuk mengelola konten situs. Proyek ini dikembangkan sebagai proyek akhir secara kolaboratif.

## Tujuan Sistem

- Menyediakan pusat informasi digital mengenai Ijen Geopark yang mudah diakses oleh pengunjung.
- Memudahkan pengelola dalam memperbarui konten (artikel, FAQ, dan cerita pengunjung) tanpa mengubah kode sumber.
- Menyediakan pengelolaan akun admin untuk menjaga akses pengelolaan konten.

## Fitur Utama

### Sisi Publik
- **Beranda** — menampilkan informasi utama dan daftar artikel.
- **Detail Artikel** — halaman baca artikel dengan konten lengkap.
- **Pemuatan Artikel Dinamis** — daftar artikel dimuat melalui endpoint AJAX (`/ajax/artikel`).
- **Customer Stories** — daftar dan detail cerita/pengalaman pengunjung.
- **Kontak** — halaman informasi kontak.
- **FAQ** — informasi tanya jawab yang dikelola oleh admin.

### Sisi Admin (terproteksi autentikasi)
- **Autentikasi** — login dan logout admin.
- **Dashboard** — ringkasan akses pengelolaan.
- **Kelola Artikel** — buat, lihat, ubah, dan hapus artikel.
- **Kelola FAQ** — tambah dan hapus data FAQ.
- **Kelola Customer Stories** — buat, lihat, ubah, dan hapus cerita pengunjung.
- **Kelola Akun** — perbarui akun sendiri dan menambah akun admin baru.

## Aktor & Hak Akses

| Aktor | Deskripsi | Hak Akses |
|---|---|---|
| Pengunjung | Pengguna umum yang mengakses situs | Melihat beranda, membaca artikel, melihat customer stories, mengakses halaman kontak, dan melihat FAQ |
| Admin | Pengelola konten situs | Login/logout, mengelola artikel, mengelola FAQ, mengelola customer stories, memperbarui akun sendiri, dan menambah akun admin |

## Arsitektur Sistem

Aplikasi ini menerapkan pola **MVC (Model–View–Controller)** menggunakan framework Laravel:

| Lapisan | Tanggung Jawab | Implementasi di Proyek |
|---|---|---|
| **Model** | Representasi data dan aturan akses tabel | `app/Models/` (`Artikel`, `Faq`, `CustomerStory`, `AdminUser`, `User`) |
| **View** | Tampilan antarmuka pengguna | `resources/views/` (halaman publik, layout, dan halaman admin) |
| **Controller** | Logika permintaan, validasi, dan orkestrasi data–tampilan | `app/Http/Controllers/` (`HomeController`, `AuthController`, `AdminController`) |

Pendukung arsitektur lainnya:
- **Routing**: `routes/web.php` mendefinisikan route publik, autentikasi, dan route admin yang diproteksi middleware `auth`.
- **Database Migration**: `database/migrations/` mendefinisikan struktur tabel secara versioned.
- **Schema SQL**: `database/db_ijen_geopark.sql` sebagai referensi skema database.

### Struktur Direktori (ringkas)

```text
myapp/
├── app/
│   ├── Http/Controllers/      # HomeController, AuthController, AdminController
│   ├── Models/                # Artikel, Faq, CustomerStory, AdminUser
│   └── Providers/
├── database/
│   ├── migrations/            # Definisi struktur tabel
│   └── db_ijen_geopark.sql    # Dump/skema database
├── resources/
│   └── views/
│       ├── home.blade.php     # Halaman publik
│       ├── artikel.blade.php
│       ├── customer_stories.blade.php
│       ├── contact.blade.php
│       └── admin/             # Halaman pengelolaan konten
├── routes/
│   └── web.php                # Peta route aplikasi
└── public/                    # Aset publik (gambar, CSS, JS)
```

## Skema Data

```mermaid
erDiagram
    ADMIN_USERS {
        int id PK
        varchar username
        varchar password
    }

    ARTIKEL {
        int id PK
        varchar judul
        varchar label
        text ringkasan
        longtext konten
        varchar gambar
        float css_width
        float css_height
        float css_left
        float css_top
    }

    FAQ {
        int id PK
        varchar pertanyaan
        text jawaban
    }

    CUSTOMER_STORIES {
        bigint id PK
        varchar title
        text description
        varchar visitor_name
        varchar image
        timestamp created_at
        timestamp updated_at
    }
```

> Catatan: tabel-tabel konten bersifat independen (tidak memiliki relasi foreign key antar tabel), sesuai kebutuhan pengelolaan konten situs yang modular.

## Teknologi

- **Backend**: PHP, Laravel
- **Frontend**: Blade Template, CSS, JavaScript, Vite
- **Database**: MySQL / MariaDB
- **Tools**: Composer, Node.js, Git

## Menjalankan Proyek

Prasyarat: PHP, Composer, Node.js, dan MySQL/MariaDB.

```bash
cd myapp
composer install
cp .env.example .env
php artisan key:generate
```

Atur koneksi database di `.env`, lalu jalankan migrasi (atau impor `database/db_ijen_geopark.sql`):

```bash
php artisan migrate
npm install
npm run build
php artisan serve
```

Aplikasi dapat diakses melalui `http://localhost:8000`.

## Tim Pengembang

Proyek ini dikerjakan bersama oleh:

- **Rafael Devenang** ([@CrimsonsTempest](https://github.com/CrimsonsTempest))
- **Needlef** ([@Needlef](https://github.com/Needlef))
