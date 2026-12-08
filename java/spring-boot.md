# Spring Boot — AI Coding Guide

> Load with [`java.md`](java.md) (or [`../kotlin/kotlin.md`](../kotlin/kotlin.md)) and [`jpa-hibernate.md`](jpa-hibernate.md).

## Version traps
- **Spring Boot 3.x** requires Java 17+ and the **`jakarta.*`** namespace (not `javax.*`). Spring Security 6 removed `WebSecurityConfigurerAdapter`, so use a `SecurityFilterChain` bean and the lambda DSL (`http.authorizeHttpRequests(a -> a...)`). Check the version and don't paste Boot 2 examples.

## Structure
- Package **by feature** (`com.acme.orders.{web,service,domain,repository}`) or follow the existing layout.
- Controller (thin: mapping, validation, status codes) → Service (business logic, transactions) → Repository (Spring Data).
- Use **constructor injection** (final fields), never field `@Autowired`.
- Use separate request/response DTOs (records). Never expose JPA entities from controllers.

## Rules
- Validation: `@Valid` on `@RequestBody`, plus Bean Validation annotations (`@NotBlank`, `@Size`, `@Email`, `@Positive`) on DTOs.
- Errors: use a `@RestControllerAdvice` with `@ExceptionHandler`s that return `ProblemDetail` (RFC 9457, built into Spring 6). No try/catch in every controller.
- Transactions: put `@Transactional` on **service** methods (public, called from outside the bean, because self-invocation bypasses the proxy). Use `readOnly = true` for queries. Don't put it on controllers.
- Configuration: use `@ConfigurationProperties` records with validation, rather than many scattered `@Value`s. Use profiles for environments. Put secrets in environment variables or a vault, never in a committed `application.yml`.
- Security: use a `SecurityFilterChain` bean, a `PasswordEncoder` (`BCryptPasswordEncoder`/`Argon2PasswordEncoder` or delegating), and method security (`@PreAuthorize`) for authorization. Scope repository queries to the owner. Keep CSRF on for browser session apps, and disable it only for stateless token APIs, deliberately.
- Use `RestClient` (6.1+) or `WebClient`, not `RestTemplate` in new code, and configure timeouts.
- Actuator: expose only health/info publicly, and secure the rest.
- Use Flyway or Liquibase migrations. Set `spring.jpa.hibernate.ddl-auto=validate` (or `none`) in production, never `update`/`create`.
- Disable open-in-view (`spring.jpa.open-in-view=false`) and fetch what you need in the service.

## Testing
- Use slice tests (`@WebMvcTest`, `@DataJpaTest`) plus `@SpringBootTest` with Testcontainers for integration. Use `MockMvc`/`WebTestClient`. Don't load the full context for unit tests of plain services.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `javax.persistence` imports in Boot 3 | `jakarta.persistence` |
| `extends WebSecurityConfigurerAdapter` | A `SecurityFilterChain` bean |
| `@Autowired` on fields | Constructor injection |
| Returning entities from controllers | DTO records |
| `@Transactional` on private or self-invoked methods | A public service method called from another bean |
| `ddl-auto=update` in production | Flyway/Liquibase |
| try/catch in each controller | `@RestControllerAdvice` + `ProblemDetail` |
