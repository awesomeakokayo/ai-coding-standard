# NestJS — AI Coding Guide

> Load with [`typescript.md`](typescript.md) and [`nodejs-express.md`](nodejs-express.md).

## Structure
- Use **feature modules** (`UsersModule`, `OrdersModule`), each with a controller, service, DTOs, entities and a repository (or ORM provider). Don't create a single giant `AppModule`.
- Controllers stay thin: route, DTO validation and call the service. Services hold business logic. Inject data access.
- Export only the providers other modules need. Avoid `@Global()` except for true cross-cutting infrastructure (config, logger).

## Rules
- Enable a global `ValidationPipe({ whitelist: true, forbidNonWhitelisted: true, transform: true })`. Every input has a DTO with `class-validator` decorators (or Zod via a pipe, if that's the project's convention).
- Use **Guards** for authn/authz (`AuthGuard`, `RolesGuard`) and check resource ownership in the service. Use **Interceptors** for cross-cutting response mapping or logging. Use **Exception filters** for error mapping. Don't re-implement these inside controllers.
- Throw Nest's HTTP exceptions (`NotFoundException`, `ForbiddenException`) at the boundary. In domain or service code, use domain errors and map them in a filter.
- Use `@nestjs/config` with a validation schema for environment variables. Inject `ConfigService` rather than reading `process.env` directly.
- Avoid circular dependencies. `forwardRef` is a smell, so restructure the modules instead.
- Response DTOs/serialization (`ClassSerializerInterceptor` + `@Exclude`) to avoid leaking fields like `password`.
- ORM: follow the project's choice (TypeORM, Prisma, MikroORM, Drizzle). Use migrations, not `synchronize: true` in production.

## Testing
- Unit test services with `Test.createTestingModule` and mocked providers. Run e2e tests with Supertest against `app.getHttpServer()`.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Business logic in controllers | Services |
| DTOs without validation decorators, or no ValidationPipe | Global ValidationPipe + decorated DTOs |
| `synchronize: true` in production | Migrations |
| Returning entities with secrets | Response DTOs / `@Exclude` |
| `forwardRef` everywhere | Fix the module boundaries |
