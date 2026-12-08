# Rust data access: SQLx, Diesel, SeaORM — AI Coding Guide

> Load with [`rust.md`](rust.md).

## SQLx
- Prefer the **compile-time checked** macros (`query!`, `query_as!`) when the project has `DATABASE_URL`/offline mode (`cargo sqlx prepare`) set up. Otherwise use `query_as::<_, T>()` with `.bind()`. **Never `format!` SQL with input.**
- Use one `PgPool` (or other pool), created at startup, cloned into state, and given sensible `max_connections` and timeouts.
- Use transactions with `let mut tx = pool.begin().await?; ... tx.commit().await?;`. The transaction rolls back automatically if dropped without a commit.
- Migrations live in `migrations/` and run via `sqlx migrate run` or `sqlx::migrate!()` at startup, depending on the project's convention.
- Map DB errors (unique violation, mapped to 409) in the repository layer.

## Diesel
- Use the schema DSL, and `diesel migration` for changes. Diesel is sync, so in async apps use `diesel-async` or `spawn_blocking` with a pool (`deadpool`/`bb8`/`r2d2`).

## SeaORM
- Generate entities from the schema and use `ActiveModel` for writes. Use `TransactionTrait` for multi-step writes.

## General
- Money: `rust_decimal::Decimal` or `i64` minor units. Time: `time`/`chrono` with UTC (`OffsetDateTime`/`DateTime<Utc>`).
- Use `Uuid`/newtype IDs, not raw `i64` everywhere.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `format!("SELECT ... WHERE id = {id}")` | `.bind(id)` / `query!` |
| A new pool per request | A shared pool in state |
| Blocking Diesel calls on the Tokio runtime | `diesel-async` / `spawn_blocking` |
| `f64` money | `Decimal` |
