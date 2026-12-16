# Panduan Setup BusFlow Frontend (`main`)

Panduan ini menjelaskan langkah-langkah instalasi **BusFlow Frontend** pertama kali setelah melakukan `git clone`, serta cara menghubungkannya ke **BusFlow Backend API**.

---

## Ringkasan Arsitektur

Aplikasi BusFlow terdiri dari 2 project Laravel yang terpisah dan harus berjalan bersamaan:

| Aplikasi | Repository | Port Default | Peran |
| :--- | :--- | :--- | :--- |
| **Frontend** (`main`) | `BusFlow-frontend` | `8000` (`http://127.0.0.1:8000`) | UI Web (Blade + JS), autentikasi session token, panggilan API ke backend |
| **Backend** | `BusFlow-backend` | `8010` (`http://127.0.0.1:8010`) | REST API (Laravel Sanctum), database MySQL, logika bisnis |

---

## Prasyarat (Prerequisites)

Pastikan perangkat Anda sudah terinstal:

- **PHP >= 8.2** (ekstensi standar Laravel: `openssl`, `pdo`, `mbstring`, `tokenizer`, `xml`, `ctype`, `json`, `fileinfo`, `curl`)
- **Composer**
- **Git**
- **MySQL / MariaDB** (misalnya melalui Laragon atau XAMPP) — *dibutuhkan untuk Backend*
- **Node.js & NPM** *(opsional, karena tampilan utama sudah menggunakan CDN Tailwind CSS; hanya diperlukan jika ingin mem-build asset Vite)*

---

## 1. Clone Repository Frontend

Buka terminal (PowerShell / Command Prompt / Git Bash), lalu jalankan:

```bash
git clone https://github.com/natanieljoshe/BusFlow-frontend.git
cd BusFlow-frontend
```

> **Catatan:** Jika Anda menaruhnya di dalam folder bernama `main`, cukup masuk ke folder tersebut (`cd main`).

---

## 2. Install Dependency PHP

Jalankan Composer untuk mengunduh seluruh package Laravel:

```bash
composer install
```

*(Opsional)* Jika Anda berencana memodifikasi asset CSS/JS dengan Vite:

```bash
npm install
```

---

## 3. Konfigurasi File `.env` Frontend

### a. Salin `.env.example` menjadi `.env`

**Windows (PowerShell / CMD):**
```powershell
copy .env.example .env
```

**Git Bash / macOS / Linux:**
```bash
cp .env.example .env
```

### b. Generate Application Key

```bash
php artisan key:generate
```

### c. Sesuaikan Pengaturan di `.env`

Buka file `.env` dan pastikan nilai berikut sudah disesuaikan:

```env
APP_NAME=BusFlow
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

# Gunakan driver file agar frontend tidak wajib membuat tabel database sendiri
SESSION_DRIVER=file
QUEUE_CONNECTION=sync
CACHE_STORE=file

# URL Backend REST API (WAJIB ditambahkan)
API_URL=http://127.0.0.1:8010/api
```

> **Penting:**
> - Secara default, `.env.example` menggunakan `SESSION_DRIVER=database` dan `CACHE_STORE=database`. Mengubahnya ke `file` (dan `QUEUE_CONNECTION=sync`) adalah cara termudah karena seluruh data utama disimpan di Backend, bukan di database Frontend.
> - Jika Anda tetap ingin menggunakan driver `database` (SQLite), buat file kosong `database/database.sqlite` lalu jalankan `php artisan migrate`.
> - Variabel `API_URL` **belum ada** di `.env.example`, jadi pastikan Anda menambahkannya di bagian bawah `.env`.

---

## 4. Setup & Jalankan Backend (`BusFlow-backend`)

Agar frontend dapat login dan mengambil data, Backend API harus aktif terlebih dahulu.

### a. Clone & Masuk ke Folder Backend

```bash
git clone https://github.com/natanieljoshe/BusFlow-backend.git
cd BusFlow-backend
```

> **Tips Struktur Folder (Opsional):** Untuk fitur **GA Optimizer Results** (`/admin/ga-results`), frontend membaca file JSON hasil optimasi pada path relatif `../BusFlow-backend/storage/app/optimizations/`. Jika fitur tersebut digunakan, letakkan folder `BusFlow-backend` sejajar (satu parent folder) dengan folder frontend.

### b. Install Dependency & Setup `.env` Backend

```bash
composer install
copy .env.example .env
php artisan key:generate
```

### c. Konfigurasi Database MySQL di `.env` Backend

1. Buat database kosong di MySQL (contoh: `pcu_sem4_wfd_tugas_uas` atau `busflow_db`).
2. Sesuaikan konfigurasi database di file `.env` milik **Backend**:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=pcu_sem4_wfd_tugas_uas
DB_USERNAME=root
DB_PASSWORD=
```

3. *(Opsional — jika menggunakan Login Google)* Tambahkan konfigurasi berikut di `.env` Backend:

```env
FRONTEND_URL=http://localhost:8000
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REDIRECT_URI=http://localhost:8010/api/auth/google/callback
```

### d. Jalankan Migrasi Database

```bash
php artisan migrate
```

*(Jika tersedia seeder, jalankan `php artisan db:seed` atau `php artisan migrate --seed`.)*

### e. Jalankan Server Backend di Port `8010`

Jalankan perintah berikut di terminal Backend:

```bash
php artisan serve --port=8010
```

Pastikan backend aktif pada `http://127.0.0.1:8010`.

---

## 5. Jalankan Frontend & Verifikasi Koneksi

Buka **terminal baru** di folder Frontend (`main` / `BusFlow-frontend`), lalu jalankan:

```bash
php artisan serve
```

Frontend akan berjalan di **`http://127.0.0.1:8000`** (atau `http://localhost:8000`).

### Cara Memastikan Frontend & Backend Sudah Terhubung

1. **Cek API Backend:** Buka `http://127.0.0.1:8010/api/routes` di browser. Jika berhasil, browser akan menampilkan respons JSON.
2. **Cek Halaman Frontend:** Buka `http://127.0.0.1:8000` di browser.
3. **Uji Autentikasi:** Buka `http://127.0.0.1:8000/register` untuk membuat akun baru atau `http://127.0.0.1:8000/login` untuk masuk. Jika berhasil diarahkan ke dashboard (Admin / User / Sopir), berarti koneksi Frontend ↔ Backend sudah berjalan dengan baik.

---

## 6. Daftar Lengkap Route Frontend (`routes/web.php`)

Base URL default: `http://127.0.0.1:8000`

### a. Publik & Autentikasi

| Method | Route | Keterangan |
| :--- | :--- | :--- |
| `GET` | `/` | Halaman landing (welcome) |
| `GET` | `/login` | Halaman login |
| `POST` | `/local-login` | Proxy login ke `POST /api/login` & simpan `api_token` di session |
| `GET` | `/register` | Halaman registrasi akun baru |
| `POST` | `/local-register` | Proxy registrasi ke `POST /api/register` & simpan session |
| `GET` | `/auth/google/success` | Callback penerimaan token dari Google OAuth Backend |
| `POST` | `/logout` | Hapus session `api_token` & `user` lalu redirect ke `/` |

### b. Admin & Operator (`middleware: role:admin,operator`)

| Method | Route | Keterangan |
| :--- | :--- | :--- |
| `GET` | `/admin/dashboard` | Dashboard ringkasan statistik admin |
| `GET` | `/admin/fleet` | Manajemen armada bus (CRUD & assign sopir/rute) |
| `GET` | `/admin/fleet/{id}` | Detail armada bus |
| `GET` | `/admin/routes` | Manajemen rute bus |
| `GET` | `/admin/routes/{id}` | Detail rute, daftar halte pada rute, & trip terkait |
| `GET` | `/admin/haltes` | Manajemen halte beserta peta interaktif (Leaflet) |
| `GET` | `/admin/users` | Manajemen akun pengguna |
| `GET` | `/admin/staff` | Manajemen sopir & kondektur |
| `GET` | `/admin/staff/{type}/{id}` | Profil detail staff (`driver` / `conductor`) |
| `GET` | `/admin/analytics` | Grafik & analitik operasional |
| `GET` | `/admin/boarding-scanner` | Halaman pemindai QR boarding (admin/operator) |
| `GET` | `/admin/ga-optimizer` | Konfigurasi & eksekusi Genetic Algorithm Schedule Optimizer |
| `GET` | `/admin/ga-results` | Visualisasi hasil optimasi GA (`?job_id=...`) |

### c. Penumpang / Passenger (`middleware: role:passenger`)

| Method | Route | Keterangan |
| :--- | :--- | :--- |
| `GET` | `/user` | Redirect otomatis ke `/user/routes` |
| `GET` | `/user/routes` | Daftar rute bus tersedia untuk penumpang |
| `GET` | `/user/routes/details/{id?}` | Detail rute, halte, & pemesanan perjalanan |
| `GET` | `/user/busstop/{uid?}` | Informasi halte / bus stop |
| `GET` | `/user/boarding-scan` | QR boarding & live tracking posisi bus (`current-position`) |
| `GET` | `/user/my-trip` | Riwayat & status perjalanan aktif penumpang (tap-out) |
| `GET` | `/user/my-wallet` | Cek saldo, riwayat transaksi, & top-up wallet |

### d. Sopir & Kondektur (`middleware: role:driver,conductor`)

| Method | Route | Keterangan |
| :--- | :--- | :--- |
| `GET` | `/sopir/home` | Beranda sopir/kondektur & daftar trip hari ini |
| `GET` | `/sopir/trip-details` | Detail rute trip & update posisi lokasi bus |
| `GET` | `/sopir/history` | Riwayat trip sopir/kondektur |
| `GET` | `/sopir/boarding-scanner` | Pemindai QR boarding penumpang |

---

## 7. Panduan & Skenario Testing Frontend

### a. Menjalankan Automated Test (PHPUnit)

Frontend menggunakan driver session & cache berbasis array saat testing (sudah diatur di `phpunit.xml`), sehingga aman dijalankan kapan saja tanpa mengubah database Backend.

```bash
# Jalankan seluruh test (Unit + Feature)
php artisan test

# Jalankan hanya Unit Test
php artisan test --testsuite=Unit

# Jalankan hanya Feature Test
php artisan test --testsuite=Feature

# Jalankan suite UI & RBAC Frontend
php artisan test tests/Feature/FrontendUiTest.php

# Jalankan satu test method spesifik
php artisan test --filter=test_operator_access_restrictions
```

### b. Daftar Suite & Skenario Automated Test

| Kategori | File Test | Cakupan Skenario |
| :--- | :--- | :--- |
| **Unit Test** | `tests/Unit/ExampleTest.php` | Sanity check dasar PHPUnit |
| **Feature — Health** | `tests/Feature/ExampleTest.php` | Verifikasi halaman `/` merespons HTTP `200` |
| **Feature — UI & RBAC** | `tests/Feature/FrontendUiTest.php` | 1. `test_guest_user_redirection_to_login`: Tamu tanpa login diarahkan ke `/login`<br>2. `test_operator_sidebar_link_visibility`: Menu sidebar menyesuaikan hak akses operator<br>3. `test_operator_access_restrictions`: Pembatasan akses route admin untuk role selain yang diizinkan<br>4. `test_wallet_page_ui_rendering`: Rendering halaman `/user/my-wallet`<br>5. `test_halte_page_leaflet_map_rendering`: Rendering peta Leaflet pada halaman `/admin/haltes` |

### c. Skenario Testing Manual End-to-End di Browser

Pastikan Backend (`:8010`, sudah di-seed) dan Frontend (`:8000`) keduanya aktif, lalu uji alur berikut:

1. **Alur Admin (`admin@busflow.com` / `password123`)**
   - Login di `/login` → otomatis diarahkan ke `/admin/dashboard`.
   - Buka `/admin/haltes` → klik tambah halte, pastikan peta **Leaflet** tampil dan koordinat tersimpan.
   - Buka `/admin/fleet` → edit bus, pastikan dropdown **Driver** dan **Route** terisi dari API dan perubahan tersimpan.
   - Buka `/admin/users` & `/admin/staff` → pastikan data tampil dari Backend API.
2. **Alur Operator (`operator@busflow.com` / `password123`)**
   - Login di `/login` → cek visibilitas menu sidebar dan akses ke halaman operasional (`/admin/routes`, `/admin/boarding-scanner`).
3. **Alur Penumpang (`budi@example.com` / `password123`)**
   - Login di `/login` → diarahkan ke `/user/routes`.
   - Buka `/user/my-wallet` → lakukan top-up (misal Rp 50.000), pastikan saldo langsung bertambah.
   - Pilih rute di `/user/routes`, buat booking, lalu cek QR di `/user/boarding-scan` dan status perjalanan di `/user/my-trip`.
4. **Alur Sopir (`driver@busflow.com` / `password123`)**
   - Login di `/login` → diarahkan ke `/sopir/home`.
   - Buka `/sopir/boarding-scanner` → uji scan token QR penumpang.
   - Buka `/sopir/trip-details` → uji update lokasi bus dan cek pembaruannya pada live tracking penumpang.

---

## Troubleshooting

| Masalah | Penyebab | Solusi |
| :--- | :--- | :--- |
| Error `SQLSTATE[HY000]: no such table: sessions` | `SESSION_DRIVER` masih bernilai `database` di `.env` | Ubah `SESSION_DRIVER=file` dan `CACHE_STORE=file` di `.env`, lalu jalankan `php artisan config:clear` |
| Gagal Login / `Connection refused` / Data kosong | Server Backend belum menyala atau berjalan di port berbeda | Pastikan Backend berjalan dengan `php artisan serve --port=8010` dan `API_URL=http://127.0.0.1:8010/api` di `.env` Frontend |
| Perubahan `.env` tidak berpengaruh | Konfigurasi Laravel masih ter-cache | Jalankan `php artisan config:clear` lalu restart `php artisan serve` |
| Live tracking di halaman `boarding-scan` tidak terhubung | Halaman tersebut menggunakan fallback default `http://127.0.0.1:8010` | Sangat disarankan untuk selalu menjalankan Backend di port **`8010`** |
| Google Login gagal redirect kembali ke Frontend | `FRONTEND_URL` di `.env` Backend tidak cocok | Pastikan `FRONTEND_URL=http://localhost:8000` di `.env` Backend dan akses Frontend melalui `http://localhost:8000` |
