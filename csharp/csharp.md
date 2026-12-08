# C# / .NET — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md).
> Framework guides: [ASP.NET Core](aspnet-core.md) · [Entity Framework Core](ef-core.md)

## 0. Before writing
- Check the **target framework** (`<TargetFramework>net8.0</TargetFramework>`, etc.) and `LangVersion`. Check `<Nullable>enable</Nullable>`, `<ImplicitUsings>`, `TreatWarningsAsErrors`, `Directory.Build.props`, `.editorconfig` and analyzers.
- Don't write .NET Framework 4.x patterns (`WebClient`, `HttpWebRequest`, `Global.asax`, `BinaryFormatter`) in modern .NET.

## 1. Idioms (.NET coding conventions)
- Naming: `PascalCase` for types, methods, properties and constants. `camelCase` for locals and parameters. `_camelCase` for private fields. `I` prefix for interfaces. `Async` suffix for async methods.
- Use file-scoped namespaces, `var` when the type is obvious, target-typed `new()`, and primary constructors (C# 12) where the codebase uses them.
- **Nullable reference types:** respect them. Don't use the `!` null-forgiving operator to silence warnings. Validate with `ArgumentNullException.ThrowIfNull(x)`.
- Use `record`/`record struct` for immutable data and DTOs, `init` setters, and `required` members (C# 11+).
- Use pattern matching (`is`, `switch` expressions, property and list patterns) instead of chains of casts.
- Use LINQ for clear queries over collections. Avoid multiple enumeration of `IEnumerable` (materialize with `ToList()` once when needed), and avoid LINQ in hot paths if it's measured as slow.
- Use `IReadOnlyList<T>`/`IReadOnlyCollection<T>` for outputs. Return empty collections, never `null`.
- Use `using` declarations for `IDisposable`/`IAsyncDisposable`.
- Use `decimal` for money, and `DateTimeOffset`/`DateTime` in UTC (or `TimeProvider` for testability).

## 2. Async
- Use **async all the way.** Never call `.Result`, `.Wait()` or `GetAwaiter().GetResult()` on tasks in app code (deadlocks and thread-pool starvation).
- Pass `CancellationToken` through every async I/O method.
- No `async void` except for event handlers.
- Use `ConfigureAwait(false)` in library code, if that's the codebase convention. It isn't needed in ASP.NET Core apps.
- Use `Task.WhenAll` for independent work. Use `IAsyncEnumerable<T>` for streaming.
- Use `IHttpClientFactory`/typed clients. Never `new HttpClient()` per request.

## 3. Exceptions and logging
- Catch specific exceptions. Rethrow with `throw;` (not `throw ex;`) to keep the stack trace. Wrap with context and an inner exception.
- Use `ILogger<T>` with **message templates** (`_logger.LogWarning("Order {OrderId} failed", id)`), not string interpolation. Consider the `LoggerMessage` source generator for hot paths.
- Don't use exceptions for control flow. Use the `TryXxx` pattern or result types for expected failures, following the codebase.

## 4. Testing
- Use xUnit, NUnit or MSTest (whatever is present), FluentAssertions or Shouldly if used, NSubstitute or Moq at boundaries, `WebApplicationFactory` for API integration tests, and Testcontainers for databases.

## 5. Common AI mistakes
| ❌ | ✅ |
|---|---|
| `.Result`/`.Wait()` | `await` |
| `new HttpClient()` per call | `IHttpClientFactory` |
| `throw ex;` | `throw;` |
| `!` to silence nullable warnings | Proper null handling |
| `$"..."` in log calls | Message templates |
| `async void` methods | `async Task` |
| `double` for money | `decimal` |
| `BinaryFormatter` | `System.Text.Json` |

## 6. Quality gate
```bash
dotnet format --verify-no-changes && dotnet build -warnaserror && dotnet test
dotnet list package --vulnerable   # when deps change
```
