# JPA / Hibernate — AI Coding Guide

> Load with [`java.md`](java.md) / [`spring-boot.md`](spring-boot.md).

## Rules
- **Fetching:** make associations `LAZY` by default (`@ManyToOne(fetch = LAZY)`, because the JPA default for ManyToOne is EAGER). Load what each use case needs with `JOIN FETCH`, `@EntityGraph`, or DTO projections.
- **N+1:** watch loops over lazy collections. Enable SQL logging or Hibernate statistics in tests, and assert query counts for critical endpoints.
- **Entities:** use a protected no-arg constructor and meaningful methods (rich model) instead of setters for everything. Base `equals`/`hashCode` on a business key or ID carefully (don't use Lombok `@Data`). Don't include lazy relations in `toString`.
- **IDs:** use the sequence strategy for Postgres where possible (allows batching). UUIDs are fine where chosen.
- **Bidirectional relations:** keep both sides in sync with helper methods. Set `orphanRemoval`/`cascade` deliberately, not `CascadeType.ALL` everywhere.
- **Queries:** derived query methods for simple cases, `@Query` with named parameters (`:id`) otherwise. Never concatenate JPQL or SQL with input. Paginate with `Pageable`.
- **Bulk operations:** use JDBC batching (`hibernate.jdbc.batch_size`) or bulk `@Modifying` queries, remembering they bypass the persistence context.
- **Concurrency:** use `@Version` for optimistic locking on contended aggregates, and `@Lock(PESSIMISTIC_WRITE)` where needed (balances, stock).
- **Money:** `BigDecimal` with `precision`/`scale` on the column.
- **Schema:** Flyway/Liquibase migrations are the source of truth. Entities are validated against them.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| EAGER everywhere | LAZY + targeted fetch |
| `CascadeType.ALL` on every relation | Deliberate cascade |
| `@Data` on entities | Explicit, careful equals/hashCode |
| Loading entities to count them | `count` queries / projections |
| No `@Version` on concurrently edited aggregates | Optimistic locking |
