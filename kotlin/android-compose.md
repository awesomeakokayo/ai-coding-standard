# Android + Jetpack Compose — AI Coding Guide

> Load with [`kotlin.md`](kotlin.md).

## Architecture (Android's recommended app architecture)
- **UI layer** (Composables + `ViewModel` exposing `StateFlow<UiState>`) → optional **domain layer** (use cases) → **data layer** (repositories, plus data sources: Room, Retrofit/Ktor, DataStore).
- Use unidirectional data flow: state goes down, events go up. A ViewModel exposes one immutable `UiState` (data class or sealed) and handles events through functions.
- DI: Hilt or Koin, whichever is present. No manual singletons.

## Compose rules
- Composables are **stateless where possible** (state hoisting): pass the state and `onEvent` lambdas.
- Use `remember`/`rememberSaveable` for UI-local state, and `collectAsStateWithLifecycle()` for flows.
- No side effects in composition. Use `LaunchedEffect`, `DisposableEffect` and `rememberCoroutineScope` correctly, with proper keys.
- Lists: `LazyColumn` with stable `key`s. Keep parameters stable (immutable classes, `@Immutable`/`@Stable` where appropriate) to avoid needless recomposition.
- Use `Modifier` as the first optional parameter, and pass it through. Use Material 3 theme tokens, not hard-coded colors or dimensions. Put strings in `strings.xml`.
- Previews for key states (loading, empty, error, content).
- Accessibility: `contentDescription`, semantics, and touch targets of at least 48dp.

## Platform rules
- No network or disk I/O on the main thread. Repositories use `withContext(Dispatchers.IO)`.
- Survive configuration changes and process death (ViewModel + `SavedStateHandle`).
- Request permissions at runtime with rationale, and handle denial.
- Secrets: never put API secrets in the APK. Store tokens in EncryptedSharedPreferences/DataStore with Tink/Keystore.
- Room: migrations for every schema change. Expose `Flow` queries.
- Networking: Retrofit/Ktor with timeouts and error mapping to domain results.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Business logic inside Composables | ViewModel / use cases |
| Multiple mutable `State` vars exposed from the ViewModel | A single immutable `UiState` |
| Launching coroutines directly in composition | `LaunchedEffect` |
| `collectAsState()` without lifecycle awareness | `collectAsStateWithLifecycle()` |
| Hard-coded strings and colors | Resources and theme |
| `fallbackToDestructiveMigration()` in production | Real Room migrations |
