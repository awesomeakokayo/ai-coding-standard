# FastAPI — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md) and [`python.md`](python.md).

## Version traps
- Check the **Pydantic** major version. v2 uses `model_dump()`, `model_validate()`, `field_validator` and `model_config = ConfigDict(...)`. v1 uses `.dict()`, `@validator` and `class Config`. Don't mix them.
- Use `lifespan` context managers for startup and shutdown. `@app.on_event("startup")` is deprecated.
- Use `Annotated[..., Depends(...)]` / `Annotated[str, Query(...)]`, the style currently recommended in the docs.

## Structure
```
app/
  main.py            # create_app(), include routers, middleware, lifespan
  core/config.py     # Settings(BaseSettings)
  api/routes/        # one router per resource; thin
  schemas/           # Pydantic request/response models
  services/          # business logic (no FastAPI imports)
  repositories/      # DB access
  models/            # ORM models
  deps.py            # shared dependencies (db session, current_user)
```
- Keep route handlers **thin**: parse/validate (FastAPI does that), call a service, return a schema. No SQL or business rules in routes.
- Keep separate schemas for **create**, **update** and **read**. Never return ORM models with sensitive fields directly. Always set `response_model` (or a return annotation) so output is filtered.

## Rules
- **Sync vs async:** an `async def` route must not call blocking code (sync SQLAlchemy sessions, `requests`, `time.sleep`). Use a plain `def` route (FastAPI runs it in a threadpool) or async libraries. Pick one per project and stay consistent.
- Use dependencies (`Depends`) for the DB session, the current user, pagination and permissions. Create the session per request and always close it (a `yield` dependency).
- Use proper status codes: `201` for creation, `204` with no body, `404`/`409`/`422`. Raise `HTTPException` (or custom exception handlers) from the route or service-boundary layer. Don't return `{"error": ...}` with a 200.
- Validate with Pydantic types and constraints (`Field(min_length=1, max_length=255)`, `EmailStr`, `conint(ge=0)`/`Annotated[int, Field(ge=0)]`).
- Pagination: enforce a maximum `limit`.
- Auth: use `fastapi.security` utilities (OAuth2PasswordBearer, HTTPBearer) with a vetted JWT library. Verify the signature, expiry, audience and issuer. Check authorization per resource inside the service or dependency.
- CORS: list allowed origins explicitly. Don't use `allow_origins=["*"]` together with `allow_credentials=True`.
- Run long work in background tasks or a real queue (Celery, RQ, Arq, Dramatiq), not inside the request. `BackgroundTasks` is only for small fire-and-forget jobs.
- Errors: register exception handlers that map domain exceptions to HTTP responses. Don't leak stack traces.

## Testing
- Use `TestClient` (sync) or `httpx.AsyncClient` with `ASGITransport` (async).
- Override dependencies with `app.dependency_overrides` to inject a test DB or a fake user.
- Test each endpoint for: success, 422 validation, 401 unauthenticated, 403 or 404 for another user's resource, and 404 not found.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Business logic and SQL inside the route | Route → service → repository |
| `async def` route calling a sync DB session | `def` route, or async session/driver |
| Returning ORM objects with `hashed_password` | `response_model=UserRead` |
| One giant `main.py` | Routers per resource |
| Global DB session object | A per-request `Depends(get_db)` with `yield` |
| Pydantic v1 API in a v2 project | Use the installed version's API |
| `allow_origins=["*"]` + credentials | Explicit origins |
