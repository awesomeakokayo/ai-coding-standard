# SQLAlchemy (+ Alembic) — AI Coding Guide

> Load with [`python.md`](python.md).

## Version trap: 1.x vs 2.0
Check the installed version. In **2.0 style** (the default for new code):
- Use `select(User).where(User.id == user_id)` with `session.execute(...)`/`session.scalars(...)`/`session.scalar(...)`, rather than the legacy `session.query(User).filter(...)`.
- Write models with `DeclarativeBase`, `Mapped[...]` and `mapped_column(...)`.
- Use `session.get(User, id)` for primary-key lookups.
Don't mix the styles in a codebase that has standardized on one.

## Sessions and transactions
- Use one session per unit of work or request. Never share a session across threads or async tasks.
- Use `with Session(engine) as session, session.begin():` (or the framework's equivalent) so commit and rollback are automatic.
- Async: use `AsyncSession` + `async_sessionmaker` and an async driver (`asyncpg`, `aiosqlite`). Lazy loading in async code raises errors, so use eager loading (`selectinload`, `joinedload`) or `AsyncAttrs`.
- Set `expire_on_commit=False` when you return objects after commit in web handlers (common with FastAPI).

## Queries
- Avoid N+1: use `selectinload` for collections and `joinedload` for many-to-one.
- Bulk operations: use `session.execute(insert(Model), [...])` / `update()` statements.
- Raw SQL: always use `text("... WHERE id = :id")` with bound params. Never f-strings.
- Paginate with `limit`/`offset` (or keyset pagination for large tables).

## Alembic
- Autogenerate, then **read and edit** the migration. Autogenerate misses renames, server defaults and some constraint and type changes.
- Every migration has a working `downgrade()` (or explicitly documents that it is irreversible).
- Name constraints explicitly using a naming convention on `MetaData`.
- Data migrations should not import app models (they change over time). Use `op.execute` or lightweight table definitions.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `session.query(...)` in a 2.0-style codebase | `select()` + `session.scalars()` |
| A global session | A scoped/per-request session |
| Lazy-loading relationships in async code | `selectinload`/`joinedload` |
| Committing inside every repository method | Commit at the unit-of-work boundary |
| Trusting autogenerate blindly | Review and edit the migration |
