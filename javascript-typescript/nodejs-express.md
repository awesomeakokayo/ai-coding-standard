# Node.js (Express, Fastify, Hono) — AI Coding Guide

> Load with [`typescript.md`](typescript.md).

## Version traps
- **Express 4 vs 5**: Express 5 forwards rejected promises from async handlers to the error middleware automatically. Express 4 does not, so you need a wrapper or `express-async-errors`. Path syntax also changed in v5 (`path-to-regexp` v8: no regex-like `*` wildcards). Check `package.json`.
- Modern Node has built-in `fetch`, `node:test`, `--watch`, `--env-file` and `AbortSignal.timeout`. Don't add packages for them unless the project already standardized on one.
- Use the `node:` prefix for built-ins (`import { readFile } from "node:fs/promises"`).

## Structure
```
src/
  app.ts            # build app: middleware, routes, error handler (no listen)
  server.ts         # listen; graceful shutdown
  config.ts         # validated env
  routes/           # routers per resource (thin)
  controllers/      # optional: request→service mapping
  services/         # business logic
  repositories/     # DB access
  middleware/       # auth, validation, rate limit, request id
  lib/              # logger, http client, errors
```
- Export the app separately from `listen()` so tests can import it (Supertest).

## Rules
- **Validate every request** (body, params, query) with a schema middleware (Zod, Joi, Fastify JSON schema). Reject on failure with 400 and a consistent error shape.
- **Centralized error handling**: route code throws typed errors (`NotFoundError`, `ForbiddenError`). A single error middleware maps them to status codes and logs them. Don't use `res.status(500).send(err)` in each route, and never send stack traces in production.
- **Never block the event loop**: no sync fs or crypto (`readFileSync`, `pbkdf2Sync`) in request paths, and no heavy CPU loops. Use worker threads or a queue for CPU work.
- Use a structured logger (pino/winston) with a request ID. No `console.log` in production code.
- Security middleware: `helmet`, CORS with an allow-list, rate limiting on auth and expensive routes, a body size limit (`express.json({ limit: "1mb" })`), and `app.disable("x-powered-by")`.
- Auth: verify JWTs with a vetted library (`jose`, `jsonwebtoken`), checking the algorithm, expiry, issuer and audience. Use authorization middleware per route plus ownership checks in services.
- Graceful shutdown: handle `SIGTERM`, stop accepting connections, finish in-flight requests, and close DB pools.
- Handle `unhandledRejection`/`uncaughtException`: log and exit, and let the process manager restart the process. Don't keep running in an unknown state.
- Use connection pooling for the DB. Don't create a new client per request.
- Webhooks (Paystack, Flutterwave, Stripe): verify the signature using the **raw body** and the provider's documented method, make processing idempotent (store event IDs), and respond quickly.

## Testing
- Use Supertest against the exported `app`, with a test DB or containers, and test the error middleware paths.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `async` handlers in Express 4 with no error forwarding | A wrapper, or Express 5 |
| Validation scattered as `if (!req.body.email)` | Schema middleware |
| `res.status(500).json({ error: err.message })` everywhere | A central error handler |
| `fs.readFileSync` in a request handler | `fs/promises` |
| `cors()` with no options in production | Explicit origins |
| Trusting `req.body.userId` for ownership | Use the authenticated `req.user.id` |
