---
trigger: glob
globs: "*.rs, Cargo.toml"
description: "Rust personal defaults for error crates, zero-copy APIs, unsafe policy, and Tokio concurrency."
---

# Rust Rules

* **Error handling:** Never use `.unwrap()`, `.expect()`, or `panic!` in non-test production code. Use `thiserror` for library error enums and `anyhow` (`.context()`) for applications.
* **Ownership & APIs:** Accept slices (`&str`, `&[T]`) over `&String`/`&Vec<T>`. Avoid `.clone()` solely to appease the borrow checker—prefer borrowing, `Cow`, or `std::mem::take`/`replace`. Prefer `let-else` and exhaustive `match`.
* **Unsafe policy:** `unsafe` blocks are strictly prohibited unless explicitly requested by the user.
* **Async (Tokio):** Never block async worker threads with sync I/O or heavy CPU work (`tokio::task::spawn_blocking`), and never hold a `std::sync::MutexGuard` across an `.await` point.
* **Verification:** Run `cargo clippy` and `cargo test` (keep unit tests in `mod tests` and integration tests in `tests/`).
