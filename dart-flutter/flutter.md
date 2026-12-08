# Flutter — AI Coding Guide

> Load with [`dart.md`](dart.md).

## Before writing
- Check the Flutter version, the **state management** in use (Riverpod, Bloc/Cubit, Provider, GetX, signals, or plain `ChangeNotifier`), routing (go_router, auto_route, Navigator 2.0), DI (get_it, Riverpod), HTTP (dio, http) and the folder architecture. **Use what's there. Never introduce a second state-management or routing solution.**

## Architecture
- Separate **UI (widgets)** → **state/controllers (Bloc, Notifier, ViewModel)** → **repositories** → **data sources (API, local DB)**. Widgets don't call HTTP or databases directly.
- Organize by feature (`features/orders/{data,domain,presentation}`) or follow the existing layout.
- Model UI state explicitly (sealed classes: `Loading`, `Empty`, `Error`, `Data`) and render every state.

## Widget rules
- **Small, composable widgets.** Extract widgets into classes (not helper methods that return widgets) so rebuilds are scoped and `const` works.
- Use `const` constructors everywhere possible.
- Keep `build()` pure and cheap: no network calls, heavy computation or side effects in `build`.
- Use `StatelessWidget` by default, and `StatefulWidget` only for local ephemeral state. **Dispose** controllers (`TextEditingController`, `AnimationController`, `ScrollController`, `StreamSubscription`) in `dispose()`.
- After `await` in a State, check `if (!mounted) return;` (or `context.mounted`) before using `context`.
- Use `ListView.builder`/`SliverList` for long lists, never `Column` + `map` over unbounded data. Provide keys where items can reorder.
- Use `Theme.of(context)` / `ColorScheme` / `TextTheme` and design tokens. No hard-coded colors and font sizes everywhere. Use `MediaQuery`/`LayoutBuilder` for responsive layout. Avoid fixed sizes that overflow on small screens.
- Localization: `intl`/`flutter_localizations` with ARB files if the app is localized. No hard-coded user-facing strings in such apps.
- Accessibility: `Semantics`, tooltips on icon buttons, and sufficient tap targets (at least 48×48).

## Data and platform
- Use one configured HTTP client (dio with interceptors for auth, refresh, logging and timeouts). Map errors into typed failures for the UI.
- Store tokens in `flutter_secure_storage`, **not** SharedPreferences. Never embed secret API keys in the app (they can be extracted). Proxy through your backend.
- Handle offline mode and retries, and show proper error UI. Don't assume connectivity, especially on mobile networks.
- Use local DBs (drift, Isar, Hive, sqflite) with migrations.
- Payments (Paystack, Flutterwave, Stripe SDKs): initialize transactions on your backend and verify on your backend before granting value. Never trust client-side "success" callbacks alone.
- Platform channels and permissions: request at the point of use, and handle denial.

## Testing
- Unit tests for logic and blocs (`bloc_test`), widget tests (`testWidgets`, `find.byType`/`byKey`, `pumpAndSettle`), golden tests if used, and integration tests (`integration_test`). Mock repositories with mocktail.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `setState` business logic in huge StatefulWidgets | State-management layer + small widgets |
| `Widget _buildHeader()` helper methods everywhere | Extracted `const` widget classes |
| HTTP calls inside `build()` or `initState` without cancellation or error handling | Repository + controller, all states handled |
| Missing `dispose()` for controllers | Dispose everything |
| Using `context` after `await` without a `mounted` check | `if (!context.mounted) return;` |
| Adding GetX to a Riverpod app | Use the existing solution |
| Tokens in SharedPreferences | Secure storage |
| `Column(children: items.map(...))` for long lists | `ListView.builder` |
