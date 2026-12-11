# 20-Day Rust Backend Challenge
## Level 02 — Intermediate (Engineering)

---

**Main Theme:** *Learn to Design* — Modular Architecture & Engineering Practices  
**Final Target:** Able to design a modular backend system with multiple communicating components, securely manage concurrency and data transactions, and implement automated testing.

**Challenge Rules:**
1. Prohibited from using AI to write, complete, or fix code.
2. All architectural designs and problem-solving must refer to `docs.rs`, local documentation via `cargo doc --open`, and the official repository of each crate.
3. Each phase focuses on real software engineering *design patterns* within the Rust ecosystem.

---

## Prerequisites
* **Local Infrastructure:** PostgreSQL and Redis (run using Docker Compose for easy resetting).
* **Testing Tools:** `curl`, `websocat` (for testing WebSockets), and `cargo-nextest` (optional, for running tests faster).

---

## Phase 1: E-Commerce Backend (Day 1 – Day 6)
*Focus: Layered architecture (Repository Pattern), atomic transactions, caching, RBAC, and observability.*

### Day 1: Modular Architecture & Repository Pattern (Advanced Traits)
* **Material:** *Associated types*, `async_trait` or *return-position impl Trait* inside traits, and *generics* with *trait bounds* (`Send + Sync + 'static`).
* **Target:** Create a `cargo new ecommerce-api` project. Separate the code layers into `domain/`, `repository/`, `service/`, and `http/`. Define `ProductRepository` and `OrderRepository` traits so that business logic is decoupled from database implementation.
* **`docs.rs` Keywords:** `std::sync::Arc`, `axum::extract::State`
* **Completion Criteria:** The service layer depends solely on trait abstractions rather than directly on database structs.

### Day 2: Lifetimes in Real Contexts & Domain Validation
* **Material:** Explicit lifetime annotations (`'a`) on reference-holding structs (such as *zero-copy parsers*, *query builders*, or request contexts) to avoid excessive `.clone()` allocations.
* **Target:** Create a shopping cart processing module and a discount/tax calculator that borrows product data and coupon references using lifetime `'a` structs.
* **`docs.rs` Keywords:** `std::borrow::Cow`, `std::marker::PhantomData`
* **Completion Criteria:** Compilation succeeds without moving ownership or copying the entire item list during price validation.

### Day 3: Database Transactions & Connection Pooling
* **Material:** Configuring max connection limits, connection pool timeouts, and ACID transactions (`BEGIN`, `COMMIT`, `ROLLBACK`) to prevent stock race conditions.
* **Crate Setup:** `cargo add sqlx --features postgres,runtime-tokio,uuid,chrono`
* **Target:** Create a `POST /orders` endpoint that, within a single database transaction, decreases product stock (`FOR UPDATE`), creates the order record, and saves the order items. If any item runs out of stock, the entire transaction is automatically rolled back.
* **`docs.rs` Keywords:** `sqlx::Pool`, `sqlx::Transaction`, `sqlx::Postgres::begin`
* **Completion Criteria:** Simulating two concurrent orders for the last remaining item stock allows only one order to succeed while the second order fails cleanly.

### Day 4: Product Catalog Caching with Redis
* **Material:** *Cache-Aside* pattern (read from cache first; if missing, fetch from database and store in cache) and cache invalidation when data is modified.
* **Crate Setup:** `cargo add redis --features tokio-comp,connection-manager`
* **Target:** Cache product details (`GET /products/{id}`) in Redis with a specific TTL, and delete the cache key when an admin updates the price or stock (`PATCH /products/{id}`).
* **`docs.rs` Keywords:** `redis::aio::ConnectionManager`, `redis::AsyncCommands`
* **Completion Criteria:** Repeated requests for the same product do not trigger SQL queries to PostgreSQL until the TTL expires or the data is updated.

### Day 5: Authentication & Role-Based Authorization (RBAC)
* **Material:** Distinguishing user access rights based on roles (`Customer` vs `Admin`) using layered custom extractors.
* **Crate Setup:** `cargo add jsonwebtoken argon2`
* **Target:** Create an `AuthUser` extractor for regular users (creating orders) and an `AdminUser` extractor that denies non-admin user access with a `403 Forbidden` status on product management routes.
* **`docs.rs` Keywords:** `axum::extract::FromRequestParts`, `axum::http::StatusCode`
* **Completion Criteria:** Tokens from users with the `Customer` role are rejected when attempting to add or delete products.

### Day 6: Observability, Structured Logging, & Integration Testing
* **Material:** Cross-function execution path tracing with `#[instrument]`, request IDs, and isolated integration test creation.
* **Crate Setup:** `cargo add tracing tracing-subscriber --features tracing-subscriber/json,env-filter` and `cargo add --dev tower --features util`
* **Target:** Set up JSON-structured logging that records `user_id` and `order_id` in every checkout process, then write integration tests in the `tests/` folder to test the register -> add product -> create order workflow.
* **`docs.rs` Keywords:** `tracing::instrument`, `tracing::Span`, `tower::ServiceExt`
* **Completion Criteria:** `cargo test` passes entirely, and JSON logs display complete context for each transaction stage.

---

## Phase 2: Job Queue & Background Worker (Day 7 – Day 10)
*Focus: Tokio runtime, asynchronous task management, inter-thread communication via channels, and graceful shutdown.*

### Day 7: Tokio Runtime, Task Spawning, & MPSC Channels
* **Material:** Differences between Tokio green threads and OS threads, inter-component message passing using Multi-Producer Single-Consumer (`mpsc`), and backpressure on bounded channels.
* **Target:** Create a `cargo new job-worker` project. Build a `POST /jobs` API that receives heavy tasks (e.g., PDF report generation or bulk email sending) and dispatches them to a `tokio::sync::mpsc::channel` queue without making the client wait for completion.
* **`docs.rs` Keywords:** `tokio::spawn`, `tokio::sync::mpsc::channel`, `tokio::sync::mpsc::Sender`
* **Completion Criteria:** The endpoint immediately replies with `202 Accepted` within milliseconds while the worker processes the task in the background.

### Day 8: Worker Pool & Concurrency Limiting (Semaphores)
* **Material:** Limiting parallel workload to prevent CPU/memory exhaustion using `Semaphore` and managing multiple workers.
* **Target:** Run a worker pool that restricts a maximum of 5 heavy jobs running concurrently. If the queue is full, the API returns a `503 Service Unavailable` status.
* **`docs.rs` Keywords:** `tokio::sync::Semaphore`, `tokio::task::JoinSet`
* **Completion Criteria:** Sending 20 jobs simultaneously executes only 5 jobs at a time sequentially.

### Day 9: Persistent Queues, Retry Mechanisms, & Exponential Backoff
* **Material:** Storing job statuses (`Pending`, `Processing`, `Completed`, `Failed`) in PostgreSQL or Redis to prevent data loss upon application crashes, along with gradual retry mechanisms.
* **Target:** If a worker fails to execute a task, reschedule the task with an increasing delay (`2s`, `4s`, `8s`) up to a maximum of 3 attempts.
* **`docs.rs` Keywords:** `tokio::time::sleep`, `std::time::Duration`
* **Completion Criteria:** Simulated failing jobs are automatically retried according to the exponential backoff delay before being permanently marked as failed.

### Day 10: Graceful Shutdown & Signal Handling
* **Material:** Propagating stop signals to all active workers using `broadcast` or `CancellationToken` so ongoing jobs finish before process exit.
* **Crate Setup:** `cargo add tokio-util --features rt`
* **Target:** Trap `SIGINT`/`SIGTERM` signals, stop accepting new HTTP requests, and wait for all workers to finish ongoing tasks (with a maximum timeout limit of 15 seconds).
* **`docs.rs` Keywords:** `tokio::signal::ctrl_c`, `tokio::select!`, `tokio_util::sync::CancellationToken`
* **Completion Criteria:** Pressing `Ctrl+C` while tasks are being processed does not abruptly terminate jobs halfway through.

---

## Phase 3: Real-Time Chat Backend (Day 11 – Day 13)
*Focus: Bidirectional communication (WebSockets), high-speed Shared State, and Pub/Sub.*

### Day 11: WebSocket Handshake & Connection Management
* **Material:** Upgrading HTTP protocols to WebSockets and separating read streams (`SplitStream`) from write streams (`SplitSink`).
* **Crate Setup:** `cargo add axum --features ws` and `cargo add futures-util`
* **Target:** Create a `cargo new chat-server` project. Create a `GET /ws` endpoint that accepts WebSocket connections and echoes back any text message from the client.
* **`docs.rs` Keywords:** `axum::extract::ws::WebSocketUpgrade`, `axum::extract::ws::Message`, `futures_util::StreamExt`
* **Completion Criteria:** Two clients can connect simultaneously using `websocat` without blocking each other.

### Day 12: Chat Rooms with Shared State & Broadcast Channels
* **Material:** Combining `Arc<RwLock<HashMap<RoomId, broadcast::Sender>>>` to distribute messages to all room members in real-time.
* **Target:** Support joining specific rooms via commands (`join <room>`) and broadcast messages to all users in the same room. Clean up room data from memory when empty.
* **`docs.rs` Keywords:** `tokio::sync::broadcast::channel`, `std::sync::RwLock`
* **Completion Criteria:** Messages sent by one user are instantly received by all other users in the same room.

### Day 13: Message History & User Presence
* **Material:** Asynchronously saving incoming messages to the database without slowing down WebSocket transmission, and tracking active online users.
* **Target:** Save every message to PostgreSQL via a background channel and broadcast system notifications when users enter or leave rooms.
* **`docs.rs` Keywords:** `tokio::sync::broadcast::error::RecvError`, `tokio::sync::mpsc::unbounded_channel`
* **Completion Criteria:** Newly joined users can retrieve the last 20 message histories via `GET /rooms/{id}/messages`.

---

## Phase 4: File Storage Service (Day 14 – Day 16)
*Focus: Efficiently processing large binary streams without exhausting RAM.*

### Day 14: Multipart Streaming Uploads
* **Material:** Reading data chunk by chunk from `Multipart` streams and writing them directly to disk asynchronously to prevent hundred-megabyte file uploads from consuming excessive RAM.
* **Crate Setup:** `cargo add axum --features multipart` and `cargo add tokio-util --features io`
* **Target:** Create a `cargo new storage-service` project. Create a `POST /files` endpoint that validates MIME types, computes SHA-256 hashes during streaming, and saves file metadata to PostgreSQL.
* **`docs.rs` Keywords:** `axum::extract::Multipart`, `tokio::fs::File`, `tokio::io::AsyncWriteExt`
* **Completion Criteria:** Uploading a 100 MB file consumes only a small amount of megabytes in RAM.

### Day 15: Streaming Downloads & HTTP Range Requests
* **Material:** Transforming local files into HTTP byte streams and supporting partial downloads (resumable downloads / video seeking) via `Range` headers.
* **Target:** Create a `GET /files/{id}` endpoint that streams files and supports `Range: bytes=start-end` headers with a `206 Partial Content` status.
* **`docs.rs` Keywords:** `tokio_util::io::ReaderStream`, `axum::body::Body::from_stream`, `tokio::io::AsyncSeekExt`
* **Completion Criteria:** Media files can be played and seeked directly from video players or partially downloaded via `curl -r`.

### Day 16: Temporary Signed URLs (Presigned Links)
* **Material:** Generating temporary download links signed using HMAC-SHA256 along with expiry timestamp parameters.
* **Crate Setup:** `cargo add hmac sha2 hex`
* **Target:** Create a `POST /files/{id}/share` endpoint that generates a signed URL valid for 5 minutes, and validate the signature on the `GET /public/{id}` route.
* **`docs.rs` Keywords:** `hmac::Mac`, `sha2::Sha256`
* **Completion Criteria:** URLs can be accessed without login tokens as long as they have not expired, and are automatically rejected (`403`) if time runs out or URL parameters are altered.

---

## Phase 5: API Gateway (Day 17 – Day 20)
*Focus: Combining all concepts into a centralized entry point (Reverse Proxy, Rate Limiting, Circuit Breaker).*

### Day 17: Reverse Proxy & Request Forwarding
* **Material:** Forwarding HTTP methods, URL paths, headers, and streaming bodies from clients to downstream backend services using asynchronous HTTP clients.
* **Crate Setup:** `cargo add reqwest --features stream`
* **Target:** Create a `cargo new api-gateway` project. Configure dynamic routing rules based on path prefixes (e.g., `/api/shop/*` forwarded to the E-Commerce Service, `/api/files/*` to the Storage Service).
* **`docs.rs` Keywords:** `reqwest::Client`, `axum::extract::Request`, `axum::body::Body`
* **Completion Criteria:** Clients only need to contact a single Gateway port to access various different underlying services.

### Day 18: Centralized Auth & Header Injection
* **Material:** Validating JWT tokens once at the Gateway level before requests hit internal services.
* **Target:** Install authentication middleware at the Gateway. If valid, inject internal headers such as `X-User-Id` and `X-User-Role` into requests forwarded to downstream services, and strip those headers if sent directly by external clients (header spoofing prevention).
* **`docs.rs` Keywords:** `axum::middleware::from_fn_with_state`, `axum::http::HeaderMap`
* **Completion Criteria:** Services behind the Gateway receive verified user identities without needing to re-validate JWTs.

### Day 19: Distributed Rate Limiting (Redis Sliding Window / Token Bucket)
* **Material:** Limiting request rates across instances using atomic Lua scripts in Redis to ensure accurate counting under high traffic.
* **Target:** Apply different request quota limits per route or per user (e.g., 60 req/min for authenticated users, 15 req/min for guests) and include `X-RateLimit-Remaining` and `Retry-After` headers.
* **`docs.rs` Keywords:** `redis::Script`, `axum::extract::ConnectInfo`
* **Completion Criteria:** Excess requests are immediately throttled at the Gateway with a `429 Too Many Requests` status before burdening backend services.

### Day 20: Circuit Breaker & Health Aggregation
* **Material:** Preventing cascading failures when a backend service dies using Circuit Breaker patterns (*Closed*, *Open*, *Half-Open*) stored in Shared State.
* **Target:** Track failure rates (timeouts / `5xx` errors) for each upstream service. If it fails 5 consecutive times, open the circuit for 30 seconds so the Gateway immediately replies with `502/503` without waiting for timeouts, then gradually test recovery. Also provide a `GET /gateway/health` endpoint summarizing the status of all services.
* **`docs.rs` Keywords:** `std::sync::atomic::AtomicUsize`, `std::time::Instant`, `tokio::time::timeout`
* **Completion Criteria:** When a backend service is shut down, the Gateway remains responsive and automatically recovers when the service comes back online.

---

## Architecture Guide Without AI
1. **Design Contracts Before Code:** Before writing function implementations, write down the definitions of structs, enums, traits, and function signatures first. Once type signatures are clean, the remaining logic will be much easier to write.
2. **Mind `Send` and `'static` Bounds:** When working with `tokio::spawn` or `axum::State`, the compiler will frequently warn if data types are unsafe to transfer across threads (such as `Rc` or `RefCell`). Use `Arc`, `Mutex`, or `RwLock` instead.
3. **Use `cargo test -- --nocapture`:** When writing integration tests at this level, add the `--nocapture` flag so tracing output and database error logs are clearly visible in the terminal when tests fail.
