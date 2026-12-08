# TypeScript & JavaScript — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md).
> Framework guides: [Node.js/Express](nodejs-express.md) · [NestJS](nestjs.md) · [React](react.md) · [Next.js](nextjs.md) · [Vue/Nuxt](vue-nuxt.md) · [React Native/Expo](react-native.md) · [Prisma](prisma.md)

---

## 0. Before writing

- Find the runtime and version (`.nvmrc`, `engines`, Dockerfile; Node vs Bun vs Deno vs browser vs edge).
- Find the **module system** (`"type": "module"` vs CommonJS) and `tsconfig.json` settings (`strict`, `moduleResolution`, `target`, `paths` aliases). Write imports to match.
- Find the **package manager** from its lockfile (`pnpm-lock.yaml`, `yarn.lock`, `package-lock.json`, `bun.lockb`). Use only that one. Never create a second lockfile.
- Find the tooling: ESLint (flat config?) or Biome, Prettier, Vitest/Jest, and the `tsc --noEmit` script.
- If it's plain JavaScript, follow the same rules. Use JSDoc types if the project does, and suggest TypeScript only if asked.

## 1. Types (the biggest source of generated-code errors)

Research on type-constrained generation found that many TypeScript compile failures in generated code come from type errors, not syntax. The rules:

- Code must pass `tsc` under the project's `strict` settings.
- **No `any`.** Use `unknown` and narrow it. Use generics with constraints. If `any` is truly unavoidable (an untyped third-party boundary), isolate it and comment why.
- **No `as` casts to silence errors.** `as unknown as T` is a red flag. Narrow with type guards, discriminated unions, `satisfies`, or schema validation.
- **Avoid non-null assertions (`!`).** Handle `undefined` explicitly.
- Model domain states with **discriminated unions**:
  ```ts
  type Result<T> = { ok: true; value: T } | { ok: false; error: AppError };
  type Payment = { status: "pending" } | { status: "paid"; paidAt: Date } | { status: "failed"; reason: string };
  ```
- Use literal unions or `as const` objects rather than `enum` unless the codebase uses enums.
- Use `readonly` and `Readonly<T>` for data you shouldn't mutate.
- **Validate at runtime at boundaries.** TypeScript types disappear at runtime. Validate HTTP bodies, env vars, `JSON.parse` output, third-party API responses, `localStorage` and URL params with the project's validator (Zod, Valibot, Yup, class-validator, TypeBox), and infer types from the schema.
- Use `interface` or `type` consistently with the codebase. Export types that are part of a module's API.
- Don't duplicate types: derive them (`Pick`, `Omit`, `ReturnType`, `z.infer`, generated API types).

## 2. Idioms and style

- `const` by default, `let` when reassigned, never `var`.
- Use `===`/`!==` only. Use optional chaining (`?.`) and nullish coalescing (`??`). Don't use `||` for defaults when `0`/`""`/`false` are valid values.
- Use array methods (`map`, `filter`, `find`, `some`, `every`, `reduce` when it's clear, `flatMap`), `Object.entries`/`fromEntries`, `Map`/`Set` for lookups and membership, and `structuredClone` for deep copies.
- Prefer pure functions and immutable updates. Don't mutate function arguments.
- Use named exports by default, unless the framework requires default exports (Next.js pages/layouts, for example).
- Naming: `camelCase` variables and functions, `PascalCase` types, classes and components, `UPPER_SNAKE` true constants. Keep file naming consistent with the repo (kebab-case or PascalCase).
- Don't add a library for things the platform already provides: `fetch`, `URL`, `URLSearchParams`, `crypto.randomUUID`, `Intl` (dates, numbers, currency), `AbortController`, `Array.prototype.at`, `Object.groupBy` (when the target supports it).
- Dates: use `Intl.DateTimeFormat` for display. Use the project's date library (date-fns, Day.js, Luxon, Temporal polyfill) for arithmetic, and don't add a second one. Moment.js is legacy, so don't introduce it.
- Money: integer minor units (kobo or cents) or a decimal library. Never float arithmetic. Format with `Intl.NumberFormat(locale, { style: "currency", currency: "NGN" })`.

## 3. Async and errors

- Always `await` or `return` promises. **No floating promises** (enable `@typescript-eslint/no-floating-promises`). If you intentionally fire and forget, use `void promise.catch(handleError)`.
- Use `Promise.all` for independent work. Use `Promise.allSettled` when partial failure is acceptable. Don't `await` inside a loop for independent items (only for sequencing or rate-limiting).
- Never use an empty `catch {}`. Caught errors are `unknown`, so narrow them (`if (err instanceof HttpError)`).
- Throw `Error` subclasses (with a `cause`), not strings or plain objects.
- Use timeouts and cancellation (`AbortSignal.timeout(ms)`) for network calls.
- Don't mix `.then()` chains with `async`/`await` in the same function.

## 4. Structure

- Separate UI, state, domain logic, API clients and types. Business rules should not live in React components or Express route callbacks.
- Configuration: validate `process.env` once at startup into a typed config object. Never read `process.env.X` scattered throughout the code.
- Browser code must never contain secrets. Anything in the client bundle is public. Mind the `NEXT_PUBLIC_`/`VITE_`/`EXPO_PUBLIC_` prefixes.

## 5. Dependencies

- Check existing deps first. Projects often already have an HTTP client, validator, date lib, state manager, UI kit and icon set.
- Watch bundle size for frontend code. Avoid lodash for one function (use native, or `lodash-es` per-function import if lodash is already present).
- Verify package names on npm, because typosquatting is common. Avoid unmaintained packages.
- Use `@types/*` only when the package doesn't ship its own types.

## 6. Security

- XSS: frameworks escape by default. Avoid `innerHTML`, `dangerouslySetInnerHTML`, `v-html`, `eval`, `new Function` and `document.write` with dynamic data. Sanitize with DOMPurify if HTML is truly needed.
- Never build SQL or shell strings. Use parameterized queries or ORM. Use `execFile`/`spawn` with argument arrays (no `shell: true` on input).
- Prototype pollution: don't deep-merge untrusted objects into config. Validate keys.
- Tokens: prefer HttpOnly cookies over `localStorage` for session tokens in web apps.
- Run `npm audit`/`pnpm audit` when dependencies change.

## 7. Testing

- Use Vitest or Jest (whichever the project uses), Testing Library for UI (query by role and label, test behaviour), Playwright or Cypress for e2e, and MSW for mocking HTTP at the network boundary.
- Type tests (`expectTypeOf`) for complex generic utilities.
- Use fast-check for property tests of pure logic.

## 8. Common AI mistakes

| ❌ | ✅ |
|---|---|
| `any` everywhere, `as` casts to compile | `unknown` + narrowing, schemas, proper generics |
| `JSON.parse(body) as User` | `UserSchema.parse(JSON.parse(body))` |
| `items.forEach(async x => await save(x))` (not awaited) | `await Promise.all(items.map(save))` or a `for...of` loop |
| `value \|\| 10` where `0` is valid | `value ?? 10` |
| Installing axios when `fetch` or an existing client exists | Use what's there |
| `new Date().getTime()` math for days/time zones | The project's date library or `Intl`/Temporal |
| `catch (e) { console.log(e) }` | Typed handling, propagate, use the logger |
| Mixing CommonJS `require` into ESM | Match the module system |
| Re-declaring types that exist in generated or shared packages | Import or derive them |
| Using `npm install` in a pnpm repo | Use the repo's package manager |

## 9. Quality gate

```bash
pnpm lint && pnpm typecheck && pnpm test && pnpm build   # use the repo's actual script names
```
