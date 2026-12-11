# 16-Day Rust Backend Challenge
## Level 1 — Newbie (Zero-to-Hero Edition)

**Target Akhir:** Mampu membangun REST API dari nol dengan Rust, menghubungkannya ke database relasional, serta memahami siklus hidup permintaan HTTP.

**Aturan Main:**
1. Dilarang memakai AI generatif untuk menulis atau memperbaiki kode.
2. Gunakan pencarian di `docs.rs`, dokumentasi lokal via `cargo doc --open`, dan contoh kode di GitHub resmi tiap library.
3. Jangan terburu-buru melewati hari pertama hingga keenam karena bagian ini adalah pondasi terpenting agar tidak tersesat saat masuk ke kode jaringan.

---

## Persiapan Sebelum Day 1 (Day 0)
* **Instalasi:** Pasang `rustup`, `rustc`, dan `cargo` dari situs resmi Rust.
* **Latihan Pemanasan:** Selesaikan 25 latihan pertama dari proyek komunitas **Rustlings** (topik variabel, fungsi, `if`, `vec`, dan *move semantics*) agar terbiasa membaca pesan error `rustc`.
* **Perangkat Pendukung:** Siapkan PostgreSQL (lokal atau Docker), CLI migrasi (`cargo install sqlx-cli --no-default-features --features postgres`), dan alat uji API (`curl` atau HTTPie).

---

## Fase 1: CLI-Based Task Manager (Day 1 – Day 6)
*Fokus: Melatih otot logika memori Rust, kepemilikan data, dan struktur program sebelum mengenal jaringan.*

### Day 1: Sintaks Dasar & Kepemilikan Data (Ownership)
* **Materi:** Variabel `let` & `mut`, tipe data dasar, dan aturan *ownership* (perpindahan kepemilikan nilai).
* **Target:** Buat proyek `cargo new cli-tasks`. Tulis fungsi untuk membuat string judul tugas dan memindahkannya ke dalam vektor daftar tugas.
* **Kata Kunci `docs.rs`:** `std::vec::Vec`, `std::string::String`
* **Kriteria Selesai:** Program bisa dikompilasi dan mencetak daftar judul tugas ke layar.

### Day 2: Peminjaman Referensi (Borrowing) & Struct
* **Materi:** Referensi baca (`&T`), referensi ubah (`&mut T`), pembuatan tipe kustom `struct`, dan blok `impl`.
* **Target:** Buat `struct Task` dengan field `id`, `title`, dan `completed`. Buat fungsi yang meminjam daftar tugas untuk menampilkan isi tanpa menghapus kepemilikan datanya.
* **Kata Kunci `docs.rs`:** `std::fmt::Display`
* **Kriteria Selesai:** Tidak ada error *value borrowed here after move* saat fungsi dipanggil berulang kali.

### Day 3: Enum & Pattern Matching
* **Materi:** Pembuatan `enum` (misalnya `Priority` atau `Command`) dan pencocokan pola dengan `match` serta `if let`.
* **Target:** Tangani argumen baris perintah (`add`, `list`, `done`, `delete`) menggunakan `enum` dan `match`.
* **Kata Kunci `docs.rs`:** `std::env::args`, `std::option::Option`
* **Kriteria Selesai:** Aplikasi merespons perintah berbeda sesuai argumen terminal yang diketik pengguna.

### Day 4: Penanganan Error Tanpa Panic
* **Materi:** Perbedaan `Option<T>` dan `Result<T, E>`, serta penggunaan operator propagasi `?` untuk meneruskan error ke pemanggil.
* **Target:** Ganti seluruh pemanggilan `.unwrap()` saat membaca argumen atau mengurai angka ID dengan penanganan `Result` yang aman.
* **Kata Kunci `docs.rs`:** `std::result::Result`, `std::num::ParseIntError`
* **Kriteria Selesai:** Memasukkan ID berupa huruf atau argumen kosong menampilkan pesan error yang sopan, bukan *crash*.

### Day 5: Pemisahan Modul & Pengenalan Trait
* **Materi:** Mengatur struktur file dengan `mod`, `pub`, `use`, serta membuat `trait` dan *generics* sederhana.
* **Target:** Pecah kode menjadi `models.rs`, `storage.rs`, dan `error.rs`. Buat *trait* `TaskStore` untuk kontrak simpan dan muat data.
* **Kata Kunci `docs.rs`:** `std::error::Error`
* **Kriteria Selesai:** File `main.rs` bersih dan hanya bertugas mengatur alur utama aplikasi.

### Day 6: Simpan Data ke File JSON (Serde)
* **Materi:** Serialisasi dan deserialisasi struktur data Rust ke format teks JSON.
* **Setup Crate:** `cargo add serde --features derive` dan `cargo add serde_json`
* **Target:** Implementasikan penyimpanan daftar tugas ke file lokal `tasks.json` setiap kali data diubah.
* **Kata Kunci `docs.rs`:** `serde::Serialize`, `serde::Deserialize`, `serde_json::from_str`, `serde_json::to_string_pretty`, `std::fs`
* **Kriteria Selesai:** Data tugas tetap ada setelah program ditutup dan dijalankan ulang.

---

## Fase 2: URL Shortener Sederhana (Day 7 – Day 9)
*Fokus: Mengenal pemrograman asinkron, routing HTTP, dan berbagi memori antar-request.*

### Day 7: Server HTTP Asinkron Pertama
* **Materi:** Konsep `async`/`await`, runtime Tokio, dan pembuatan rute HTTP dasar.
* **Setup Crate:** `cargo add axum tokio --features tokio/full`
* **Target:** Buat proyek `cargo new url-shortener`. Buat rute `GET /health` yang membalas status `200 OK`.
* **Kata Kunci `docs.rs`:** `tokio::main`, `axum::Router`, `axum::routing::get`
* **Kriteria Selesai:** Server aktif dan merespons permintaan dari terminal atau browser.

### Day 8: Shared State & Pembuatan Kode Pendek
* **Materi:** Membagikan data ke seluruh *handler* secara aman lintas *thread* menggunakan `Arc` dan `RwLock`.
* **Setup Crate:** `cargo add serde --features derive` dan `cargo add rand`
* **Target:** Buat `POST /shorten` yang menerima JSON URL panjang, membuat kode acak 6 huruf, dan menyimpannya dalam `HashMap` di memori.
* **Kata Kunci `docs.rs`:** `axum::extract::State`, `axum::extract::Json`, `std::sync::Arc`, `tokio::sync::RwLock`
* **Kriteria Selesai:** Mengirim payload URL mengembalikan JSON berisi kode singkat yang unik.

### Day 9: Pengalihan URL (Redirect)
* **Materi:** Ekstraksi variabel dari jalur URL dan pembuatan respons pengalihan HTTP.
* **Target:** Buat `GET /{code}` yang mencari kode di `HashMap`. Jika ada, alihkan ke URL asli; jika tidak, kirim status `404 Not Found`.
* **Kata Kunci `docs.rs`:** `axum::extract::Path`, `axum::response::Redirect`, `axum::http::StatusCode`
* **Kriteria Selesai:** Membuka tautan pendek di browser otomatis meneruskan pengguna ke alamat tujuan.

---

## Fase 3: REST API Todo Service dengan Database (Day 10 – Day 13)
*Fokus: Koneksi database relasional permanen dan operasi CRUD lengkap.*

### Day 10: Koneksi PostgreSQL & Migrasi Tabel
* **Materi:** Konfigurasi `.env`, *connection pool*, dan pembuatan skema tabel lewat file migrasi SQL.
* **Setup Crate:** `cargo add sqlx --features postgres,runtime-tokio,uuid,chrono` dan `cargo add dotenvy uuid --features v4,serde chrono --features serde`
* **Target:** Buat proyek `cargo new todo-api`. Buat migrasi tabel `todos` (`id`, `title`, `completed`, `created_at`) dan inisialisasi `PgPool`.
* **Kata Kunci `docs.rs`:** `sqlx::postgres::PgPoolOptions`, `dotenvy::dotenv`
* **Kriteria Selesai:** Tabel terbuat di database dan aplikasi berhasil membuat koneksi pool saat dijalankan.

### Day 11: Operasi Create & Read Database
* **Materi:** Menjalankan kueri SQL asinkron dan memetakan baris tabel ke `struct`.
* **Target:** Buat endpoint `POST /todos` untuk menambah tugas baru dan `GET /todos` untuk mengambil semua data.
* **Kata Kunci `docs.rs`:** `sqlx::query_as`, `sqlx::FromRow`
* **Kriteria Selesai:** Data yang dikirim lewat API tersimpan permanen di PostgreSQL.

### Day 12: Operasi Update, Delete, & Filter Query
* **Materi:** Membaca parameter kueri URL opsional dan memperbarui baris database.
* **Target:** Lengkapi `GET /todos/{id}`, `PATCH /todos/{id}`, dan `DELETE /todos/{id}`, serta filter `GET /todos?completed=true`.
* **Kata Kunci `docs.rs`:** `axum::extract::Query`, `axum::extract::Path`
* **Kriteria Selesai:** Seluruh operasi ubah dan hapus berjalan akurat serta membalas `404` jika ID tidak ditemukan.

### Day 13: Pemetaan Error HTTP Terpusat
* **Materi:** Mengubah error database atau validasi menjadi respons JSON yang seragam.
* **Target:** Buat enum `AppError` yang mengimplementasikan `IntoResponse` agar *handler* dapat menggunakan operator `?` secara bersih.
* **Kata Kunci `docs.rs`:** `axum::response::IntoResponse`
* **Kriteria Selesai:** Kesalahan internal atau data kosong menghasilkan pesan JSON rapi dengan kode status HTTP yang sesuai.

---

## Fase 4: Simple Authentication API (Day 14 – Day 16)
*Fokus: Keamanan kata sandi, penerbitan token sesi, dan perlindungan rute.*

### Day 14: Registrasi User & Password Hashing
* **Materi:** Mengamankan kata sandi dengan algoritma *hashing* satu arah sebelum disimpan ke database.
* **Setup Crate:** `cargo add argon2`
* **Target:** Buat tabel `users` (`id`, `email`, `password_hash`) dan endpoint `POST /auth/register`. Tolak pendaftaran jika email sudah dipakai.
* **Kata Kunci `docs.rs`:** `argon2::Argon2`, `argon2::password_hash::PasswordHasher`, `argon2::password_hash::SaltString`
* **Kriteria Selesai:** Kolom password di database berisi hash acak Argon2 dan email ganda membalas `409 Conflict`.

### Day 15: Login & Pembuatan Token JWT
* **Materi:** Verifikasi hash kata sandi dan pembuatan token autentikasi JWT.
* **Setup Crate:** `cargo add jsonwebtoken`
* **Target:** Buat `POST /auth/login` untuk mencocokkan kredensial dan mengembalikan token JWT jika valid.
* **Kata Kunci `docs.rs`:** `argon2::password_hash::PasswordVerifier`, `jsonwebtoken::encode`, `jsonwebtoken::EncodingKey`
* **Kriteria Selesai:** Login valid menghasilkan string token; password salah membalas `401 Unauthorized`.

### Day 16: Proteksi Endpoint dengan Custom Extractor
* **Materi:** Memvalidasi permintaan sebelum masuk ke *handler* menggunakan `FromRequestParts`.
* **Target:** Buat *extractor* `AuthUser` untuk memeriksa header `Authorization: Bearer <token>`, lalu terapkan pada endpoint `GET /me`.
* **Kata Kunci `docs.rs`:** `axum::extract::FromRequestParts`, `jsonwebtoken::decode`, `jsonwebtoken::DecodingKey`, `jsonwebtoken::Validation`
* **Kriteria Selesai:** Endpoint `GET /me` mengembalikan data user jika token valid, dan otomatis menolak permintaan tanpa token.

---

## Panduan Bertahan Hidup Tanpa AI
1. **Perbaiki Error dari Urutan Paling Atas:** Compiler `rustc` sering memunculkan banyak error beruntun akibat satu kesalahan kecil di baris atas. Selesaikan error pertama dulu, lalu kompilasi ulang.
2. **Manfaatkan Dokumentasi Offline:** Jalankan `cargo doc --open` di folder proyek untuk melihat seluruh daftar fungsi dan contoh penggunaan dari versi *crate* yang terpasang.
3. **Pelajari Folder `examples/`:** Hampir semua pustaka utama seperti `axum` dan `sqlx` menyediakan folder `examples/` di repositori GitHub resminya sebagai referensi pola kode yang idiomatis.
