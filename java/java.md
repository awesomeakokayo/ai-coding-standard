# Java — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md).
> Framework guides: [Spring Boot](spring-boot.md) · [JPA / Hibernate](jpa-hibernate.md)

## 0. Before writing
- Check the **Java version** (`maven.compiler.release`, Gradle toolchain, `.java-version`). Records need 16+, sealed classes 17+, pattern matching for `switch` 21+, and virtual threads 21+. Don't use features the target doesn't have, and don't write Java 6 style in a Java 21 project.
- Check the build tool (Maven or Gradle with Groovy or Kotlin DSL), Lombok usage, the formatter (Spotless, google-java-format), and static analysis (Checkstyle, PMD, SpotBugs, Error Prone, SonarLint).

## 1. Idioms (Effective Java)
- Use **records** for immutable data carriers and DTOs. Favor immutability: `final` fields, `List.of`/`Map.of`, `Collections.unmodifiable*`.
- Use **sealed interfaces + records + pattern-matching `switch`** for closed domain hierarchies (21+).
- Prefer composition over inheritance. Program to interfaces at real seams only, so not `UserServiceImpl` + `UserService` for everything unless that's the project convention.
- Use `Optional` as a **return type** for "may be absent". Don't use it for fields, parameters or collections. Never call `optional.get()` without checking. Use `orElseThrow`, `map` and `orElse`.
- Return empty collections, never `null`.
- Use streams for clear transformations. Use plain loops when a stream becomes unreadable or needs checked exceptions or complex state. Don't build side-effecting streams.
- Use `equals`/`hashCode` consistently (records give you this). Use `StringBuilder` in loops. Use `try-with-resources` for every `AutoCloseable`.
- Use `java.time` (`Instant`, `LocalDate`, `ZonedDateTime`, `Duration`), never `Date`/`Calendar`. Use `BigDecimal` for money (with the `String` constructor, explicit scale and `RoundingMode`).
- Use `var` for local variables when the type is obvious from the right-hand side. Don't use it when it hides meaning.
- Naming: `camelCase` methods and fields, `PascalCase` types, `UPPER_SNAKE` constants, and packages in reverse-domain lowercase.

## 2. Exceptions
- Never use an empty `catch` or `catch (Exception e) { e.printStackTrace(); }`. Catch specific exceptions, and wrap them with context, keeping the cause: `throw new OrderProcessingException("...", e)`.
- Use unchecked exceptions for programming errors and domain failures, per modern convention. Use checked exceptions only where callers can truly recover, and only if the codebase uses them.
- Don't use exceptions for normal control flow.
- Use a logger (SLF4J) with parameterized messages: `log.warn("Order {} failed", id, e)`. No `System.out`.

## 3. Concurrency
- Use `java.util.concurrent` (executors, `CompletableFuture`, concurrent collections) or virtual threads (21+, `Executors.newVirtualThreadPerTaskExecutor()`) rather than raw `Thread`s.
- Avoid shared mutable state. Use immutable objects or `Atomic*`, or synchronize on private locks. Don't synchronize on `this` or on strings.
- With virtual threads, avoid long `synchronized` blocks around blocking I/O (pinning, on older JDKs). Use `ReentrantLock`.

## 4. Lombok
- Use it only if the project already does. Prefer records over `@Data` for DTOs. Avoid `@Data` on JPA entities (broken `equals`/`hashCode`/`toString` with lazy relations). `@Builder` and `@RequiredArgsConstructor` are fine.

## 5. Testing
- Use JUnit 5 (`@ParameterizedTest` for tables), AssertJ for fluent assertions (if used), Mockito only at boundaries, and Testcontainers for real DB and integration tests. Use jqwik for property tests.

## 6. Common AI mistakes
| ❌ | ✅ |
|---|---|
| Interface + `Impl` for every class | A concrete class unless there's a real seam |
| `catch (Exception e) { e.printStackTrace(); }` | A specific catch, wrap/rethrow, use the logger |
| Returning `null` collections | Empty collections |
| `Optional` fields and params / `opt.get()` | `Optional` only as a return; use `orElseThrow` |
| `double` for money / `new BigDecimal(0.1)` | `new BigDecimal("0.1")` |
| `Date`/`SimpleDateFormat` | `java.time` |
| Manual getters, setters and constructors for DTOs | Records |
| Streams with side effects | A plain loop, or a pure stream |
| String concatenation in SQL | `PreparedStatement` / JPA parameters |

## 7. Quality gate
```bash
./mvnw -q verify            # or ./gradlew check build
```
