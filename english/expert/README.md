# 24-Day Rust Backend Challenge
## Level 03 — Expert (Production System)

---

**Main Theme:** *Learn to Scale* — Reliability, Advanced Concurrency, & Performance Optimization  
**Final Target:** Able to design, measure, optimize, and explain architectural trade-offs of high-performance distributed systems in a production environment.

**Challenge Rules:**
1. Prohibited from using AI to write, architect, or fix code.
2. All exploration must refer to `docs.rs`, reference books such as *The Rustonomicon*, *Asynchronous Programming in Rust*, and the source code of related crates.
3. Every system must have its performance measured (p99 latency, throughput, memory allocation) before and after optimization.

---

## Prerequisites
* **Benchmarking & Profiling Tools:** `cargo install flamegraph`, `wrk` or `oha` (for HTTP load testing), and `valgrind` or `heaptrack` (optional, for memory allocation analysis).
* **Mandatory Skills:** Deep understanding of Tokio task spawning, `Arc`, `RwLock`, and fundamental networking protocols (TCP/HTTP).

---

## Phase 1: Mini Message Broker (Day 1 – Day 4)
*Focus: Custom Protocol Implementation, Zero-Copy Parsing, Pinning, and Backpressure.*

### Day 1: Custom Binary Protocol Design & Zero-Copy Framing
* **Material:** Binary message formats (length-prefixed frames), avoiding reallocations using `Bytes` and `BytesMut`, and implementing `Encoder` and `Decoder`.
* **Crate Setup:** `cargo add tokio --features full` and `cargo add tokio-util --features codec` and `cargo add bytes`
* **Target:** Create a `cargo new mini-broker` project. Design a simple binary protocol over TCP supporting commands `PUBLISH <topic> <payload>`, `SUBSCRIBE <topic>`, and `ACK <msg_id>` without excessive payload buffer copying (*zero-copy*).
* **`docs.rs` Keywords:** `bytes::Bytes`, `bytes::BytesMut`, `tokio_util::codec::Decoder`, `tokio_util::codec::Framed`
* **Completion Criteria:** The TCP server can parse thousands of sequential or fragmented message frames (*partial TCP packets*) without data corruption.

### Day 2: Pinning, Future Internals, & Custom Stream
* **Material:** Understanding `Pin<&mut Self>`, `Unpin`, `Context`, `Waker` mechanics, and building manual async types via `poll_next` / `poll`.
* **Crate Setup:** `cargo add pin-project-lite`
* **Target:** Implement custom `Stream` and `Sink` for subscriber queues so message delivery runs lazily according to client socket readiness.
* **`docs.rs` Keywords:** `std::pin::Pin`, `std::task::Poll`, `std::task::Waker`, `futures_core::Stream`
* **Completion Criteria:** Slow clients do not block message delivery to other fast clients on the same topic.

### Day 3: Backpressure, Flow Control, & Ring Buffer
* **Material:** Slow consumer handling strategies (*drop oldest*, *block producer*, or *disconnect*), and bounded ring buffer usage.
* **Target:** Apply per-topic queue capacity limits and credit-based flow control mechanisms (clients send signals indicating the buffer capacity they can accept).
* **`docs.rs` Keywords:** `tokio::sync::Semaphore`, `std::collections::VecDeque`
* **Completion Criteria:** Flooding the broker with 100,000 messages per second with slow consumers does not cause RAM usage to spike uncontrollably (*OOM*).

### Day 4: Write-Ahead Log (WAL) & At-Least-Once Delivery
* **Material:** Crash resilience using disk append-only logs, periodic `fsync`, and unacknowledged message tracking.
* **Target:** Store critical messages in binary log files before sending an `ACK` to the publisher. If a subscriber drops before sending an `ACK`, redeliver the message when it reconnects.
* **`docs.rs` Keywords:** `tokio::fs::OpenOptions`, `tokio::io::AsyncWriteExt`
* **Completion Criteria:** Forcefully killing the broker process (`kill -9`) and restarting it successfully recovers unprocessed messages.

---

## Phase 2: Distributed Cache (Day 5 – Day 8)
*Focus: Lock-Free / Low-Lock Concurrency, Sharding, and Node Distribution.*

### Day 5: Sharded Storage & Low-Lock Concurrency
* **Material:** Reducing lock contention by splitting storage into independent shards, using `parking_lot` or lock-free concurrent maps without global locks, and atomic operations.
* **Crate Setup:** `cargo add dashmap parking_lot`
* **Target:** Create a `cargo new dist-cache` project. Build a concurrent in-memory storage engine with automatic eviction policies (*LRU/LFU eviction*) and background TTL cleanup without stopping the entire server (*stop-the-world*).
* **`docs.rs` Keywords:** `dashmap::DashMap`, `std::sync::atomic::AtomicU64`, `std::sync::atomic::Ordering`
* **Completion Criteria:** Parallel read/write operations from 32 threads simultaneously run without throughput degradation due to mutex queues.

### Day 6: Consistent Hashing & Cluster Topology
* **Material:** Even key distribution across multiple nodes using a Consistent Hashing Ring and Virtual Nodes to minimize data movement when nodes join or leave.
* **Target:** Implement a hash ring module that maps every key to its owning node and supports data replication to the next $N$ nodes.
* **`docs.rs` Keywords:** `std::collections::BTreeMap`, `std::hash::Hasher`
* **Completion Criteria:** Adding 1 new node to a 4-node cluster moves only about 20–25% of the total existing keys.

### Day 7: Node-to-Node Gossip Protocol & Failure Detection
* **Material:** Decentralized node-to-node communication to detect dead nodes (*heartbeat* / *SWIM-style gossip*) without a single point of failure.
* **Target:** Run 3 `dist-cache` instances on different ports exchanging health statuses via UDP/TCP and automatically evicting unresponsive nodes from the hash ring.
* **`docs.rs` Keywords:** `tokio::net::UdpSocket`, `tokio::time::interval`
* **Completion Criteria:** Terminating one instance automatically causes client requests to be redirected to replica nodes within seconds.

### Day 8: Profiling & Memory Optimization
* **Material:** Sub-millisecond latency measurement, CPU bottleneck identification via flamegraphs, and reducing heap allocations on hot paths.
* **Crate Setup:** `cargo add --dev criterion`
* **Target:** Create micro-benchmarks using `criterion` for `GET`/`SET` operations, then optimize key/value data structures (e.g., using `CompactString` or *arena/slab allocation*).
* **`docs.rs` Keywords:** `criterion::Criterion`, `criterion::black_box`
* **Completion Criteria:** Benchmark comparison reports before and after optimization are available with measurable memory allocation reductions.

---

## Phase 3: Distributed Job Processing System (Day 9 – Day 12)
*Focus: Fault Tolerance, Distributed Locking, Idempotency, and Graceful Shutdown.*

### Day 9: Distributed Leasing & Visibility Timeout
* **Material:** Visibility timeout patterns (jobs picked up by workers are hidden temporarily and automatically reappear if the worker dies before completion) and fencing tokens.
* **Crate Setup:** `cargo add sqlx --features postgres,runtime-tokio,uuid,chrono` and `cargo add redis --features tokio-comp,script`
* **Target:** Create a `cargo new dist-jobs` project. Design separate coordinators and workers that acquire tasks atomically using Redis Lua scripts or `FOR UPDATE SKIP LOCKED` in PostgreSQL.
* **`docs.rs` Keywords:** `redis::Script`, `tokio::task::JoinSet`
* **Completion Criteria:** Running 5 worker processes in parallel never executes the same job twice simultaneously.

### Day 10: Heartbeat Worker, Idempotency, & Dead Letter Queue (DLQ)
* **Material:** Task lease renewal for long-running jobs, idempotency keys for safe re-execution, and isolating poison pills to a DLQ.
* **Target:** Add a lease renewal mechanism every 5 seconds while workers are busy, and move tasks that fail after max attempts to a DLQ table/queue along with their error traces.
* **`docs.rs` Keywords:** `tokio::select!`, `tokio::time::MissedTickBehavior`
* **Completion Criteria:** Tasks that consistently panic are isolated to the DLQ without preventing workers from processing other valid tasks.

### Day 11: Advanced Async Runtime & CPU-Bound Offloading
* **Material:** Separating I/O-bound runtimes and CPU-bound thread pools to prevent heavy computation from blocking the Tokio network reactor (*executor starvation*).
* **Crate Setup:** `cargo add rayon`
* **Target:** Build two separate Tokio runtimes (one dedicated to API/networking, one to task execution) and a bridging communication channel using `tokio::sync::oneshot` for heavy compute tasks in `rayon`.
* **`docs.rs` Keywords:** `tokio::runtime::Builder`, `tokio::task::spawn_blocking`, `tokio::sync::oneshot::channel`
* **Completion Criteria:** Health check endpoint latency remains below 5 ms even when all workers are processing 100% CPU compression/encryption tasks.

### Day 12: Multi-Stage Graceful Shutdown & Draining
* **Material:** Safe distributed system shutdown sequences (*stop polling* -> *drain active tasks* -> *flush telemetry* -> *close DB pool*).
* **Crate Setup:** `cargo add tokio-util --features rt`
* **Target:** Implement a multi-stage shutdown coordinator that stops accepting new tasks, waits for active tasks to complete, or releases leases back to the queue upon timeout.
* **`docs.rs` Keywords:** `tokio_util::sync::CancellationToken`, `tokio_util::task::TaskTracker`
* **Completion Criteria:** Performing rolling restarts across all workers under full load drops zero jobs.

---

## Phase 4: High-Performance Reverse Proxy (Day 13 – Day 18)
*Focus: Low-level HTTP/TLS (Hyper & Rustls), Zero-Copy Streaming, Load Balancing, & Security Hardening.*

### Day 13: Low-Level HTTP Server & Client with Hyper
* **Material:** Working directly on HTTP/1.1 & HTTP/2 protocol layers using `hyper` (without high-level framework abstractions) for total control over connections and body streaming.
* **Crate Setup:** `cargo add hyper --features full` and `cargo add hyper-util --features full` and `cargo add http-body-util`
* **Target:** Create a `cargo new turbo-proxy` project. Build a reverse proxy that streams incoming requests to upstream services without loading entire bodies into RAM.
* **`docs.rs` Keywords:** `hyper::service::service_fn`, `hyper::body::Incoming`, `hyper_util::client::legacy::Client`
* **Completion Criteria:** The proxy can stream gigabyte-sized uploads and downloads with low and constant memory footprints.

### Day 14: Connection Pooling & Load Balancing Algorithms
* **Material:** Reusing TCP/HTTP connections to upstreams (*keep-alive pooling*) and load balancing algorithms (*Round-Robin*, *Least Connections*, and *Power of Two Choices / P2C*).
* **Target:** Implement a load balancer that distributes traffic across multiple upstream servers using Least Connections or P2C algorithms based on active request counts per node atomically.
* **`docs.rs` Keywords:** `std::sync::atomic::AtomicUsize`, `std::sync::Arc`
* **Completion Criteria:** Slow upstream servers automatically receive less new traffic compared to idle nodes.

### Day 15: TLS Termination with Rustls & Dynamic Certificate Reload
* **Material:** Terminating HTTPS connections at the proxy using memory-safe TLS (`rustls`) and updating TLS certificates without restarting servers (*hot-reload* for SNI/certificate rotation).
* **Crate Setup:** `cargo add tokio-rustls rustls-pemfile`
* **Target:** Configure the proxy to accept HTTPS connections (TLS 1.3) and forward them as internal HTTP to upstreams, complete with a dynamic certificate resolver.
* **`docs.rs` Keywords:** `tokio_rustls::TlsAcceptor`, `rustls::server::ResolvesServerCert`
* **Completion Criteria:** Replacing certificate files on disk immediately applies to new TLS connections without breaking active ones.

### Day 16: Active Health Checks, Outlier Detection, & Retry Budgets
* **Material:** Periodic upstream health checks, passive health checks (evicting nodes frequently returning `5xx` errors), and retry budget limits to prevent retry storms during system overload.
* **Target:** Add background health checkers and idempotent retry mechanisms (`GET`/`HEAD`) that automatically halt retries if the retry ratio exceeds 20% of total traffic.
* **`docs.rs` Keywords:** `tokio::time::timeout`, `tokio::sync::watch`
* **Completion Criteria:** Terminating an upstream node does not cause client request failures as long as healthy nodes remain available.

### Day 17: Security Hardening (HTTP Smuggling, Slowloris, & Header Sanitization)
* **Material:** Production vulnerability mitigation: Slowloris attacks (header read timeout & body timeout enforcement), HTTP Request Smuggling prevention, header/payload size limits, and hazardous header sanitization.
* **Target:** Implement a maximum 5-second header read timeout, dynamic per-route body limits, header stripping, and standard security headers (`Strict-Transport-Security`, `X-Content-Type-Options`).
* **`docs.rs` Keywords:** `http_body_util::Limited`, `hyper::server::conn::http1::Builder`
* **Completion Criteria:** Slow client connection attack simulations are automatically terminated by the proxy without exhausting active connection slots.

### Day 18: Load Testing & Tail Latency (p95 / p99) Tuning
* **Material:** High-load stress testing, tail latency analysis (p95 & p99), and OS socket parameter tuning (`TCP_NODELAY`, `SO_REUSEPORT`, backlog sizes).
* **Crate Setup:** `cargo add socket2`
* **Target:** Run load tests using `oha` or `wrk` with 500–1,000 concurrent connections, identify performance bottlenecks, and apply `TCP_NODELAY` optimizations alongside buffer size tuning.
* **`docs.rs` Keywords:** `socket2::Socket`, `tokio::net::TcpListener`
* **Completion Criteria:** Throughput metrics (req/sec) and p50, p95, p99 latencies before and after optimization are documented.

---

## Phase 5: Multi-Tenant SaaS Backend (Day 19 – Day 24)
*Focus: Production-Grade Data Isolation, Per-Tenant Rate Limiting, Distributed Tracing, & Architectural Trade-offs.*

### Day 19: Multi-Tenancy Architecture & Data Isolation (Row-Level Security)
* **Material:** Comparing data isolation strategies (*Shared Schema + RLS*, *Schema per Tenant*, *Database per Tenant*) and implementing application-controlled PostgreSQL Row-Level Security (RLS).
* **Crate Setup:** `cargo add axum sqlx --features postgres,runtime-tokio,uuid,chrono`
* **Target:** Create a `cargo new saas-core` project. Design middleware/extractors that read `TenantId` (from subdomains or headers/JWT) and set PostgreSQL session contexts (`SET LOCAL app.current_tenant = ...`) on every transaction so tenants cannot possibly see other tenants' data.
* **`docs.rs` Keywords:** `sqlx::Transaction`, `axum::extract::FromRequestParts`
* **Completion Criteria:** `SELECT * FROM projects` queries without manual `WHERE` clauses still return only data belonging to the currently active tenant.

### Day 20: Per-Tenant Dynamic Rate Limiting & Quota Enforcement
* **Material:** Enforcing API usage quotas based on subscription tiers (*Free*, *Pro*, *Enterprise*) stored in cache and dynamically updated without restarts.
* **Crate Setup:** `cargo add redis --features tokio-comp,script`
* **Target:** Build a Token Bucket-based rate limiter fetching tenant quota configurations from Redis/local cache with instant invalidation when tenants upgrade tiers.
* **`docs.rs` Keywords:** `redis::Script`, `dashmap::DashMap`
* **Completion Criteria:** Two different tenants receive distinct rate limits matching their respective subscription tiers.

### Day 21: Noisy Neighbor Mitigation & Fair Scheduling
* **Material:** Preventing single tenants sending massive traffic or executing heavy reports from crippling other tenants' performance (*noisy neighbor problem*).
* **Target:** Implement per-tenant concurrency semaphores and weighted fair queuing for background task processing so low-traffic tenants are served quickly without getting stuck behind large tenant queues.
* **`docs.rs` Keywords:** `tokio::sync::Semaphore`, `tokio::sync::OwnedSemaphorePermit`
* **Completion Criteria:** When Tenant A dispatches 10,000 tasks simultaneously, requests from Tenant B continue processing within milliseconds.

### Day 22: End-to-End Distributed Tracing & OpenTelemetry
* **Material:** Trace context propagation (*W3C Trace Context*) across services (Reverse Proxy -> SaaS Backend -> Job Worker) and exporting metrics to Prometheus/OpenTelemetry.
* **Crate Setup:** `cargo add opentelemetry opentelemetry_sdk tracing-opentelemetry`
* **Target:** Integrate OpenTelemetry so a single HTTP request triggering background jobs and cross-service calls appears within a single cohesive trace tree with `tenant.id` attributes.
* **`docs.rs` Keywords:** `tracing_opentelemetry::OpenTelemetryLayer`, `opentelemetry::global`
* **Completion Criteria:** The entire request journey from the proxy gateway to worker execution connects under a single `trace_id`.

### Day 23: Fault Injection & Chaos Testing
* **Material:** Controlled testing of system resilience against real failures (*network latency spikes*, *database connection drops*, *Redis timeouts*).
* **Target:** Build a fault injection module (enabled only via test configuration) that injects random latency and partial failures into databases/caches, then verify if circuit breakers, timeouts, and graceful degradation function as designed.
* **`docs.rs` Keywords:** `tokio::time::sleep`, `rand::Rng`
* **Completion Criteria:** When Redis is shut down or artificially delayed by 5 seconds, the SaaS Backend continues serving core routes in a degraded mode without hanging.

### Day 24: Architecture Decision Records (ADR) & Production Readiness Review
* **Material:** The ability to formulate and explain technical reasoning behind every architectural decision alongside its trade-offs (consistency vs availability, latency vs throughput, operational complexity vs performance).
* **Target:** Write an `ARCHITECTURE.md` document in the project repository containing:
  1. An end-to-end system flow diagram from Proxy to Worker & Database.
  2. At least 4 Architecture Decision Records (ADRs) explaining your chosen trade-offs (e.g., choosing *Shared Schema + RLS* over *Database per Tenant*, using bounded channels & specific backpressure strategies, and reverse proxy security vs performance compromises).
  3. A benchmark and load test results summary alongside production capacity plans.
* **Completion Criteria:** The `ARCHITECTURE.md` document is complete, objective, and capable of explaining system bottlenecks if traffic scales 10x.

---

## Production Engineering Guide Without AI
1. **Never Optimize Without Measuring:** Optimization without profiling often ruins code readability with no real impact. Always start with baseline benchmarks, identify hot paths via flamegraphs, and re-measure after changes.
2. **Beware of .await Inside MutexGuards:** Holding synchronous locks (`std::sync::Mutex` or `parking_lot::Mutex`) across `.await` points can cause deadlocks on Tokio executor threads. Always limit lock scopes within `{ ... }` blocks before performing async operations.
3. **Understand Cancellation Safety Bounds:** Inside `tokio::select!` blocks, not all futures are safe to cancel midway (e.g., reading partial frames from sockets). Ensure branches used inside `select!` are cancel-safe or explicitly persist their read state.
