# 24-Day Rust Backend Challenge
## Level 03 — Expert (Production System)

---

**Tema Utama:** *Learn to Scale* — Reliabilitas, Konkurensi Tingkat Lanjut, & Optimasi Performa  
**Target Akhir:** Mampu merancang, mengukur, mengoptimalkan, dan menjelaskan *trade-off* arsitektur sistem terdistribusi berkinerja tinggi di lingkungan produksi.

**Aturan Tantangan:**
1. Dilarang memakai AI untuk menulis, menyusun arsitektur, maupun memperbaiki kode.
2. Seluruh eksplorasi mengacu pada `docs.rs`, buku referensi *The Rustonomicon*, *Asynchronous Programming in Rust*, dan kode sumber *crate* terkait.
3. Setiap sistem wajib diukur performanya (latensi p99, *throughput*, alokasi memori) sebelum dan sesudah optimasi.

---

## Persiapan Awal (Prerequisites)
* **Alat Benchmarking & Profiling:** `cargo install flamegraph`, `wrk` atau `oha` (untuk *HTTP load testing*), serta `valgrind` atau `heaptrack` (opsional, untuk analisis alokasi memori).
* **Keterampilan Wajib:** Pemahaman mendalam mengenai Tokio *task spawning*, `Arc`, `RwLock`, dan protokol jaringan dasar (TCP/HTTP).

---

## Fase 1: Mini Message Broker (Day 1 – Day 4)
*Fokus: Custom Protocol Implementation, Zero-Copy Parsing, Pinning, dan Backpressure.*

### Day 1: Desain Custom Binary Protocol & Zero-Copy Framing
* **Materi:** Format pesan biner (*length-prefixed frames*), penghindaran alokasi ulang dengan `Bytes` dan `BytesMut`, serta implementasi `Encoder` dan `Decoder`.
* **Setup Crate:** `cargo add tokio --features full` dan `cargo add tokio-util --features codec` serta `cargo add bytes`
* **Target:** Buat proyek `cargo new mini-broker`. Rancang protokol biner sederhana di atas TCP yang mendukung perintah `PUBLISH <topic> <payload>`, `SUBSCRIBE <topic>`, dan `ACK <msg_id>` tanpa menyalin buffer payload secara berlebihan (*zero-copy*).
* **Kata Kunci `docs.rs`:** `bytes::Bytes`, `bytes::BytesMut`, `tokio_util::codec::Decoder`, `tokio_util::codec::Framed`
* **Kriteria Selesai:** Server TCP mampu mem-parsing ribuan frame pesan berurutan maupun terpecah (*partial TCP packets*) tanpa korupsi data.

### Day 2: Pinning, Future Internals, & Custom Stream
* **Materi:** Memahami mekanisme `Pin<&mut Self>`, `Unpin`, `Context`, `Waker`, dan pembuatan tipe asinkron manual melalui `poll_next` / `poll`.
* **Setup Crate:** `cargo add pin-project-lite`
* **Target:** Implementasikan *custom* `Stream` dan `Sink` untuk antrean pelanggan (*subscriber*) agar pengiriman pesan berjalan secara *lazy* sesuai kesiapan soket jaringan klien.
* **Kata Kunci `docs.rs`:** `std::pin::Pin`, `std::task::Poll`, `std::task::Waker`, `futures_core::Stream`
* **Kriteria Selesai:** Klien lambat tidak memblokir pengiriman pesan ke klien cepat lainnya pada topik yang sama.

### Day 3: Backpressure, Flow Control, & Ring Buffer
* **Materi:** Strategi penanganan konsumen lambat (*drop oldest*, *block producer*, atau *disconnect*), serta penggunaan *bounded ring buffer*.
* **Target:** Terapkan batas kapasitas antrean per topik dan mekanisme *credit-based flow control* (klien mengirim sinyal kapasitas buffer yang sanggup ia terima).
* **Kata Kunci `docs.rs`:** `tokio::sync::Semaphore`, `std::collections::VecDeque`
* **Kriteria Selesai:** Membanjiri broker dengan 100.000 pesan per detik saat konsumen lambat tidak menyebabkan penggunaan RAM melonjak tak terkendali (*OOM*).

### Day 4: Write-Ahead Log (WAL) & At-Least-Once Delivery
* **Materi:** Ketahanan data terhadap *crash* menggunakan append-only log di disk, `fsync` periodik, dan pelacakan pesan yang belum dikonfirmasi (*unacknowledged messages*).
* **Target:** Simpan pesan penting ke file log biner sebelum mengirim `ACK` ke *publisher*. Jika *subscriber* putus sebelum mengirim `ACK`, kirim ulang pesan saat ia terhubung kembali.
* **Kata Kunci `docs.rs`:** `tokio::fs::OpenOptions`, `tokio::io::AsyncWriteExt`
* **Kriteria Selesai:** Mematikan paksa proses broker (`kill -9`) dan menyalakannya ulang tetap memulihkan pesan yang belum diproses.

---

## Fase 2: Distributed Cache (Day 5 – Day 8)
*Fokus: Lock-Free / Low-Lock Concurrency, Sharding, dan Distribusi Node.*

### Day 5: Sharded Storage & Low-Lock Concurrency
* **Materi:** Mengurangi *lock contention* dengan memecah penyimpanan menjadi beberapa *shard* independen, penggunaan `parking_lot` atau peta konkuren tanpa kunci global, serta operasi atomik.
* **Setup Crate:** `cargo add dashmap parking_lot`
* **Target:** Buat proyek `cargo new dist-cache`. Bangun mesin penyimpanan *in-memory* konkuren dengan kebijakan penghapusan data otomatis (*LRU/LFU eviction*) dan pembersihan TTL latar belakang tanpa menghentikan seluruh server (*stop-the-world*).
* **Kata Kunci `docs.rs`:** `dashmap::DashMap`, `std::sync::atomic::AtomicU64`, `std::sync::atomic::Ordering`
* **Kriteria Selesai:** Operasi baca/tulis paralel dari 32 *thread* bersamaan berjalan tanpa penurunan *throughput* akibat antrean *mutex*.

### Day 6: Consistent Hashing & Cluster Topology
* **Materi:** Distribusi kunci merata ke beberapa node menggunakan *Consistent Hashing Ring* dan *Virtual Nodes* agar perpindahan data minimal saat ada node baru masuk atau keluar.
* **Target:** Implementasikan modul *hash ring* yang memetakan setiap kunci ke node pemiliknya serta mendukung replikasi data ke $N$ node berikutnya.
* **Kata Kunci `docs.rs`:** `std::collections::BTreeMap`, `std::hash::Hasher`
* **Kriteria Selesai:** Menambah 1 node baru ke klaster berisi 4 node hanya memindahkan sekitar 20–25% total kunci yang ada.

### Day 7: Node-to-Node Gossip Protocol & Failure Detection
* **Materi:** Komunikasi antar-node secara desentralisasi untuk mendeteksi node yang mati (*heartbeat* / *SWIM-style gossip*) tanpa *single point of failure*.
* **Target:** Jalankan 3 instance `dist-cache` di port berbeda yang saling bertukar status kesehatan lewat UDP/TCP dan otomatis mengeluarkan node yang tidak merespons dari *hash ring*.
* **Kata Kunci `docs.rs`:** `tokio::net::UdpSocket`, `tokio::time::interval`
* **Kriteria Selesai:** Mematikan satu instance otomatis membuat permintaan klien dialihkan ke node replika dalam hitungan detik.

### Day 8: Profiling & Memory Optimization
* **Materi:** Pengukuran latensi sub-milidetik, pencarian *bottleneck* CPU dengan *flamegraph*, dan pengurangan alokasi *heap* di jalur panas (*hot path*).
* **Setup Crate:** `cargo add --dev criterion`
* **Target:** Buat *micro-benchmark* menggunakan `criterion` untuk operasi `GET`/`SET`, lalu optimalkan struktur data kunci/nilai (misal menggunakan `CompactString` atau *arena/slab allocation*).
* **Kata Kunci `docs.rs`:** `criterion::Criterion`, `criterion::black_box`
* **Kriteria Selesai:** Tersedia laporan perbandingan *benchmark* sebelum dan sesudah optimasi dengan penurunan alokasi memori yang terukur.

---

## Fase 3: Distributed Job Processing System (Day 9 – Day 12)
*Fokus: Fault Tolerance, Distributed Locking, Idempotency, dan Graceful Shutdown.*

### Day 9: Distributed Leasing & Visibility Timeout
* **Materi:** Pola *visibility timeout* (pekerjaan yang diambil *worker* disembunyikan sementara dan otomatis muncul kembali jika *worker* mati sebelum selesai) dan *fencing tokens*.
* **Setup Crate:** `cargo add sqlx --features postgres,runtime-tokio,uuid,chrono` dan `cargo add redis --features tokio-comp,script`
* **Target:** Buat proyek `cargo new dist-jobs`. Rancang *coordinator* dan *worker* terpisah yang mengambil tugas secara atomik menggunakan skrip Lua Redis atau `FOR UPDATE SKIP LOCKED` di PostgreSQL.
* **Kata Kunci `docs.rs`:** `redis::Script`, `tokio::task::JoinSet`
* **Kriteria Selesai:** Menjalankan 5 proses *worker* secara paralel tidak pernah mengeksekusi pekerjaan yang sama dua kali secara bersamaan.

### Day 10: Heartbeat Worker, Idempotency, & Dead Letter Queue (DLQ)
* **Materi:** Perpanjangan masa sewa tugas (*lease renewal*) untuk pekerjaan berdurasi lama, kunci *idempotency* agar eksekusi ulang aman, serta isolasi tugas beracun (*poison pills*) ke DLQ.
* **Target:** Tambahkan mekanisme perpanjangan *lease* tiap 5 detik selama *worker* bekerja, serta pindahkan tugas yang gagal setelah batas maksimal ke tabel/antrean DLQ beserta jejak errornya.
* **Kata Kunci `docs.rs`:** `tokio::select!`, `tokio::time::MissedTickBehavior`
* **Kriteria Selesai:** Tugas yang selalu *panic* diisolasi ke DLQ tanpa menghentikan *worker* memproses tugas valid lainnya.

### Day 11: Advanced Async Runtime & CPU-Bound Offloading
* **Materi:** Memisahkan *I/O-bound runtime* dan *CPU-bound thread pool* agar komputasi berat tidak memblokir *reactor* jaringan Tokio (*executor starvation*).
* **Setup Crate:** `cargo add rayon`
* **Target:** Bangun dua *runtime* Tokio terpisah (satu khusus API/jaringan, satu khusus eksekusi tugas) dan jembatan komunikasi menggunakan `tokio::sync::oneshot` untuk tugas komputasi berat di `rayon`.
* **Kata Kunci `docs.rs`:** `tokio::runtime::Builder`, `tokio::task::spawn_blocking`, `tokio::sync::oneshot::channel`
* **Kriteria Selesai:** Latensi endpoint pengecekan status tetap di bawah 5 ms meskipun seluruh *worker* sedang memproses tugas kompresi/enkripsi CPU 100%.

### Day 12: Multi-Stage Graceful Shutdown & Draining
* **Materi:** Urutan penutupan sistem terdistribusi yang aman (*stop polling* -> *drain active tasks* -> *flush telemetry* -> *close DB pool*).
* **Setup Crate:** `cargo add tokio-util --features rt`
* **Target:** Implementasikan koordinator *shutdown* bertingkat yang menghentikan pengambilan tugas baru, menunggu tugas aktif tuntas, atau melepaskan *lease* kembali ke antrean jika waktu habis.
* **Kata Kunci `docs.rs`:** `tokio_util::sync::CancellationToken`, `tokio_util::task::TaskTracker`
* **Kriteria Selesai:** Melakukan *rolling restart* pada seluruh *worker* saat beban penuh tidak menghilangkan satu pun pekerjaan.

---

## Fase 4: High-Performance Reverse Proxy (Day 13 – Day 18)
*Fokus: Low-level HTTP/TLS (Hyper & Rustls), Zero-Copy Streaming, Load Balancing, & Security Hardening.*

### Day 13: Low-Level HTTP Server & Client dengan Hyper
* **Materi:** Bekerja langsung di lapisan protokol HTTP/1.1 & HTTP/2 menggunakan `hyper` (tanpa abstraksi framework tinggi) untuk kontrol penuh atas koneksi dan *body streaming*.
* **Setup Crate:** `cargo add hyper --features full` dan `cargo add hyper-util --features full` serta `cargo add http-body-util`
* **Target:** Buat proyek `cargo new turbo-proxy`. Bangun *reverse proxy* yang meneruskan *request* masuk ke layanan *upstream* secara *streaming* tanpa memuat seluruh *body* ke dalam RAM.
* **Kata Kunci `docs.rs`:** `hyper::service::service_fn`, `hyper::body::Incoming`, `hyper_util::client::legacy::Client`
* **Kriteria Selesai:** Proxy mampu meneruskan unggahan maupun unduhan berukuran gigabyte dengan jejak memori tetap rendah dan konstan.

### Day 14: Connection Pooling & Load Balancing Algorithms
* **Materi:** Penggunaan ulang koneksi TCP/HTTP ke *upstream* (*keep-alive pooling*) dan algoritma pembagian beban (*Round-Robin*, *Least Connections*, dan *Power of Two Choices / P2C*).
* **Target:** Implementasikan *load balancer* yang mendistribusikan trafik ke beberapa server *upstream* menggunakan algoritma *Least Connections* atau *P2C* berdasarkan jumlah request aktif tiap node secara atomik.
* **Kata Kunci `docs.rs`:** `std::sync::atomic::AtomicUsize`, `std::sync::Arc`
* **Kriteria Selesai:** Server *upstream* yang sedang lambat otomatis menerima lebih sedikit trafik baru dibandingkan node yang senggang.

### Day 15: TLS Termination dengan Rustls & Dynamic Certificate Reload
* **Materi:** Mengakhiri koneksi HTTPS di proxy menggunakan *memory-safe TLS* (`rustls`) serta pembaruan sertifikat TLS tanpa *restart* server (*hot-reload* untuk SNI/rotasi sertifikat).
* **Setup Crate:** `cargo add tokio-rustls rustls-pemfile`
* **Target:** Konfigurasikan proxy untuk menerima koneksi HTTPS (TLS 1.3) dan meneruskannya sebagai HTTP internal ke *upstream*, lengkap dengan *resolver* sertifikat dinamis.
* **Kata Kunci `docs.rs`:** `tokio_rustls::TlsAcceptor`, `rustls::server::ResolvesServerCert`
* **Kriteria Selesai:** Mengganti file sertifikat di disk langsung berlaku untuk koneksi TLS baru tanpa memutus koneksi yang sedang aktif.

### Day 16: Active Health Checks, Outlier Detection, & Retry Budgets
* **Materi:** Pemeriksaan kesehatan *upstream* secara berkala, *passive health check* (mengeluarkan node yang sering mengembalikan error `5xx`), serta pembatasan *retry* (*retry budget*) agar tidak memicu *retry storm* saat sistem terbebani.
* **Target:** Tambahkan *background health checker* dan mekanisme *retry* idempoten (`GET`/`HEAD`) yang otomatis berhenti melakukan *retry* jika rasio percobaan ulang melebihi 20% dari total trafik.
* **Kata Kunci `docs.rs`:** `tokio::time::timeout`, `tokio::sync::watch`
* **Kriteria Selesai:** Mematikan satu node *upstream* tidak menyebabkan kegagalan request di sisi klien selama masih ada node sehat.

### Day 17: Security Hardening (HTTP Smuggling, Slowloris, & Header Sanitization)
* **Materi:** Mitigasi kerentanan tingkat produksi: serangan *Slowloris* (pembatasan *header read timeout* & *body timeout*), pencegahan *HTTP Request Smuggling*, batas ukuran header/payload, serta sanitasi header berbahaya.
* **Target:** Terapkan batas waktu pembacaan header maksimal 5 detik, batas ukuran *body* dinamis per rute, *header stripping*, dan penambahan header keamanan standar (`Strict-Transport-Security`, `X-Content-Type-Options`).
* **Kata Kunci `docs.rs`:** `http_body_util::Limited`, `hyper::server::conn::http1::Builder`
* **Kriteria Selesai:** Simulasi serangan koneksi lambat (*slow client*) diputus otomatis oleh proxy tanpa menghabiskan slot koneksi aktif.

### Day 18: Load Testing & Latensi Tail (p95 / p99) Tuning
* **Materi:** Pengujian beban tinggi (*stress testing*), analisis latensi ekor (*tail latency* p95 & p99), dan penyetelan parameter soket OS (`TCP_NODELAY`, `SO_REUSEPORT`, ukuran *backlog*).
* **Setup Crate:** `cargo add socket2`
* **Target:** Jalankan *load test* menggunakan `oha` atau `wrk` dengan 500–1.000 koneksi konkuren, temukan hambatan performa, dan terapkan optimasi `TCP_NODELAY` serta penyetelan ukuran buffer.
* **Kata Kunci `docs.rs`:** `socket2::Socket`, `tokio::net::TcpListener`
* **Kriteria Selesai:** Tersedia catatan metrik *throughput* (req/sec) serta latensi p50, p95, dan p99 sebelum dan sesudah optimasi.

---

## Fase 5: Multi-Tenant SaaS Backend (Day 19 – Day 24)
*Fokus: Isolasi Data Tingkat Produksi, Per-Tenant Rate Limiting, Distributed Tracing, & Architectural Trade-offs.*

### Day 19: Arsitektur Multi-Tenancy & Isolasi Data (Row-Level Security)
* **Materi:** Perbandingan strategi isolasi data (*Shared Schema + RLS*, *Schema per Tenant*, *Database per Tenant*) dan penerapan *PostgreSQL Row-Level Security (RLS)* yang dikontrol otomatis oleh aplikasi.
* **Setup Crate:** `cargo add axum sqlx --features postgres,runtime-tokio,uuid,chrono`
* **Target:** Buat proyek `cargo new saas-core`. Rancang middleware/extractor yang membaca `TenantId` (dari subdomain atau header/JWT) lalu menyetel konteks sesi PostgreSQL (`SET LOCAL app.current_tenant = ...`) di setiap transaksi agar satu *tenant* mustahil melihat data *tenant* lain.
* **Kata Kunci `docs.rs`:** `sqlx::Transaction`, `axum::extract::FromRequestParts`
* **Kriteria Selesai:** Kueri `SELECT * FROM projects` tanpa klausa `WHERE` manual tetap hanya mengembalikan data milik *tenant* yang sedang aktif.

### Day 20: Per-Tenant Dynamic Rate Limiting & Quota Enforcement
* **Materi:** Penerapan kuota penggunaan API berdasarkan paket langganan (*Free*, *Pro*, *Enterprise*) yang disimpan di cache dan diperbarui secara dinamis tanpa *restart*.
* **Setup Crate:** `cargo add redis --features tokio-comp,script`
* **Target:** Bangun *rate limiter* berbasis *Token Bucket* yang mengambil konfigurasi kuota masing-masing *tenant* dari Redis/cache lokal dengan *invalidasi* instan saat *tenant* melakukan *upgrade* paket.
* **Kata Kunci `docs.rs`:** `redis::Script`, `dashmap::DashMap`
* **Kriteria Selesai:** Dua *tenant* berbeda mendapatkan batas kecepatan akses yang berbeda sesuai paket langganannya masing-masing.

### Day 21: Noisy Neighbor Mitigation & Fair Scheduling
* **Materi:** Mencegah satu *tenant* yang mengirim trafik raksasa atau menjalankan laporan berat melumpuhkan performa *tenant* lainnya (*noisy neighbor problem*).
* **Target:** Terapkan *per-tenant concurrency semaphore* dan *weighted fair queuing* pada pemrosesan tugas latar belakang agar *tenant* dengan trafik kecil tetap dilayani cepat tanpa terjebak antrean *tenant* besar.
* **Kata Kunci `docs.rs`:** `tokio::sync::Semaphore`, `tokio::sync::OwnedSemaphorePermit`
* **Kriteria Selesai:** Saat *Tenant A* mengirim 10.000 tugas sekaligus, permintaan dari *Tenant B* tetap diproses dalam hitungan milidetik.

### Day 22: End-to-End Distributed Tracing & OpenTelemetry
* **Materi:** Propagasi konteks pelacakan (*W3C Trace Context*) lintas layanan (dari *Reverse Proxy* -> *SaaS Backend* -> *Job Worker*) dan ekspor metrik ke Prometheus/OpenTelemetry.
* **Setup Crate:** `cargo add opentelemetry opentelemetry_sdk tracing-opentelemetry`
* **Target:** Integrasikan OpenTelemetry sehingga satu permintaan HTTP yang memicu pekerjaan latar belakang dan panggilan antar-layanan muncul dalam satu pohon *trace* utuh dengan atribut `tenant.id`.
* **Kata Kunci `docs.rs`:** `tracing_opentelemetry::OpenTelemetryLayer`, `opentelemetry::global`
* **Kriteria Selesai:** Seluruh perjalanan request dari pintu masuk proxy hingga eksekusi *worker* terlihat menyambung dalam satu `trace_id`.

### Day 23: Fault Injection & Chaos Testing
* **Materi:** Menguji ketahanan sistem terhadap kegagalan nyata (*network latency spike*, *database connection drop*, *Redis timeout*) secara terkontrol.
* **Target:** Buat modul *fault injection* (aktif hanya via konfigurasi pengujian) yang menyuntikkan latensi acak dan kegagalan parsial ke database/cache, lalu verifikasi apakah *circuit breaker*, *timeout*, dan *graceful degradation* berjalan sesuai rancangan.
* **Kata Kunci `docs.rs`:** `tokio::time::sleep`, `rand::Rng`
* **Kriteria Selesai:** Ketika Redis dimatikan atau dibuat lambat 5 detik, SaaS Backend tetap melayani rute inti dengan mode *degraded* tanpa ikut *hang*.

### Day 24: Architecture Decision Records (ADR) & Production Readiness Review
* **Materi:** Kemampuan merumuskan dan menjelaskan alasan teknis di balik setiap keputusan arsitektur beserta *trade-off*-nya (konsistensi vs ketersediaan, latensi vs *throughput*, kompleksitas operasional vs performa).
* **Target:** Tulis dokumen `ARCHITECTURE.md` di repositori proyek yang memuat:
  1. Diagram alur sistem end-to-end dari Proxy hingga Worker & Database.
  2. Minimal 4 *Architecture Decision Records* (ADR) yang menjelaskan *trade-off* pilihanmu (misal: alasan memilih *Shared Schema + RLS* dibanding *Database per Tenant*, alasan menggunakan *bounded channel* & strategi *backpressure* tertentu, serta kompromi keamanan vs performa di *reverse proxy*).
  3. Ringkasan hasil *benchmark* dan *load test* beserta rencana kapasitas produksi.
* **Kriteria Selesai:** Dokumen `ARCHITECTURE.md` lengkap, objektif, dan mampu menjelaskan titik lemah (*bottleneck*) sistem jika trafik naik 10x lipat.

---

## Panduan Rekayasa Produksi Tanpa AI
1. **Jangan Optimasi Sebelum Mengukur:** Optimasi tanpa profil sering kali justru merusak keterbacaan kode tanpa dampak nyata. Selalu mulai dari *baseline benchmark*, identifikasi *hot path* lewat *flamegraph*, lalu ukur ulang setelah perubahan.
2. **Waspadai .await di Dalam MutexGuard:** Menahan lock sinkron (std::sync::Mutex atau parking_lot::Mutex) melewati titik .await dapat menyebabkan deadlock pada thread executor Tokio. Selalu batasi cakupan lock di dalam blok { ... } sebelum melakukan operasi asinkron.
3. **Pahami Batas Cancellation Safety:** Dalam blok tokio::select!, tidak semua Future aman dibatalkan di tengah jalan (misal membaca sebagian frame dari soket). Pastikan cabang yang digunakan di dalam select! bersifat cancel-safe atau simpan state pembacaannya secara eksplisit.
