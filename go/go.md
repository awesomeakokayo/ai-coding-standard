# Go — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md).
> Framework guide: [Web services: net/http, Gin, Echo, Chi](web-services.md)

## 0. Before writing
- Check the `go.mod` Go version (generics need 1.18+, the `log/slog` package 1.21+, range-over-int and per-iteration loop variables 1.22+, enhanced `net/http` routing patterns 1.22+, iterators 1.23+).
- Check the project layout (`cmd/`, `internal/`, `pkg/`), linters (`golangci-lint` config) and test conventions.

## 1. Idioms (Effective Go, Go Code Review Comments)
- **Simplicity is the idiom.** Write plain functions and structs. No Java-style class hierarchies, factories, or getters and setters (`user.Name`, not `user.GetName()`, unless it's an interface requirement).
- **Accept interfaces, return structs.** Define small interfaces where they're *consumed*, not where they're implemented. Don't create an interface for one implementation "for mocking" unless tests actually need it.
- Package names are short, lowercase and singular, without `util`/`common`/`helpers` junk drawers. Avoid stutter (`user.User` is okay, `user.UserService` is stuttery).
- Exported identifiers have doc comments that start with the name.
- Make the zero value useful where possible.
- Use `context.Context` as the first parameter for anything doing I/O or long work, and propagate it. Never store contexts in structs.
- `gofmt`/`goimports` formatting is non-negotiable.

## 2. Errors
- Check every error. Never `_ = f()` for errors unless it's justified with a comment.
- Wrap with context: `fmt.Errorf("load user %s: %w", id, err)`. Inspect with `errors.Is`/`errors.As`. Use sentinel errors (`var ErrNotFound = errors.New("not found")`) or typed errors for conditions callers handle.
- Handle the error once: either log it *or* return it, not both at every level.
- Don't `panic` for ordinary errors. Panics are for programmer bugs and truly unrecoverable states.
- Error strings are lowercase with no trailing punctuation.

## 3. Concurrency
- Don't start goroutines you can't stop. Every goroutine has a clear owner and exit condition (context cancellation, a closed channel).
- Use `errgroup.Group` (golang.org/x/sync) for parallel work with error propagation and cancellation. Use `sync.WaitGroup` for simple fan-out.
- Protect shared state with `sync.Mutex`, or prefer channels for ownership transfer. Don't copy structs that contain mutexes.
- Always run tests with `-race` in CI.
- Close channels from the sender side only. Use buffered channels deliberately.
- Before Go 1.22, loop variable capture in goroutines needs `v := v`.

## 4. Data and performance
- Preallocate slices (`make([]T, 0, n)`) when the size is known. Use `strings.Builder` for concatenation in loops.
- Use `map[K]struct{}` for sets.
- Always close bodies and rows: `defer resp.Body.Close()`, `defer rows.Close()`, and check `rows.Err()`.
- Use `database/sql` with placeholders (`$1`/`?`). Set pool limits (`SetMaxOpenConns`, etc.).

## 5. Dependencies
- The standard library is extensive (`net/http`, `encoding/json`, `log/slog`, `database/sql`, `crypto/*`, `testing`). Add modules only when they clearly help (e.g. `pgx`, `chi`, `sqlc`, `testify` if already used). Run `go mod tidy`. Use `govulncheck` for vulnerabilities.

## 6. Testing
- Use **table-driven tests** with `t.Run` subtests and `t.Parallel()` where safe. Use `httptest` for HTTP and `t.TempDir()` for files. Use `testing/quick` or fuzzing (`go test -fuzz`) for parsers.
- Use the standard `testing` package. Only use testify if the project already does.

## 7. Common AI mistakes
| ❌ | ✅ |
|---|---|
| `if err != nil { log.Println(err) }` then continue | Return the wrapped error, or handle it |
| `interface UserRepository` with one impl, defined beside the impl | A concrete type. Define the interface at the consumer if needed |
| Getters and setters for every field | Exported fields or meaningful methods |
| Fire-and-forget `go func()` with no cancellation | errgroup/context-aware goroutines |
| Missing `defer resp.Body.Close()` | Always close |
| `panic(err)` in handlers | Return errors, map them to HTTP responses |
| A `utils` package | Purposeful package names |
| `http.Get` with no timeout (default client) | `&http.Client{Timeout: ...}` + context |

## 8. Quality gate
```bash
gofmt -l . && go vet ./... && golangci-lint run && go test -race ./... && govulncheck ./...
```
