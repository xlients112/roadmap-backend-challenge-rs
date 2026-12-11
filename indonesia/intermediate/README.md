# 20-Day Rust Backend Challenge
## Level 02 — Intermediate (Engineering)

---

**Tema Utama:** *Learn to Design* — Arsitektur Modular & Engineering Practices  
**Target Akhir:** Mampu merancang sistem backend modular dengan beberapa komponen yang saling berkomunikasi, mengelola konkurensi serta transaksi data dengan aman, dan menerapkan pengujian otomatis.

**Aturan Tantangan:**
1. Dilarang memakai AI untuk menulis, melengkapi, maupun memperbaiki kode.
2. Seluruh desain arsitektur dan pemecahan masalah mengacu pada `docs.rs`, dokumentasi lokal `cargo doc --open`, dan repositori resmi masing-masing *crate*.
3. Setiap fase berfokus pada pola rekayasa perangkat lunak (*design patterns*) nyata di ekosistem Rust.

---

## Persiapan Awal (Prerequisites)
* **Infrastruktur Lokal:** PostgreSQL dan Redis (jalankan menggunakan Docker Compose agar mudah di-reset).
* **Alat Pengujian:** `curl`, `websocat` (untuk menguji WebSocket), dan `cargo-nextest` (opsional, untuk menjalankan tes lebih cepat).

---

## Fase 1: E-Commerce Backend (Day 1 – Day 6)
*Fokus: Arsitektur berlapis (Repository Pattern), transaksi atomik, caching, RBAC, dan observabilitas.*

### Day 1: Arsitektur Modular & Repository Pattern (Advanced Traits)
* **Materi:** *Associated types*, `async_trait` atau *return-position impl Trait* dalam *trait*, dan *generics* dengan *trait bounds* (`Send + Sync + 'static`).
* **Target:** Buat proyek `cargo new ecommerce-api`. Pisahkan lapisan kode menjadi `domain/`, `repository/`, `service/`, dan `http/`. Definisikan *trait* `ProductRepository` dan `OrderRepository` agar *business logic* terlepas dari implementasi database.
* **Kata Kunci `docs.rs`:** `std::sync::Arc`, `axum::extract::State`
* **Kriteria Selesai:** Lapisan *service* hanya bergantung pada abstraksi *trait*, bukan langsung pada struct database.

### Day 2: Lifetimes dalam Konteks Nyata & Validasi Domain
* **Materi:** Anotasi *lifetime* eksplisit (`'a`) pada *struct* pembawa referensi (seperti *zero-copy parser*, *query builder*, atau konteks request) agar tidak melakukan alokasi `.clone()` berlebihan.
* **Target:** Buat modul pemrosesan keranjang belanja dan kalkulator diskon/pajak yang meminjam referensi data produk & kupon menggunakan *struct* ber-lifetime `'a`.
* **Kata Kunci `docs.rs`:** `std::borrow::Cow`, `std::marker::PhantomData`
* **Kriteria Selesai:** Kompilasi berhasil tanpa memindahkan kepemilikan (*move*) atau menyalin seluruh daftar item saat validasi harga.

### Day 3: Transaksi Database & Connection Pooling
* **Materi:** Konfigurasi batas maksimal koneksi, *timeout* pada *connection pool*, serta transaksi ACID (`BEGIN`, `COMMIT`, `ROLLBACK`) untuk mencegah *race condition* stok barang.
* **Setup Crate:** `cargo add sqlx --features postgres,runtime-tokio,uuid,chrono`
* **Target:** Buat endpoint `POST /orders` yang dalam satu transaksi database mengurangi stok produk (`FOR UPDATE`), membuat data pesanan, dan menyimpan item pesanan. Jika satu item stoknya habis, seluruh transaksi dibatalkan otomatis.
* **Kata Kunci `docs.rs`:** `sqlx::Pool`, `sqlx::Transaction`, `sqlx::Postgres::begin`
* **Kriteria Selesai:** Simulasi dua pesanan bersamaan untuk sisa 1 stok barang hanya meloloskan satu pesanan, sedangkan pesanan kedua gagal dengan rapi.

### Day 4: Caching Katalog Produk dengan Redis
* **Materi:** Pola *Cache-Aside* (baca dari cache dulu; jika kosong, ambil dari database lalu simpan ke cache) dan *cache invalidation* saat data diubah.
* **Setup Crate:** `cargo add redis --features tokio-comp,connection-manager`
* **Target:** Simpan detail produk (`GET /products/{id}`) ke Redis dengan TTL tertentu, dan hapus kunci cache tersebut saat admin memperbarui harga atau stok (`PATCH /products/{id}`).
* **Kata Kunci `docs.rs`:** `redis::aio::ConnectionManager`, `redis::AsyncCommands`
* **Kriteria Selesai:** Permintaan berulang ke produk yang sama tidak memicu kueri SQL ke PostgreSQL hingga TTL habis atau data diperbarui.

### Day 5: Authentication & Role-Based Authorization (RBAC)
* **Materi:** Membedakan hak akses pengguna berdasarkan peran (`Customer` vs `Admin`) menggunakan *custom extractor* berlapis.
* **Setup Crate:** `cargo add jsonwebtoken argon2`
* **Target:** Buat *extractor* `AuthUser` untuk pengguna biasa (membuat pesanan) dan `AdminUser` yang menolak akses pengguna non-admin dengan status `403 Forbidden` pada rute pengelolaan produk.
* **Kata Kunci `docs.rs`:** `axum::extract::FromRequestParts`, `axum::http::StatusCode`
* **Kriteria Selesai:** Token pengguna dengan role `Customer` ditolak saat mencoba menambah atau menghapus produk.

### Day 6: Observability, Structured Logging, & Integration Testing
* **Materi:** Pelacakan alur eksekusi lintas fungsi dengan `#[instrument]`, *request ID*, serta pembuatan *integration test* terisolasi.
* **Setup Crate:** `cargo add tracing tracing-subscriber --features tracing-subscriber/json,env-filter` dan `cargo add --dev tower --features util`
* **Target:** Pasang *structured logging* format JSON yang merekam `user_id` dan `order_id` di setiap proses *checkout*, lalu tulis *integration test* di folder `tests/` untuk menguji alur register -> tambah produk -> buat pesanan.
* **Kata Kunci `docs.rs`:** `tracing::instrument`, `tracing::Span`, `tower::ServiceExt`
* **Kriteria Selesai:** `cargo test` hijau seluruhnya dan log JSON menampilkan konteks lengkap tiap tahapan transaksi.

---

## Fase 2: Job Queue & Background Worker (Day 7 – Day 10)
*Fokus: Tokio runtime, pengelolaan task asinkron, komunikasi antar-thread lewat channel, dan graceful shutdown.*

### Day 7: Tokio Runtime, Task Spawning, & MPSC Channel
* **Materi:** Perbedaan *green threads* Tokio dengan OS *threads*, pengiriman pesan antar-komponen menggunakan *Multi-Producer Single-Consumer* (`mpsc`), dan *backpressure* pada *bounded channel*.
* **Target:** Buat proyek `cargo new job-worker`. Bangun API `POST /jobs` yang menerima tugas berat (misal pembuatan laporan PDF atau pengiriman email massal) lalu mengirimkannya ke antrean `tokio::sync::mpsc::channel` tanpa membuat klien menunggu proses selesai.
* **Kata Kunci `docs.rs`:** `tokio::spawn`, `tokio::sync::mpsc::channel`, `tokio::sync::mpsc::Sender`
* **Kriteria Selesai:** Endpoint langsung membalas `202 Accepted` dalam hitungan milidetik sementara *worker* memproses tugas di latar belakang.

### Day 8: Worker Pool & Concurrency Limiting (Semaphore)
* **Materi:** Membatasi jumlah pekerjaan paralel agar CPU/memori tidak habis menggunakan `Semaphore` dan manajemen beberapa *worker*.
* **Target:** Jalankan kumpulan *worker* yang membatasi maksimal 5 pekerjaan berat berjalan bersamaan. Jika antrean penuh, API mengembalikan status `503 Service Unavailable`.
* **Kata Kunci `docs.rs`:** `tokio::sync::Semaphore`, `tokio::task::JoinSet`
* **Kriteria Selesai:** Mengirim 20 pekerjaan sekaligus hanya mengeksekusi 5 pekerjaan pada satu waktu secara bergantian.

### Day 9: Persistent Queue, Retry Mechanism, & Exponential Backoff
* **Materi:** Menyimpan status pekerjaan (`Pending`, `Processing`, `Completed`, `Failed`) di PostgreSQL atau Redis agar tidak hilang saat aplikasi mati, serta mekanisme coba ulang bertahap.
* **Target:** Jika *worker* gagal mengeksekusi tugas, jadwalkan ulang tugas tersebut dengan jeda waktu meningkat (`2s`, `4s`, `8s`) hingga maksimal 3 kali percobaan.
* **Kata Kunci `docs.rs`:** `tokio::time::sleep`, `std::time::Duration`
* **Kriteria Selesai:** Pekerjaan yang disimulasikan gagal akan dicoba ulang otomatis sesuai jeda eksponensial sebelum ditandai gagal permanen.

### Day 10: Graceful Shutdown & Signal Handling
* **Materi:** Menyebarkan sinyal berhenti ke seluruh *worker* aktif menggunakan `broadcast` atau `CancellationToken` agar pekerjaan yang sedang berjalan dituntaskan sebelum proses keluar.
* **Setup Crate:** `cargo add tokio-util --features rt`
* **Target:** Tangkap sinyal `SIGINT`/`SIGTERM`, hentikan penerimaan request HTTP baru, dan tunggu seluruh *worker* menyelesaikan tugas yang sedang berjalan (dengan batas waktu maksimal 15 detik).
* **Kata Kunci `docs.rs`:** `tokio::signal::ctrl_c`, `tokio::select!`, `tokio_util::sync::CancellationToken`
* **Kriteria Selesai:** Menekan `Ctrl+C` saat tugas sedang diproses tidak memutus pekerjaan di tengah jalan.

---

## Fase 3: Real-Time Chat Backend (Day 11 – Day 13)
*Fokus: Komunikasi dua arah (WebSocket), Shared State berkecepatan tinggi, dan Pub/Sub.*

### Day 11: WebSocket Handshake & Manajemen Koneksi
* **Materi:** Peningkatan protokol HTTP ke WebSocket dan pemisahan aliran baca (`SplitStream`) serta tulis (`SplitSink`).
* **Setup Crate:** `cargo add axum --features ws` dan `cargo add futures-util`
* **Target:** Buat proyek `cargo new chat-server`. Buat endpoint `GET /ws` yang menerima koneksi WebSocket dan membalas setiap pesan teks dari klien (*echo*).
* **Kata Kunci `docs.rs`:** `axum::extract::ws::WebSocketUpgrade`, `axum::extract::ws::Message`, `futures_util::StreamExt`
* **Kriteria Selesai:** Dua klien dapat terhubung bersamaan menggunakan `websocat` tanpa saling memblokir.

### Day 12: Chat Rooms dengan Shared State & Broadcast Channel
* **Materi:** Mengombinasikan `Arc<RwLock<HashMap<RoomId, broadcast::Sender>>>` untuk mendistribusikan pesan ke seluruh anggota ruangan secara real-time.
* **Target:** Dukung perintah bergabung ke ruangan tertentu (`join <room>`) dan kirim pesan ke semua pengguna di ruangan yang sama. Bersihkan data ruangan dari memori jika sudah kosong.
* **Kata Kunci `docs.rs`:** `tokio::sync::broadcast::channel`, `std::sync::RwLock`
* **Kriteria Selesai:** Pesan yang dikirim satu pengguna langsung diterima oleh seluruh pengguna lain di ruangan yang sama.

### Day 13: Riwayat Pesan & Kehadiran Pengguna (Presence)
* **Materi:** Menyimpan pesan masuk secara asinkron ke database tanpa memperlambat pengiriman WebSocket, serta melacak daftar pengguna yang sedang aktif (*online*).
* **Target:** Simpan setiap pesan ke PostgreSQL melalui *background channel* dan siarkan notifikasi sistem saat ada pengguna masuk atau keluar ruangan.
* **Kata Kunci `docs.rs`:** `tokio::sync::broadcast::error::RecvError`, `tokio::sync::mpsc::unbounded_channel`
* **Kriteria Selesai:** Pengguna yang baru bergabung dapat mengambil 20 riwayat pesan terakhir lewat `GET /rooms/{id}/messages`.

---

## Fase 4: File Storage Service (Day 14 – Day 16)
*Fokus: Pemrosesan stream biner besar secara efisien tanpa memenuhi RAM.*

### Day 14: Streaming Upload Multipart
* **Materi:** Membaca data *chunk* demi *chunk* dari `Multipart` stream dan menuliskannya langsung ke disk asinkron agar unggahan file berukuran ratusan MB tidak memakan RAM berlebih.
* **Setup Crate:** `cargo add axum --features multipart` dan `cargo add tokio-util --features io`
* **Target:** Buat proyek `cargo new storage-service`. Buat endpoint `POST /files` yang memvalidasi tipe MIME, menghitung hash SHA-256 selama proses *streaming*, dan menyimpan metadata file ke PostgreSQL.
* **Kata Kunci `docs.rs`:** `axum::extract::Multipart`, `tokio::fs::File`, `tokio::io::AsyncWriteExt`
* **Kriteria Selesai:** Mengunggah file 100 MB hanya menggunakan memori RAM dalam hitungan megabyte kecil.

### Day 15: Streaming Download & HTTP Range Requests
* **Materi:** Mengubah file lokal menjadi *byte stream* HTTP dan mendukung pengunduhan sebagian (*resumable download* / *video seeking*) lewat header `Range`.
* **Target:** Buat endpoint `GET /files/{id}` yang mengirimkan file sebagai *stream* dan mendukung header `Range: bytes=start-end` dengan status `206 Partial Content`.
* **Kata Kunci `docs.rs`:** `tokio_util::io::ReaderStream`, `axum::body::Body::from_stream`, `tokio::io::AsyncSeekExt`
* **Kriteria Selesai:** File media dapat diputar dan digeser (*seek*) langsung dari pemutar video atau diunduh parsial via `curl -r`.

### Day 16: Signed URL Sementara (Presigned Links)
* **Materi:** Pembuatan tautan unduhan sementara yang ditandatangani menggunakan HMAC-SHA256 beserta parameter waktu kedaluwarsa (*expiry timestamp*).
* **Setup Crate:** `cargo add hmac sha2 hex`
* **Target:** Buat endpoint `POST /files/{id}/share` yang menghasilkan URL bertanda tangan valid selama 5 menit, dan validasi tanda tangan tersebut pada rute `GET /public/{id}`.
* **Kata Kunci `docs.rs`:** `hmac::Mac`, `sha2::Sha256`
* **Kriteria Selesai:** URL dapat diakses tanpa token login selama belum kedaluwarsa, dan otomatis ditolak (`403`) jika waktu habis atau parameter URL diubah.

---

## Fase 5: API Gateway (Day 17 – Day 20)
*Fokus: Menggabungkan seluruh konsep menjadi pintu masuk terpusat (Reverse Proxy, Rate Limiting, Circuit Breaker).*

### Day 17: Reverse Proxy & Request Forwarding
* **Materi:** Meneruskan metode HTTP, jalur URL, header, dan *streaming body* dari klien ke layanan *backend* di belakangnya menggunakan klien HTTP asinkron.
* **Setup Crate:** `cargo add reqwest --features stream`
* **Target:** Buat proyek `cargo new api-gateway`. Konfigurasikan aturan *routing* dinamis berdasarkan awalan jalur (misal `/api/shop/*` diteruskan ke *E-Commerce Service*, `/api/files/*` ke *Storage Service*).
* **Kata Kunci `docs.rs`:** `reqwest::Client`, `axum::extract::Request`, `axum::body::Body`
* **Kriteria Selesai:** Klien cukup menghubungi satu port Gateway untuk mengakses berbagai layanan berbeda di belakangnya.

### Day 18: Centralized Auth & Header Injection
* **Materi:** Memvalidasi token JWT sekali di tingkat Gateway sebelum permintaan menyentuh layanan internal.
* **Target:** Pasang middleware autentikasi di Gateway. Jika valid, suntikkan header internal seperti `X-User-Id` dan `X-User-Role` ke permintaan yang diteruskan ke layanan *downstream*, serta hapus header tersebut jika dikirim langsung oleh klien luar (*header spoofing prevention*).
* **Kata Kunci `docs.rs`:** `axum::middleware::from_fn_with_state`, `axum::http::HeaderMap`
* **Kriteria Selesai:** Layanan di belakang Gateway menerima identitas pengguna terverifikasi tanpa perlu memvalidasi ulang JWT.

### Day 19: Distributed Rate Limiting (Redis Sliding Window / Token Bucket)
* **Materi:** Membatasi laju permintaan lintas instance menggunakan skrip Lua atomik di Redis agar perhitungan tidak meleset saat trafik tinggi.
* **Target:** Terapkan batas kuota request berbeda per rute atau per pengguna (misal 60 req/menit untuk pengguna terautentikasi, 15 req/menit untuk tamu) dan sertakan header `X-RateLimit-Remaining` serta `Retry-After`.
* **Kata Kunci `docs.rs`:** `redis::Script`, `axum::extract::ConnectInfo`
* **Kriteria Selesai:** Permintaan berlebih langsung ditahan di Gateway dengan status `429 Too Many Requests` sebelum membebani layanan *backend*.

### Day 20: Circuit Breaker & Health Aggregation
* **Materi:** Mencegah kegagalan berantai (*cascading failure*) ketika salah satu layanan *backend* mati menggunakan pola *Circuit Breaker* (*Closed*, *Open*, *Half-Open*) yang disimpan dalam *Shared State*.
* **Target:** Lacak tingkat kegagalan (*timeout* / error `5xx`) tiap layanan *upstream*. Jika gagal 5 kali berturut-turut, buka sirkuit selama 30 detik agar Gateway langsung membalas `502/503` tanpa menunggu *timeout*, lalu uji kembali secara bertahap. Sediakan juga endpoint `GET /gateway/health` yang merangkum status seluruh layanan.
* **Kata Kunci `docs.rs`:** `std::sync::atomic::AtomicUsize`, `std::time::Instant`, `tokio::time::timeout`
* **Kriteria Selesai:** Ketika salah satu layanan *backend* dimatikan, Gateway tetap responsif dan otomatis pulih kembali saat layanan tersebut hidup lagi.

---

## Panduan Arsitektur Tanpa AI
1. **Desain Kontrak Sebelum Kode:** Sebelum menulis implementasi fungsi, tuliskan terlebih dahulu definisi `struct`, `enum`, dan `trait` beserta tanda tangan fungsi (*function signature*)-nya. Jika kontrak tipe datanya sudah bersih, sisa logikanya akan jauh lebih mudah ditulis.
2. **Perhatikan Batas `Send` dan `'static`:** Saat bekerja dengan `tokio::spawn` atau `axum::State`, compiler akan sering mengingatkan jika ada tipe data yang tidak aman dipindahkan antar-*thread* (seperti `Rc` atau `RefCell`). Gunakan `Arc`, `Mutex`, atau `RwLock` sebagai gantinya.
3. **Gunakan `cargo test -- --nocapture`:** Saat menulis *integration test* di level ini, tambahkan bendera `--nocapture` agar output `tracing` dan log error database terlihat jelas di terminal saat proses pengujian gagal.
