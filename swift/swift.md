# Swift & SwiftUI — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md).

## Before writing
- Check the Swift version and language mode (Swift 6 strict concurrency vs Swift 5 mode), the deployment target (the `@Observable` macro needs iOS 17+, `NavigationStack` iOS 16+), SwiftUI vs UIKit, and dependencies (SPM).

## Swift idioms (Swift API Design Guidelines)
- Name for clarity at the point of use (`remove(at:)`, `makeIterator()`). Types are `UpperCamelCase`, everything else `lowerCamelCase`.
- Use `let` by default. Use value types (`struct`, `enum`) by default, and `class` only when you need identity or reference semantics. Use `final` classes unless they're designed for inheritance.
- **Optionals:** use `if let`/`guard let`, `??` and optional chaining. **Avoid force unwrap `!`** and `try!` outside tests and truly impossible cases.
- Use enums with associated values for state. Use exhaustive `switch`.
- Use protocols + extensions for abstraction where there are real multiple conformers. Don't add a protocol for every type.
- Errors: `throws` with typed `Error` enums, `do`/`catch` specific errors, and `Result` where callbacks remain.
- Use `Codable` for JSON with explicit `CodingKeys` when names differ. Validate decoded data.

## Concurrency
- Use `async`/`await`, `Task`, `TaskGroup` and `actor`s for shared mutable state, with `@MainActor` for UI state. Respect `Sendable` checking. Don't silence it with `@unchecked Sendable` without a justification.
- Cancel tasks when views disappear (`.task {}` modifier handles this). Avoid `DispatchQueue` in new async code unless you're interoperating with old code.

## SwiftUI
- Keep views small and declarative. Move logic into an observable model (`@Observable` iOS 17+, or `ObservableObject` + `@Published` on older targets). Use `@State` for local value state, `@Binding` for child mutation, and `@Environment` for shared dependencies.
- Don't do side effects in `body`. Use `.task`, `.onChange` and `.onAppear` deliberately.
- Use `List`/`LazyVStack` with stable `id`s for collections.
- Accessibility: labels, Dynamic Type support, sufficient contrast.

## Security
- Keychain for tokens and secrets, never `UserDefaults`. ATS on (no arbitrary loads). No secret API keys in the binary.

## Testing
- XCTest or Swift Testing (`@Test`, `#expect`) as the project uses. Test models and view models. UI tests for critical flows.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Force unwraps everywhere | `guard let` / defaults |
| Logic in SwiftUI `body` | An observable model |
| `ObservableObject` in an iOS 17+ codebase standardized on `@Observable` (or vice versa) | Match the project |
| Tokens in UserDefaults | Keychain |
| `@unchecked Sendable` to silence errors | Fix isolation |

## Quality gate
```bash
swift build && swift test   # or xcodebuild test -scheme <Scheme>; swiftlint if configured
```
