# ASP.NET Core — AI Coding Guide

> Load with [`csharp.md`](csharp.md) and [`ef-core.md`](ef-core.md).

## Structure
- Use **Minimal APIs** or **Controllers**, consistent with the project. Endpoints stay thin and call application services or handlers (MediatR only if it's already used; don't add it for a simple CRUD app).
- Organize by feature (vertical slices) or by layer, following the existing pattern.
- Register services in DI with correct lifetimes: `Scoped` for DbContext and per-request services, `Singleton` only for thread-safe stateless services. **Never inject a scoped service into a singleton.**

## Rules
- Validation: DataAnnotations or FluentValidation (if used). Return `400` with `ValidationProblemDetails`.
- Errors: use global exception handling (`IExceptionHandler`/`UseExceptionHandler`) returning `ProblemDetails` (`AddProblemDetails()`). No try/catch in every endpoint. No stack traces in production.
- Configuration: use the **Options pattern** (`services.AddOptions<T>().Bind(...).ValidateDataAnnotations().ValidateOnStart()`). Secrets go in User Secrets (dev) and environment variables or Key Vault (prod). Never put them in a committed `appsettings.json`.
- AuthN/AuthZ: use the built-in authentication handlers (JWT bearer with issuer, audience and lifetime validation; cookies). Use **policy-based authorization** and resource-based checks (`IAuthorizationService`) for ownership. `[Authorize]` by default, with explicit `[AllowAnonymous]`.
- Security: HTTPS redirection + HSTS, antiforgery for cookie-auth forms, a CORS policy with explicit origins, rate limiting (`AddRateLimiter`), and request size limits.
- DTOs: never bind directly to EF entities (over-posting). Use request and response records.
- `HttpClient`: typed clients via `AddHttpClient<T>()` with timeouts and resilience (`Microsoft.Extensions.Http.Resilience` / Polly) if present.
- Health checks (`AddHealthChecks`), structured logging (Serilog if used), and OpenAPI metadata on endpoints.
- Background work: `BackgroundService`/hosted services, or a queue (Hangfire, Quartz, if present). Don't use fire-and-forget `Task.Run` in request handlers.

## Testing
- Use `WebApplicationFactory<Program>` integration tests with a test DB (Testcontainers), and replace services via `ConfigureTestServices`.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Binding to EF entities in endpoints | Request DTOs |
| A scoped DbContext captured in a singleton | Correct lifetimes / `IServiceScopeFactory` |
| Secrets in `appsettings.json` | User Secrets / environment / vault |
| Role-string checks scattered in code | Policies + resource-based authz |
| `Task.Run` fire-and-forget in a controller | `BackgroundService` / queue |
