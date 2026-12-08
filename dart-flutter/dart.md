# Dart — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md).
> Framework guide: [Flutter](flutter.md)

## 0. Before writing
- Check the Dart SDK constraint in `pubspec.yaml` (records and patterns need Dart 3, and sound null safety is required). Check `analysis_options.yaml` (`flutter_lints`/`lints`/`very_good_analysis`) and code generation (freezed, json_serializable, build_runner).

## Idioms (Effective Dart)
- Naming: `lowerCamelCase` for members and variables, `UpperCamelCase` for types, `lowercase_with_underscores` for files and packages.
- Use `final` by default and `const` constructors and values wherever possible.
- **Null safety:** don't scatter `!`. Use `?`, `??`, `?.`, flow analysis, and `late` only when initialization is guaranteed.
- Use **sealed classes + switch expressions/patterns** (Dart 3) for closed state hierarchies. Use records for small multi-value returns.
- Use collection literals, `if`/`for` in collections, spread `...`, and iterable methods (`map`, `where`, `fold`, `any`, `firstWhereOrNull` from `collection`).
- Make immutable models with `final` fields + `copyWith` (or freezed if the project uses it), with value equality where needed.
- Async: `async`/`await`, always awaiting futures (enable the `unawaited_futures` lint, and use `unawaited()` deliberately). Handle errors with `try`/`catch` on specific types. Use `Stream`s for sequences, and cancel subscriptions.
- Throw `Exception` subclasses for recoverable errors. `Error`s are programmer bugs. Never catch-all and ignore.
- JSON: typed models with `fromJson`/`toJson` (generated or hand-written), and validate external data. Never pass `Map<String, dynamic>` around the app.
- Avoid `dynamic`. Use generics and proper types.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `!` everywhere | Proper null handling |
| `Map<String, dynamic>` passed through layers | Typed models |
| Missing `await` | Await, or `unawaited()` explicitly |
| `catch (e) {}` | Specific `on FooException catch (e)` |
| Mutable models with public setters | Immutable + `copyWith` |

## Quality gate
```bash
dart format --set-exit-if-changed . && dart analyze --fatal-infos && dart test   # flutter analyze / flutter test for Flutter
```
