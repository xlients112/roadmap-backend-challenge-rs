# 14-Day Rust Backend Challenge (No-AI Edition)

**Project Case Study:** `taskflow-api` (Task & Project Management REST API)  
**Main Rules:**
1. Implement all features in **the same repository** step by step from Day 1 to Day 14.
2. **AI is strictly forbidden** (ChatGPT, Copilot, Claude, etc.) for writing or fixing code.
3. Use `cargo add` as needed daily, official documentation (`docs.rs`), local documentation (`cargo doc --open`), and the `examples/` folder in the corresponding GitHub crate.

---

## Prerequisites Before Day 1

* **Rust Toolchain:** `rustup`, `rustc`, `cargo`
* **Container Runtime:** Docker & Docker Compose (for PostgreSQL, Redis, & Kafka)
* **Database CLI:** `cargo install sqlx-cli --no-default-features --features postgres`
* **API Testing Tool:** `curl`, HTTPie, Bruno, or Postman

### API & Database Specification Targets
* **`users` Table:** `id (UUID PK)`, `email (VARCHAR UNIQUE)`, `password_hash (TEXT)`, `created_at (TIMESTAMPTZ)`
* **`tasks` Table:** `id (UUID PK)`, `user_id (UUID FK)`, `title (VARCHAR)`, `description (TEXT)`, `status (VARCHAR)`, `created_at (TIMESTAMPTZ)`
* **Endpoints:** `GET /health`, `POST /echo`, `POST /auth/register`, `POST /auth/login`, along with CRUD for `/tasks` and `/tasks/{id}`.

---

## Week 1: HTTP Foundations, Architecture, & Database

### Day 1: HTTP Server Initialization & Basic Routing
* **Target:** Create a new project (`cargo new taskflow-api`), run a basic asynchronous server, create `GET /health` (`200 OK`) and `POST /echo` (accept & return JSON).
* **Crate Setup:** `cargo add axum tokio --features tokio/full serde --features serde/derive serde_json`
* **Reference Docs:**
  * Open `docs.rs` -> search for crate `axum` (*Routing* & *Handlers*), `axum::extract::Json`, `serde::Deserialize`, `tokio::main`
* **Completion Criteria:** A `POST /echo` request with valid JSON returns the exact same JSON (`200 OK`).

### Day 2: Modularity & Centralized Error Handling
* **Target:** Split code into folders (`routes/`, `handlers/`, `models/`, `error.rs`). Create an `enum AppError` that implements `IntoResponse` so errors consistently return JSON.
* **Crate Setup:** `cargo add thiserror`
* **Reference Docs:**
  * Search on `docs.rs`: `axum::error_handling`, `axum::response::IntoResponse`, `thiserror::Error`
* **Completion Criteria:** No `.unwrap()` inside handlers; errors return structured JSON (e.g., `{"error": "..."}`).

### Day 3: Environment Configuration & Structured Logging
* **Target:** Read configuration from `.env` (port, database URL, JWT secret) into a `struct Config`, and set up structured logging.
* **Crate Setup:** `cargo add dotenvy tracing tracing-subscriber --features tracing-subscriber/env-filter`
* **Reference Docs:**
  * Search on `docs.rs`: `dotenvy::dotenv`, `std::env::var`, `tracing::info`, `tracing_subscriber::fmt`
* **Completion Criteria:** The application fails to start with a clear message if any mandatory `.env` variable is missing, and logs appear neatly in the terminal.

### Day 4: PostgreSQL Connection & Database Migration
* **Target:** Run PostgreSQL, create `users` and `tasks` table schemas via SQL migrations (`sqlx migrate`), and create a `PgPool` upon startup.
* **Crate Setup:** `cargo add sqlx --features postgres,runtime-tokio,uuid,chrono uuid --features v4,serde chrono --features serde`
* **Reference Docs:**
  * Search on `docs.rs`: `sqlx::postgres::PgPoolOptions`, `sqlx::migrate`
  * GitHub Repo `launchbadge/sqlx` -> `sqlx-cli` folder
* **Completion Criteria:** The `users` and `tasks` tables are created in PostgreSQL and the `PgPool` connection succeeds on `cargo run`.

### Day 5: State Sharing & Create / Read Operations (CRUD Part 1)
* **Target:** Inject `PgPool` into the router via `State`, then build `POST /tasks` and `GET /tasks` (supporting query parameter filtering like `?status=done`).
* **Reference Docs:**
  * Search on `docs.rs`: `axum::extract::State`, `axum::extract::Query`, `sqlx::query_as`
* **Completion Criteria:** Task data is permanently stored in PostgreSQL and can be filtered via URL query strings.

### Day 6: Update, Delete, & Input Validation
* **Target:** Complete `GET /tasks/{id}`, `PATCH /tasks/{id}`, and `DELETE /tasks/{id}`. Add input payload validation (e.g., title must be at least 3 characters long).
* **Crate Setup:** `cargo add validator --features derive`
* **Reference Docs:**
  * Search on `docs.rs`: `axum::extract::Path`, `validator::Validate`
* **Completion Criteria:** Missing ID returns `404 Not Found`; invalid input returns `400`/`422`.

### Day 7: Integration Testing & Graceful Shutdown
* **Target:** Create integration tests in the `tests/` folder testing the full HTTP flow against a test database, and add graceful shutdown on `Ctrl+C`.
* **Crate Setup:** `cargo add --dev tower --features util`
* **Reference Docs:**
  * GitHub Repo `tokio-rs/axum` -> `examples/testing` and `examples/graceful-shutdown` folders
  * Search on `docs.rs`: `tower::ServiceExt` (`oneshot`)
* **Completion Criteria:** The `cargo test` command passes cleanly without manually starting a server in another terminal.

---

## Week 2: Middleware, Security, Redis, & Deployment

### Day 8: Custom Middleware & Request Tracing
* **Target:** Build custom middleware that inserts a unique `X-Request-ID` header into every request and records each request's execution duration in milliseconds.
* **Crate Setup:** `cargo add tower-http --features trace,request-id`
* **Reference Docs:**
  * Search on `docs.rs`: `axum::middleware`, `axum::middleware::from_fn`, `tower_http::trace::TraceLayer`
* **Completion Criteria:** Every HTTP response has an `X-Request-ID` header and terminal logs display processing duration in `ms`.

### Day 9: User Registration & Password Hashing
* **Target:** Build the `POST /auth/register` endpoint to save a new user to the database with a securely hashed password.
* **Crate Setup:** `cargo add argon2`
* **Reference Docs:**
  * Search on `docs.rs`: `argon2::Argon2`, `argon2::password_hash::PasswordHasher`, `SaltString`
* **Completion Criteria:** The `password_hash` column is stored in Argon2 hash format, and duplicate emails return `409 Conflict`.

### Day 10: Login & JWT Authentication (Custom Extractor)
* **Target:** Build the `POST /auth/login` endpoint to issue JWT tokens, and create a custom extractor (`AuthUser`) to protect all `/tasks` routes so each user can only manage their own tasks.
* **Crate Setup:** `cargo add jsonwebtoken`
* **Reference Docs:**
  * Search on `docs.rs`: `jsonwebtoken::encode`, `jsonwebtoken::decode`, `axum::extract::FromRequestParts`
  * GitHub Repo `tokio-rs/axum` -> `examples/jwt` folder
* **Completion Criteria:** Accessing `/tasks` without the `Authorization: Bearer <token>` header is rejected with status `401 Unauthorized`.

### Day 11: Caching with Redis
* **Target:** Connect the application to Redis, cache the results of `GET /tasks/{id}` with a TTL of 60 seconds, and handle cache invalidation when tasks are updated or deleted.
* **Crate Setup:** `cargo add redis --features tokio-comp,connection-manager`
* **Reference Docs:**
  * Search on `docs.rs`: `redis::aio::ConnectionManager`, `redis::AsyncCommands` (`get`, `set_ex`, `del`)
* **Completion Criteria:** A second request to `GET /tasks/{id}` within 60 seconds fetches data from Redis without querying PostgreSQL.

### Day 12: Rate Limiting with Redis
* **Target:** Build a Redis-based rate limiter middleware (e.g., maximum 20 requests/minute per IP or User) to protect endpoints from spam.
* **Reference Docs:**
  * Redis Documentation (`redis.io/docs`): `INCR` and `EXPIRE` commands (*Fixed Window Counter* pattern)
  * Search on `docs.rs`: `axum::extract::ConnectInfo`
* **Completion Criteria:** The 21st request within a single minute is blocked with status `429 Too Many Requests`.

### Day 13: Background Worker & Message Queue (Channel / Kafka)
* **Target:** Send log/notification events asynchronously when a new task is created without blocking the HTTP response. Choose between an internal worker (`tokio::sync::mpsc`) or direct integration with Apache Kafka (`rdkafka`).
* **Crate Setup:** *(Optional if using Kafka)* `cargo add rdkafka`
* **Reference Docs:**
  * Search on `docs.rs`: `tokio::sync::mpsc::channel`, `tokio::spawn`
  * If using Kafka, search on `docs.rs`: `rdkafka::producer::FutureProducer`, `rdkafka::consumer::StreamConsumer`
  * GitHub Repo `fede1024/rust-rdkafka` -> `examples` folder
* **Completion Criteria:** The `POST /tasks` endpoint responds immediately to the client while a background worker processes the event separately.

### Day 14: Containerization (Multi-Stage Docker Build)
* **Target:** Package the Rust application into a `Dockerfile` using multi-stage builds to keep the image size small, then run all services (App + Postgres + Redis) using `docker-compose.yml`.
* **Reference Docs:**
  * Docker Documentation (`https://docker.com`): topic `Multi-stage builds`
  * GitHub Repo `launchbadge/sqlx`: topic `SQLX_OFFLINE` (`cargo sqlx prepare`) for compiling without an active database connection during Docker builds
* **Completion Criteria:** A single command `docker compose up --build` successfully runs the API, PostgreSQL, and Redis concurrently.

---

## Survival Tips Without AI
1. **Use offline local documentation:** Run `cargo doc --open` in the terminal to open documentation for the exact crate version installed in your `Cargo.toml`.
2. **Don't panic when seeing compiler errors:** Read `rustc` messages from top to bottom; Rust almost always tells you which line has the issue along with a suggestion to fix it.
3. **Peek into the `examples/` folder:** Almost all official Rust crate repositories on GitHub have an `examples/` folder ready to be run with `cargo run --example <example_name>`.
