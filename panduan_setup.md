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

## 6. Menjalankan Pengujian (Opsional)

Untuk menjalankan feature test pada frontend:

```bash
php artisan test
```

---

## Troubleshooting

| Masalah | Penyebab | Solusi |
| :--- | :--- | :--- |
| Error `SQLSTATE[HY000]: no such table: sessions` | `SESSION_DRIVER` masih bernilai `database` di `.env` | Ubah `SESSION_DRIVER=file` dan `CACHE_STORE=file` di `.env`, lalu jalankan `php artisan config:clear` |
| Gagal Login / `Connection refused` / Data kosong | Server Backend belum menyala atau berjalan di port berbeda | Pastikan Backend berjalan dengan `php artisan serve --port=8010` dan `API_URL=http://127.0.0.1:8010/api` di `.env` Frontend |
| Perubahan `.env` tidak berpengaruh | Konfigurasi Laravel masih ter-cache | Jalankan `php artisan config:clear` lalu restart `php artisan serve` |
| Live tracking di halaman `boarding-scan` tidak terhubung | Halaman tersebut menggunakan fallback default `http://127.0.0.1:8010` | Sangat disarankan untuk selalu menjalankan Backend di port **`8010`** |
| Google Login gagal redirect kembali ke Frontend | `FRONTEND_URL` di `.env` Backend tidak cocok | Pastikan `FRONTEND_URL=http://localhost:8000` di `.env` Backend dan akses Frontend melalui `http://localhost:8000` |
