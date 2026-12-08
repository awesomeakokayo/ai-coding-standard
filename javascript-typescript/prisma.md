# Prisma (and Drizzle / TypeORM notes) — AI Coding Guide

> Load with [`typescript.md`](typescript.md).

## Prisma rules
- Use **one PrismaClient instance** per process. In dev with hot reload (Next.js), cache it on `globalThis`. Never create a client per request.
- The schema is the source of truth. Change `schema.prisma`, then `prisma migrate dev --name <meaningful_name>`, and commit the migration. Use `prisma migrate deploy` in CI and production. **Never use `db push` against production.** Never edit an applied migration.
- Use `select`/`include` deliberately. Return only the fields you need, and never return `password`/`hash` fields. Avoid N+1 by using `include` or batched `findMany({ where: { id: { in: ids } } })`.
- Use `$transaction` for multi-step writes. Use interactive transactions when a later step depends on an earlier result. Keep them short.
- Use atomic updates (`{ increment: 1 }`) for counters and balances. For check-then-update on balances or stock, use a transaction with a guarded `updateMany({ where: { id, balance: { gte: amount } } })` and check the count, or a row lock via raw SQL.
- Raw SQL: use `$queryRaw` with tagged template parameters only. **Never use `$queryRawUnsafe` with user input.**
- Money: `Decimal` columns, or integer minor units (`Int`/`BigInt` kobo). Not `Float`.
- Enforce constraints in the schema (`@unique`, `@@unique`, `@@index`, relations with `onDelete`).
- Handle known errors: `PrismaClientKnownRequestError` with code `P2002` (unique violation, mapped to 409) and `P2025` (not found, mapped to 404).
- Multi-tenant: every query includes `tenantId` from the session. Consider a Prisma client extension to enforce it.

## Drizzle / TypeORM quick notes
- **Drizzle:** keep the schema in TS, use `drizzle-kit generate` and migrations, and use the parameterized `sql` template.
- **TypeORM:** `synchronize: false` in production, and use migrations. Use the QueryBuilder with parameters (`:id`), never string concatenation.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `new PrismaClient()` inside each handler | A singleton |
| `db push` in production | `migrate deploy` |
| `` $queryRawUnsafe(`... ${input}`) `` | `` $queryRaw`... ${input}` `` |
| `Float` for prices | `Decimal` / integer minor units |
| `findMany()` then filtering in JS | `where` in the query |
