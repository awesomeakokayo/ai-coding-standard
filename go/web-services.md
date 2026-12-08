# Go Web Services (net/http, Chi, Gin, Echo, Fiber) — AI Coding Guide

> Load with [`go.md`](go.md).

## Choosing
- Go 1.22+ `net/http` routing (`mux.HandleFunc("GET /users/{id}", h)` + `r.PathValue("id")`) covers most needs. Use Chi for stdlib-compatible middleware ergonomics. Use Gin or Echo if the project already does. Don't add a framework to a stdlib project without a reason.

## Structure
```
cmd/api/main.go        # wiring: config, logger, db, server, graceful shutdown
internal/http/         # handlers, middleware, routing (thin)
internal/<domain>/     # services + domain types
internal/store/        # repositories (sqlc / pgx / database/sql)
internal/config/
```
- Use dependency injection through struct fields (a `Handler{svc *orders.Service}`), not globals.

## Rules
- Configure the server explicitly: `ReadHeaderTimeout`, `ReadTimeout`, `WriteTimeout`, `IdleTimeout`. Use `http.MaxBytesReader` for body limits.
- Graceful shutdown: `signal.NotifyContext` + `srv.Shutdown(ctx)`.
- Decode JSON with `json.NewDecoder(r.Body)` + `DisallowUnknownFields()` where the contract is strict. Validate input explicitly (or with `go-playground/validator` if used).
- Have consistent JSON error responses through a helper. Map domain errors (`errors.Is(err, store.ErrNotFound)`) to 404 and so on. Don't leak internal errors.
- Pass `r.Context()` down to every DB and HTTP call.
- Middleware: request ID, structured logging (`slog`), panic recovery, CORS (explicit origins), auth, rate limiting.
- Auth: verify JWTs with a maintained library (e.g. `golang-jwt/jwt/v5`), checking the algorithm, expiry and audience. Check authorization per resource.
- Database: `pgx`/`sqlc`, or `database/sql` with placeholders. Use transactions with `defer tx.Rollback()` and a final `tx.Commit()`.
- Gin specifics: use `c.ShouldBindJSON` (not `BindJSON`, which writes a 400 automatically) when you want consistent error handling. Don't use `gin.Default()` blindly in production if you need custom logging or recovery.

## Testing
- Use `httptest.NewRecorder` + the router, plus table-driven cases per status code, with a test DB via containers or transactions.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `http.ListenAndServe` with no timeouts | A configured `http.Server` |
| Ignoring `r.Context()` | Propagate context |
| Global `db` variable | Inject it via structs |
| SQL built with `fmt.Sprintf` | Placeholders / sqlc |
