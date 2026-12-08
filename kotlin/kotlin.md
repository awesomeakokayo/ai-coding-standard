# Kotlin — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md).
> Framework guides: [Android + Jetpack Compose](android-compose.md) · Spring Boot with Kotlin → [`../java/spring-boot.md`](../java/spring-boot.md)

## Idioms (Kotlin coding conventions)
- Use `val` by default, `var` only when it's mutated. Use read-only collection types (`List`, `Map`) in APIs and mutable ones internally.
- Use **null safety** properly: nullable types only where absence is meaningful. Use `?.`, `?:` and `let`. **Avoid `!!`**. Treat each one as a bug unless it's proven safe and commented.
- Use `data class` for value types, `sealed interface`/`sealed class` + `when` (exhaustive, no `else`) for closed hierarchies, `enum class` for fixed sets, `object` for singletons, and `value class` for typed IDs.
- Use expression bodies, named and default arguments (instead of overloads or builders), extension functions (sparingly, for real readability gains), and scope functions (`let`, `apply`, `also`, `run`, `with`) only when they make the code clearer. Don't nest them.
- Use collection operations (`map`, `filter`, `associateBy`, `groupBy`, `firstOrNull`, `sumOf`). Use `Sequence` for large or lazy pipelines.
- Prefer top-level functions over utility classes with companion objects.
- For errors, throw exceptions for exceptional cases, or use `Result`/a sealed result type for expected failures, following the codebase. Use `require`/`check`/`error()` for preconditions.

## Coroutines
- Use **structured concurrency**: launch in a proper scope (`viewModelScope`, `lifecycleScope`, a request scope, or `coroutineScope {}`). **Never `GlobalScope`.**
- Use `suspend` functions for async work, and switch dispatchers at the lowest level (`withContext(Dispatchers.IO)` inside the repository), not in callers.
- Don't swallow `CancellationException`. Rethrow it if you catch `Exception`.
- Use `Flow` for streams: cold flows, `StateFlow`/`SharedFlow` for state and events. Collect lifecycle-aware on Android.
- Use `async`/`await` only for real parallel decomposition inside a `coroutineScope`.

## Testing
- Use JUnit 5 or kotlin.test, MockK (if used), and `kotlinx-coroutines-test` (`runTest`, test dispatchers). Use Turbine for flows if it's present.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `!!` everywhere | Null-safe operators / proper types |
| Java-style getters, setters and builders | Properties, default args, `copy()` |
| `GlobalScope.launch` | A structured scope |
| `when` with `else` on a sealed type | Exhaustive `when` |
| `runBlocking` in production paths | `suspend` all the way |
| Catching `Exception` and swallowing cancellation | Rethrow `CancellationException` |

## Quality gate
```bash
./gradlew ktlintCheck detekt test   # use the project's configured tasks
```
