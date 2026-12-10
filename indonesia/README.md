# 14-Day Rust Backend Challenge (No-AI Edition)

**Studi Kasus Proyek:** `taskflow-api` (REST API Manajemen Task & Proyek)  
**Aturan Utama:**
1. Kerjakan seluruh fitur di dalam **1 repositori yang sama** secara bertahap dari Day 1 hingga Day 14.
2. **Dilarang menggunakan AI** (ChatGPT, Copilot, Claude, dll.) untuk menulis atau memperbaiki kode.
3. Gunakan `cargo add` sesuai kebutuhan harian, dokumentasi resmi (`docs.rs`), dokumentasi lokal (`cargo doc --open`), dan folder `examples/` di GitHub crate terkait.

---

## Persiapan Sebelum Day 1 (Prerequisites)

* **Rust Toolchain:** `rustup`, `rustc`, `cargo`
* **Container Runtime:** Docker & Docker Compose (untuk PostgreSQL, Redis, & Kafka)
* **Database CLI:** `cargo install sqlx-cli --no-default-features --features postgres`
* **API Testing Tool:** `curl`, HTTPie, Bruno, atau Postman

### Target Spesifikasi API & Database
* **Tabel `users`:** `id (UUID PK)`, `email (VARCHAR UNIQUE)`, `password_hash (TEXT)`, `created_at (TIMESTAMPTZ)`
* **Tabel `tasks`:** `id (UUID PK)`, `user_id (UUID FK)`, `title (VARCHAR)`, `description (TEXT)`, `status (VARCHAR)`, `created_at (TIMESTAMPTZ)`
* **Endpoints:** `GET /health`, `POST /echo`, `POST /auth/register`, `POST /auth/login`, serta CRUD `/tasks` dan `/tasks/{id}`.

---

## Minggu 1: Fondasi HTTP, Arsitektur, & Database

### Day 1: Inisialisasi Server HTTP & Routing Dasar
* **Target:** Buat project baru (`cargo new taskflow-api`), jalankan server asinkron dasar, buat `GET /health` (`200 OK`) dan `POST /echo` (terima & kembalikan JSON).
* **Setup Crate:** `cargo add axum tokio --features tokio/full serde --features serde/derive serde_json`
* **Referensi Docs:**
  * Buka `docs.rs` -> cari crate `axum` (*Routing* & *Handlers*), `axum::extract::Json`, `serde::Deserialize`, `tokio::main`
* **Kriteria Selesai:** Request `POST /echo` dengan JSON valid mengembalikan JSON yang sama (`200 OK`).

### Day 2: Modularitas & Centralized Error Handling
* **Target:** Pecah kode ke folder (`routes/`, `handlers/`, `models/`, `error.rs`). Buat `enum AppError` yang mengimplementasikan `IntoResponse` agar error mengembalikan JSON konsisten.
* **Setup Crate:** `cargo add thiserror`
* **Referensi Docs:**
  * Cari di `docs.rs`: `axum::error_handling`, `axum::response::IntoResponse`, `thiserror::Error`
* **Kriteria Selesai:** Tidak ada `.unwrap()` di handler; error mengembalikan JSON terstruktur (misal `{"error": "..."}`).

### Day 3: Konfigurasi Environment & Structured Logging
* **Target:** Baca konfigurasi dari `.env` (port, database URL, JWT secret) ke `struct Config`, dan pasang structured logging.
* **Setup Crate:** `cargo add dotenvy tracing tracing-subscriber --features tracing-subscriber/env-filter`
* **Referensi Docs:**
  * Cari di `docs.rs`: `dotenvy::dotenv`, `std::env::var`, `tracing::info`, `tracing_subscriber::fmt`
* **Kriteria Selesai:** Aplikasi gagal start dengan pesan jelas jika variabel `.env` wajib kosong, dan log muncul rapi di terminal.

### Day 4: Koneksi PostgreSQL & Database Migration
* **Target:** Jalankan PostgreSQL, buat skema tabel `users` dan `tasks` lewat migrasi SQL (`sqlx migrate`), dan buat `PgPool` saat start.
* **Setup Crate:** `cargo add sqlx --features postgres,runtime-tokio,uuid,chrono uuid --features v4,serde chrono --features serde`
* **Referensi Docs:**
  * Cari di `docs.rs`: `sqlx::postgres::PgPoolOptions`, `sqlx::migrate`
  * GitHub Repo `launchbadge/sqlx` -> folder `sqlx-cli`
* **Kriteria Selesai:** Tabel `users` dan `tasks` terbuat di PostgreSQL dan koneksi `PgPool` berhasil saat `cargo run`.

### Day 5: State Sharing & Operasi Create / Read (CRUD Part 1)
* **Target:** Suntikkan `PgPool` ke router lewat `State`, lalu buat `POST /tasks` dan `GET /tasks` (dukung filter query parameter `?status=done`).
* **Referensi Docs:**
  * Cari di `docs.rs`: `axum::extract::State`, `axum::extract::Query`, `sqlx::query_as`
* **Kriteria Selesai:** Data task tersimpan permanen di PostgreSQL dan bisa difilter lewat query string URL.

### Day 6: Update, Delete, & Validasi Input
* **Target:** Lengkapi `GET /tasks/{id}`, `PATCH /tasks/{id}`, dan `DELETE /tasks/{id}`. Tambahkan validasi payload input (misal judul minimal 3 karakter).
* **Setup Crate:** `cargo add validator --features derive`
* **Referensi Docs:**
  * Cari di `docs.rs`: `axum::extract::Path`, `validator::Validate`
* **Kriteria Selesai:** ID tidak ditemukan mengembalikan `404 Not Found`; input tidak valid mengembalikan `400`/`422`.

### Day 7: Integration Testing & Graceful Shutdown
* **Target:** Buat *integration test* di folder `tests/` yang menguji alur penuh HTTP ke database testing, serta tambah *graceful shutdown* saat `Ctrl+C`.
* **Setup Crate:** `cargo add --dev tower --features util`
* **Referensi Docs:**
  * GitHub Repo `tokio-rs/axum` -> folder `examples/testing` dan `examples/graceful-shutdown`
  * Cari di `docs.rs`: `tower::ServiceExt` (`oneshot`)
* **Kriteria Selesai:** Perintah `cargo test` hijau (pass) tanpa menyalakan server manual di terminal lain.

---

## Minggu 2: Middleware, Keamanan, Redis, & Deployment

### Day 8: Custom Middleware & Request Tracing
* **Target:** Buat middleware kustom yang menyisipkan header `X-Request-ID` unik di setiap request dan mencatat durasi eksekusi tiap request dalam milidetik.
* **Setup Crate:** `cargo add tower-http --features trace,request-id`
* **Referensi Docs:**
  * Cari di `docs.rs`: `axum::middleware`, `axum::middleware::from_fn`, `tower_http::trace::TraceLayer`
* **Kriteria Selesai:** Setiap response HTTP memiliki header `X-Request-ID` dan log terminal menampilkan durasi proses dalam `ms`.

### Day 9: Registrasi User & Password Hashing
* **Target:** Buat endpoint `POST /auth/register` yang menyimpan user baru ke database dengan password yang telah di-hash secara aman.
* **Setup Crate:** `cargo add argon2`
* **Referensi Docs:**
  * Cari di `docs.rs`: `argon2::Argon2`, `argon2::password_hash::PasswordHasher`, `SaltString`
* **Kriteria Selesai:** Kolom `password_hash` tersimpan dalam format hash Argon2, dan email duplikat mengembalikan `409 Conflict`.

### Day 10: Login & Autentikasi JWT (Custom Extractor)
* **Target:** Buat endpoint `POST /auth/login` untuk menerbitkan token JWT, serta buat *custom extractor* (`AuthUser`) guna memproteksi seluruh rute `/tasks` agar tiap user hanya bisa mengelola task miliknya sendiri.
* **Setup Crate:** `cargo add jsonwebtoken`
* **Referensi Docs:**
  * Cari di `docs.rs`: `jsonwebtoken::encode`, `jsonwebtoken::decode`, `axum::extract::FromRequestParts`
  * GitHub Repo `tokio-rs/axum` -> folder `examples/jwt`
* **Kriteria Selesai:** Mengakses `/tasks` tanpa header `Authorization: Bearer <token>` ditolak dengan status `401 Unauthorized`.

### Day 11: Caching dengan Redis
* **Target:** Hubungkan aplikasi ke Redis, simpan hasil `GET /tasks/{id}` ke cache dengan TTL 60 detik, dan lakukan *cache invalidation* saat task di-update atau dihapus.
* **Setup Crate:** `cargo add redis --features tokio-comp,connection-manager`
* **Referensi Docs:**
  * Cari di `docs.rs`: `redis::aio::ConnectionManager`, `redis::AsyncCommands` (`get`, `set_ex`, `del`)
* **Kriteria Selesai:** Request kedua pada `GET /tasks/{id}` dalam rentang 60 detik mengambil data dari Redis tanpa query ke PostgreSQL.

### Day 12: Rate Limiting dengan Redis
* **Target:** Bangun middleware *rate limiter* berbasis Redis (misal maksimal 20 request/menit per IP atau User) untuk melindungi endpoint dari spam.
* **Referensi Docs:**
  * Dokumentasi Redis (`redis.io/docs`): perintah `INCR` dan `EXPIRE` (pola *Fixed Window Counter*)
  * Cari di `docs.rs`: `axum::extract::ConnectInfo`
* **Kriteria Selesai:** Request ke-21 dalam satu menit diblokir dengan status `429 Too Many Requests`.

### Day 13: Background Worker & Message Queue (Channel / Kafka)
* **Target:** Kirim event log/notifikasi secara asinkron saat task baru dibuat tanpa memblokir response HTTP. Pilih antara internal worker (`tokio::sync::mpsc`) atau integrasi langsung dengan Apache Kafka (`rdkafka`).
* **Setup Crate:** *(Opsional jika pakai Kafka)* `cargo add rdkafka`
* **Referensi Docs:**
  * Cari di `docs.rs`: `tokio::sync::mpsc::channel`, `tokio::spawn`
  * Jika pakai Kafka, cari di `docs.rs`: `rdkafka::producer::FutureProducer`, `rdkafka::consumer::StreamConsumer`
  * GitHub Repo `fede1024/rust-rdkafka` -> folder `examples`
* **Kriteria Selesai:** Endpoint `POST /tasks` langsung merespons klien sementara worker latar belakang memproses event secara terpisah.

### Day 14: Containerization (Multi-Stage Docker Build)
* **Target:** Bungkus aplikasi Rust ke dalam `Dockerfile` menggunakan *multi-stage build* agar ukuran image kecil, lalu jalankan seluruh service (App + Postgres + Redis) menggunakan `docker-compose.yml`.
* **Referensi Docs:**
  * Dokumentasi Docker (`https://docker.com`): topik `Multi-stage builds`
  * GitHub Repo `launchbadge/sqlx`: topik `SQLX_OFFLINE` (`cargo sqlx prepare`) untuk compile tanpa koneksi database aktif saat build Docker
* **Kriteria Selesai:** Satu perintah `docker compose up --build` berhasil menjalankan API, PostgreSQL, dan Redis secara bersamaan.

---

## Tips Bertahan Hidup Tanpa AI
1. **Gunakan dokumentasi lokal offline:** Jalankan `cargo doc --open` di terminal untuk membuka dokumentasi dari versi crate persis yang terpasang di `Cargo.toml` kamu.
2. **Jangan panik melihat error compiler:** Baca pesan `rustc` dari atas ke bawah; Rust hampir selalu memberi tahu baris mana yang bermasalah beserta saran perbaikannya.
3. **Intip folder `examples/`:** Hampir semua repository resmi crate Rust di GitHub memiliki folder `examples/` yang siap dijalankan dengan `cargo run --example <nama_contoh>`.
