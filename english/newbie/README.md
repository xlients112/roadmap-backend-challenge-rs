# 16-Day Rust Backend Challenge
## Level 1 — Newbie (Zero-to-Hero Edition)

**Final Target:** Able to build a REST API from scratch with Rust, connect it to a relational database, and understand the HTTP request lifecycle.

**Ground Rules:**
1. Prohibited from using generative AI to write or fix code.
2. Use search on `docs.rs`, local documentation via `cargo doc --open`, and code examples in the official GitHub of each library.
3. Do not rush through days one to six because this part is the most critical foundation to avoid getting lost when entering network code.

---

## Preparation Before Day 1 (Day 0)
* **Installation:** Install `rustup`, `rustc`, and `cargo` from the official Rust website.
* **Warm-up Exercises:** Complete the first 25 exercises of the community project **Rustlings** (topics: variables, functions, `if`, `vec`, and *move semantics*) to get used to reading `rustc` error messages.
* **Supporting Tools:** Prepare PostgreSQL (local or Docker), migration CLI (`cargo install sqlx-cli --no-default-features --features postgres`), and API testing tools (`curl` or HTTPie).

---

## Phase 1: CLI-Based Task Manager (Day 1 – Day 6)
*Focus: Training Rust memory logic muscles, data ownership, and program structure before learning networking.*

### Day 1: Basic Syntax & Data Ownership
* **Material:** `let` & `mut` variables, basic data types, and *ownership* rules (transfer of value ownership).
* **Target:** Create a `cargo new cli-tasks` project. Write a function to create a task title string and move it into a task list vector.
* **`docs.rs` Keywords:** `std::vec::Vec`, `std::string::String`
* **Completion Criteria:** The program compiles successfully and prints the list of task titles to the screen.

### Day 2: Reference Borrowing & Structs
* **Material:** Immutable references (`&T`), mutable references (`&mut T`), custom type creation using `struct`, and `impl` blocks.
* **Target:** Create a `struct Task` with fields `id`, `title`, and `completed`. Create a function that borrows the task list to display its contents without transferring data ownership.
* **`docs.rs` Keywords:** `std::fmt::Display`
* **Completion Criteria:** No *value borrowed here after move* errors when calling the function repeatedly.

### Day 3: Enums & Pattern Matching
* **Material:** Creating `enums` (e.g., `Priority` or `Command`) and pattern matching with `match` and `if let`.
* **Target:** Handle command-line arguments (`add`, `list`, `done`, `delete`) using `enum` and `match`.
* **`docs.rs` Keywords:** `std::env::args`, `std::option::Option`
* **Completion Criteria:** The application responds to different commands according to the terminal arguments typed by the user.

### Day 4: Error Handling Without Panic
* **Material:** The difference between `Option<T>` and `Result<T, E>`, and using the propagation operator `?` to pass errors up to the caller.
* **Target:** Replace all `.unwrap()` calls when reading arguments or parsing ID numbers with safe `Result` handling.
* **`docs.rs` Keywords:** `std::result::Result`, `std::num::ParseIntError`
* **Completion Criteria:** Entering letters for an ID or passing empty arguments displays a polite error message instead of crashing.

### Day 5: Module Separation & Trait Introduction
* **Material:** Organizing file structure with `mod`, `pub`, `use`, and creating simple `traits` and *generics*.
* **Target:** Split the code into `models.rs`, `storage.rs`, and `error.rs`. Create a `TaskStore` trait for data save and load contracts.
* **`docs.rs` Keywords:** `std::error::Error`
* **Completion Criteria:** The `main.rs` file is clean and solely responsible for managing the main application flow.

### Day 6: Saving Data to a JSON File (Serde)
* **Material:** Serialization and deserialization of Rust data structures to JSON text format.
* **Crate Setup:** `cargo add serde --features derive` and `cargo add serde_json`
* **Target:** Implement task list persistence to a local `tasks.json` file whenever data changes.
* **`docs.rs` Keywords:** `serde::Serialize`, `serde::Deserialize`, `serde_json::from_str`, `serde_json::to_string_pretty`, `std::fs`
* **Completion Criteria:** Task data persists after the program is closed and restarted.

---

## Phase 2: Simple URL Shortener (Day 7 – Day 9)
*Focus: Getting introduced to asynchronous programming, HTTP routing, and sharing memory across requests.*

### Day 7: First Asynchronous HTTP Server
* **Material:** The `async`/`await` concepts, Tokio runtime, and creating basic HTTP routes.
* **Crate Setup:** `cargo add axum tokio --features tokio/full`
* **Target:** Create a `cargo new url-shortener` project. Create a `GET /health` route that responds with a `200 OK` status.
* **`docs.rs` Keywords:** `tokio::main`, `axum::Router`, `axum::routing::get`
* **Completion Criteria:** The server is active and responds to requests from the terminal or browser.

### Day 8: Shared State & Short Code Generation
* **Material:** Safely sharing data across all handlers across threads using `Arc` and `RwLock`.
* **Crate Setup:** `cargo add serde --features derive` and `cargo add rand`
* **Target:** Create a `POST /shorten` endpoint that accepts a long URL JSON payload, generates a 6-letter random code, and stores it in an in-memory `HashMap`.
* **`docs.rs` Keywords:** `axum::extract::State`, `axum::extract::Json`, `std::sync::Arc`, `tokio::sync::RwLock`
* **Completion Criteria:** Sending a URL payload returns a JSON containing a unique short code.

### Day 9: URL Redirects
* **Material:** Extracting variables from URL paths and generating HTTP redirect responses.
* **Target:** Create a `GET /{code}` route that looks up the code in the `HashMap`. If found, redirect to the original URL; otherwise, return a `404 Not Found` status.
* **`docs.rs` Keywords:** `axum::extract::Path`, `axum::response::Redirect`, `axum::http::StatusCode`
* **Completion Criteria:** Opening a short link in the browser automatically forwards the user to the destination address.

---

## Phase 3: Todo Service REST API with Database (Day 10 – Day 13)
*Focus: Permanent relational database connection and complete CRUD operations.*

### Day 10: PostgreSQL Connection & Table Migration
* **Material:** `.env` configuration, connection pools, and creating table schemas via SQL migration files.
* **Crate Setup:** `cargo add sqlx --features postgres,runtime-tokio,uuid,chrono` and `cargo add dotenvy uuid --features v4,serde chrono --features serde`
* **Target:** Create a `cargo new todo-api` project. Create a `todos` table migration (`id`, `title`, `completed`, `created_at`) and initialize a `PgPool`.
* **`docs.rs` Keywords:** `sqlx::postgres::PgPoolOptions`, `dotenvy::dotenv`
* **Completion Criteria:** The table is created in the database and the application successfully establishes a connection pool upon startup.

### Day 11: Database Create & Read Operations
* **Material:** Executing asynchronous SQL queries and mapping table rows to structs.
* **Target:** Create a `POST /todos` endpoint to add a new task and a `GET /todos` endpoint to retrieve all data.
* **`docs.rs` Keywords:** `sqlx::query_as`, `sqlx::FromRow`
* **Completion Criteria:** Data sent via the API is permanently stored in PostgreSQL.

### Day 12: Update, Delete, & Filter Query Operations
* **Material:** Reading optional URL query parameters and updating database rows.
* **Target:** Implement `GET /todos/{id}`, `PATCH /todos/{id}`, and `DELETE /todos/{id}`, along with the `GET /todos?completed=true` filter.
* **`docs.rs` Keywords:** `axum::extract::Query`, `axum::extract::Path`
* **Completion Criteria:** All update and delete operations execute accurately and return `404` if the ID is not found.

### Day 13: Centralized HTTP Error Mapping
* **Material:** Converting database or validation errors into uniform JSON responses.
* **Target:** Create an `AppError` enum implementing `IntoResponse` so handlers can cleanly use the `?` operator.
* **`docs.rs` Keywords:** `axum::response::IntoResponse`
* **Completion Criteria:** Internal errors or empty data result in clean JSON messages with appropriate HTTP status codes.

---

## Phase 4: Simple Authentication API (Day 14 – Day 16)
*Focus: Password security, session token issuance, and route protection.*

### Day 14: User Registration & Password Hashing
* **Material:** Securing passwords with a one-way hashing algorithm before storing them in the database.
* **Crate Setup:** `cargo add argon2`
* **Target:** Create a `users` table (`id`, `email`, `password_hash`) and a `POST /auth/register` endpoint. Reject registration if the email is already in use.
* **`docs.rs` Keywords:** `argon2::Argon2`, `argon2::password_hash::PasswordHasher`, `argon2::password_hash::SaltString`
* **Completion Criteria:** The password column in the database contains an Argon2 random hash, and duplicate emails return a `409 Conflict`.

### Day 15: Login & JWT Token Generation
* **Material:** Verifying password hashes and generating JWT authentication tokens.
* **Crate Setup:** `cargo add jsonwebtoken`
* **Target:** Create a `POST /auth/login` endpoint to match credentials and return a JWT token if valid.
* **`docs.rs` Keywords:** `argon2::password_hash::PasswordVerifier`, `jsonwebtoken::encode`, `jsonwebtoken::EncodingKey`
* **Completion Criteria:** A valid login yields a token string; an incorrect password returns `401 Unauthorized`.

### Day 16: Endpoint Protection with Custom Extractors
* **Material:** Validating requests before they reach the handler using `FromRequestParts`.
* **Target:** Create an `AuthUser` extractor to inspect the `Authorization: Bearer <token>` header, then apply it to the `GET /me` endpoint.
* **`docs.rs` Keywords:** `axum::extract::FromRequestParts`, `jsonwebtoken::decode`, `jsonwebtoken::DecodingKey`, `jsonwebtoken::Validation`
* **Completion Criteria:** The `GET /me` endpoint returns user data if the token is valid, and automatically rejects requests lacking a token.

---

## Survival Guide Without AI
1. **Fix Errors from Top to Bottom:** The `rustc` compiler often triggers cascading errors due to a single mistake on an upper line. Fix the first error first, then recompile.
2. **Leverage Offline Documentation:** Run `cargo doc --open` in the project folder to view the full list of functions and usage examples from the installed crate version.
3. **Study the `examples/` Folder:** Almost all major libraries like `axum` and `sqlx` provide an `examples/` folder in their official GitHub repositories as a reference for idiomatic code patterns.
