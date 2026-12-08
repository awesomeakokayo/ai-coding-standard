# Rust — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md).
> Framework guides: [Axum + Tokio](axum-tokio.md) · [SQLx / Diesel / SeaORM](sqlx-data.md)
> Note: there is less AI-code-quality research for Rust than for Python and Java (the PROBE benchmark is one data point). These rules come mostly from the Rust API Guidelines, Clippy and community practice.

---

## 0. Before writing
- Check `rust-toolchain.toml`/MSRV, the **edition** (2021/2024), workspace layout, feature flags, and the async runtime (Tokio, async-std, or none).
- Use `cargo add` to add dependencies, and check crate versions: API differences across majors are common (`axum` 0.6→0.7→0.8, `hyper` 0.14→1.x, `clap` 3→4, `rand` 0.8→0.9, `thiserror` 1→2).

## 1. Ownership and borrowing (the core idiom)
- **Borrow by default.** Take `&str` over `String`, `&[T]` over `Vec<T>`, and `&T` over `T` in parameters, unless you need ownership. Use `impl AsRef<str>`/`Into<String>` where it improves ergonomics.
- **Don't `.clone()` your way past the borrow checker.** Every clone in hot or obvious paths needs a reason. Restructure the code: shorten borrows, split structs, use indices, return owned values, or use `Cow`, `Rc`/`Arc` when sharing really is needed.
- Avoid `Rc<RefCell<T>>`/`Arc<Mutex<T>>` webs that reproduce OOP object graphs. Prefer ownership trees, message passing, or arenas/indices.
- Avoid explicit lifetimes when elision works. Don't add `'static` bounds just to silence errors.
- `unsafe` is forbidden unless it's essential. Every `unsafe` block must have a `// SAFETY:` comment proving its invariants, and you should prefer safe abstractions.

## 2. Types and idioms
- Make illegal states unrepresentable: `enum`s with data, newtypes (`struct UserId(Uuid)`), and the builder or typestate pattern for complex construction.
- Use `Option<T>` for absence and `Result<T, E>` for failure. Never use sentinel values (`-1`, `""`).
- Use iterators and adapters (`map`, `filter`, `filter_map`, `flat_map`, `fold`, `collect::<Result<Vec<_>, _>>()`, `any`, `all`, `find`, `chunks`, `windows`) instead of index loops.
- Use `match`/`if let`/`let else` for control flow on enums. Avoid chains of `is_some()` + `unwrap()`.
- Derive common traits (`Debug`, `Clone` where it's cheap and meaningful, `PartialEq`, `Eq`, `Hash`, `Default`, `serde` traits) deliberately.
- Implement standard traits (`From`, `TryFrom`, `Display`, `FromStr`, `Default`, `Iterator`) rather than ad-hoc methods.
- Naming per the Rust API Guidelines: `snake_case` for functions and modules, `CamelCase` for types, conversions `as_`/`to_`/`into_`, getters without a `get_` prefix.
- Keep modules small with explicit `pub` boundaries. Use `pub(crate)` for internals.

## 3. Errors
- **No `.unwrap()`/`.expect()` in library code or production request paths.** They're acceptable in tests, examples, and truly impossible cases. Use `expect("reason this cannot fail")` there.
- Propagate with `?`. Add context (`anyhow::Context` in applications: `.with_context(|| format!("reading {path}"))`).
- **Libraries:** typed error enums with `thiserror`. **Applications:** `anyhow`/`eyre` at the top level is fine. Don't expose `anyhow::Error` from library APIs.
- Don't `panic!` for recoverable conditions. Don't swallow errors with `let _ =` or `.ok()` without a comment explaining why.
- Watch integer overflow: use `checked_*`/`saturating_*`/`wrapping_*` explicitly where input-controlled, and `try_from` instead of `as` for narrowing casts.

## 4. Async and concurrency
- Don't block inside async code: no `std::thread::sleep`, blocking file or network I/O, or heavy CPU work on the runtime. Use `tokio::time::sleep`, async I/O, and `spawn_blocking` for CPU or blocking work.
- Don't hold a `std::sync::Mutex` guard across `.await`. Scope the guard, or use `tokio::sync::Mutex` only when you must hold it across awaits.
- Use `tokio::select!`, `JoinSet` and timeouts (`tokio::time::timeout`) deliberately. Handle cancellation, because futures can be dropped at any await point.
- Use channels (`mpsc`, `broadcast`, `watch`) for communication rather than shared mutable state.

## 5. Performance
- Measure (`criterion`, `cargo flamegraph`) before optimizing. Preallocate with `Vec::with_capacity` when the size is known. Avoid needless allocations (`to_string()` in loops, `format!` for concatenation in hot paths).
- Use `&str`/slices and iterators to avoid copies.

## 6. Dependencies
- Prefer std first, then well-known crates (serde, tokio, thiserror/anyhow, tracing, clap, reqwest, sqlx, axum, rayon, chrono/time, uuid). Check maintenance and `unsafe` usage. Minimize default features (`default-features = false`) for lean builds when appropriate.
- Run `cargo audit`/`cargo deny` when dependencies change.

## 7. Testing
- Unit tests in `#[cfg(test)] mod tests` beside the code, integration tests in `tests/`, and doc tests on public APIs. Use `#[tokio::test]` for async. Use `proptest`/`quickcheck` for properties, and `insta` for snapshots if the project uses it.

## 8. Common AI mistakes
| ❌ | ✅ |
|---|---|
| `.clone()` sprinkled to satisfy the borrow checker | Restructure borrows / take references |
| `fn f(s: String)` that only reads | `fn f(s: &str)` |
| `.unwrap()` everywhere | `?` with typed errors and context |
| `for i in 0..v.len() { v[i] ... }` | `for x in &v` / iterator adapters |
| `Arc<Mutex<...>>` for everything | Ownership, channels, or scoped sharing |
| Holding a MutexGuard across `.await` | Drop it before the await |
| `x as u8` on untrusted values | `u8::try_from(x)?` |
| `unsafe` to bypass the compiler | Safe redesign; `// SAFETY:` if truly needed |
| Java-style `get_name()` getters and `Manager` structs | Idiomatic naming, functions on data |

## 9. Quality gate
```bash
cargo fmt --check && cargo clippy --all-targets --all-features -- -D warnings && cargo test --all-features
cargo audit   # when deps change
```
