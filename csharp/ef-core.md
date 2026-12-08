# Entity Framework Core — AI Coding Guide

> Load with [`csharp.md`](csharp.md).

## Rules
- `DbContext` is **scoped** and not thread-safe. Never share it across threads or parallel tasks. Use `IDbContextFactory` for background or parallel work.
- Read-only queries: use `AsNoTracking()`. Project to DTOs with `Select(...)` instead of loading full entities.
- Avoid N+1 queries and lazy loading surprises: use `Include`/`ThenInclude` deliberately, or projections. Use `AsSplitQuery()` for large multi-collection includes.
- Keep queries server-side: make sure LINQ translates to SQL. Don't call `ToList()` early and then filter in memory.
- Use async APIs (`ToListAsync`, `FirstOrDefaultAsync`, `SaveChangesAsync`) with a `CancellationToken`.
- Raw SQL: use `FromSql($"... {param}")`/`ExecuteSql` (interpolated values are parameterized). **Never `FromSqlRaw` with concatenated input.**
- Bulk updates and deletes: `ExecuteUpdateAsync`/`ExecuteDeleteAsync` (EF7+).
- Concurrency: use concurrency tokens (`[Timestamp]`/`IsRowVersion()`, or `xmin` on Postgres) for contended data, and handle `DbUpdateConcurrencyException`.
- Configure with the Fluent API in `IEntityTypeConfiguration<T>` classes: keys, indexes, max lengths, precision for `decimal` (`HasPrecision(18,2)`), and delete behaviours.
- Migrations: `dotnet ef migrations add <Name>`, then review the generated code and commit it. Apply via a migration bundle or script in CI/CD, not `Database.EnsureCreated()` in production. Don't edit applied migrations.
- Multi-tenancy and soft delete: use global query filters, carefully.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `.ToList().Where(...)` | `.Where(...).ToListAsync()` |
| Tracking queries for read-only lists | `AsNoTracking()` + projection |
| `FromSqlRaw("... " + input)` | `FromSql($"... {input}")` |
| `EnsureCreated()` in production | Migrations |
| Parallel queries on one DbContext | Separate contexts / factory |
| Default `decimal` precision warnings ignored | `HasPrecision` |
