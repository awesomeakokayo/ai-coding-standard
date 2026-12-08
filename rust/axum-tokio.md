# Axum + Tokio (Rust web services) — AI Coding Guide

> Load with [`rust.md`](rust.md). The same principles apply to Actix Web, Rocket and Poem. Follow whichever framework the project uses.

## Version traps
- Axum 0.7+ uses `hyper` 1.x and `tokio::net::TcpListener` + `axum::serve`. Axum 0.8 changed the path syntax to `/{id}` (it was `/:id` before). Check `Cargo.toml` and write for that version.
- Extractor order matters: the body-consuming extractor (`Json`, `Form`, `Bytes`) must be **last**.

## Structure
```
src/
  main.rs          # config, tracing, build state, serve, graceful shutdown
  app.rs           # Router composition, layers
  config.rs        # typed config from env
  routes/          # handlers per resource (thin)
  services/        # business logic (no axum types)
  db/ or repo/     # data access
  error.rs         # AppError + IntoResponse
```

## Rules
- **Shared state** goes in `State<AppState>`, where `AppState` is `Clone` and holds `Arc`s or pools (a `PgPool` is already cheaply cloneable). No global mutable statics.
- **Errors:** define `enum AppError` (with `thiserror`) and implement `IntoResponse` to map variants to status codes and a JSON body. Handlers return `Result<impl IntoResponse, AppError>`. Never return internal error details to clients. Log them with `tracing`.
- **Validation:** deserialize into typed structs (`serde`) and validate (`validator`/`garde` or manual checks) before business logic. Reject unknown fields if the API contract requires it (`#[serde(deny_unknown_fields)]`).
- Use **tower layers** for cross-cutting concerns: `TraceLayer`, `TimeoutLayer`, `CorsLayer` (an explicit allow-list), `RequestBodyLimitLayer`, compression, and request IDs.
- **Auth:** a custom extractor (`impl FromRequestParts for CurrentUser`) or middleware. Check authorization per resource in the service.
- **Graceful shutdown:** `axum::serve(...).with_graceful_shutdown(shutdown_signal())`.
- Use `tracing` + `tracing-subscriber` with structured fields. No `println!`.
- Keep handlers async and non-blocking. Use `spawn_blocking` for CPU work like password hashing (argon2).

## Testing
- Build the `Router` in a function and test it with `tower::ServiceExt::oneshot` (no network), or run a test server. Use test databases via `sqlx::test`.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `Json` extractor before `State`/`Path` | The body extractor goes last |
| `.unwrap()` in handlers | `AppError` + `?` |
| `/:id` in Axum 0.8 | `/{id}` |
| argon2 hashing on the async thread | `spawn_blocking` |
| `CorsLayer::permissive()` in production | An explicit origins list |
