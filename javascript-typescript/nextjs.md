# Next.js — AI Coding Guide

> Load with [`typescript.md`](typescript.md) and [`react.md`](react.md).

## 0. Use version-matched docs (important)
Next.js changes quickly, and models often mix Pages Router and App Router APIs or use outdated patterns. The Next.js team publishes guidance for AI coding agents: version-matched docs ship inside the installed `next` package, and an `AGENTS.md` can point agents to them. **Before writing Next.js code:**
- Check `next` in `package.json`, and whether the app uses `app/` (App Router) or `pages/` (Pages Router), or both.
- Read the bundled docs for the installed version if available (see https://nextjs.org/docs/app/guides/ai-agents), and follow the project's `AGENTS.md`.

## App Router rules
- **Server Components by default.** Add `"use client"` only to components that need state, effects, browser APIs or event handlers, and put it as low in the tree as possible.
- Fetch data in Server Components, or in server-only modules (`import "server-only"`). Don't fetch your own Route Handlers from Server Components. Call the data function directly.
- Know the **caching semantics of your version** (fetch caching, `revalidate`, `revalidatePath`/`revalidateTag`, dynamic APIs like `cookies()`/`headers()`, and the `"use cache"` directive where enabled). Check the installed docs, because defaults changed between v13, v14, v15 and v16.
- Use **Server Actions** (`"use server"`) for mutations from forms. Treat them like public API endpoints: validate the input (Zod), authenticate, authorize and rate-limit inside each action.
- Use **Route Handlers** (`app/api/.../route.ts`) for webhooks, external clients and non-form APIs.
- Use the `loading.tsx`, `error.tsx` (client component), `not-found.tsx` and `layout.tsx` conventions. Don't re-invent them with manual state.
- In Next 15+, `params` and `searchParams` are **Promises** in pages and layouts, and `cookies()`/`headers()` are async. Await them, following the installed version's types.
- Use `next/image`, `next/font`, `next/link` and the Metadata API (`export const metadata` / `generateMetadata`) instead of manual `<head>` tags.
- Environment variables: only `NEXT_PUBLIC_*` reach the browser. Never prefix secrets with it.
- Middleware (`middleware.ts`/`proxy.ts` depending on version) should stay light. It doesn't replace authorization checks in the data layer.

## Pages Router (legacy projects)
- Stay consistent: use `getServerSideProps`/`getStaticProps`/API routes. Don't introduce App Router-only APIs (`next/navigation` hooks, Server Actions) into `pages/`.

## Structure
- Put shared logic in `lib/` or `server/` (server-only) and UI in `components/`. Colocate route-specific components inside the route segment folder.
- Do auth checks in a data-access layer that every Server Component, Action and Route Handler goes through. Don't rely on hiding UI.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `"use client"` at the top of every file | Server by default, client leaves |
| `useEffect` fetch in a page that could be a Server Component | Fetch on the server |
| Importing `next/router` in the App Router | `next/navigation` |
| Server Action without validation or auth | Validate + authorize in every action |
| Fetching `/api/...` from a Server Component | Call the server function directly |
| `NEXT_PUBLIC_SECRET_KEY` | A server-only env var |
| Using sync `params` in Next 15+ | `const { id } = await params` |
| `<img>` / manual `<head>` | `next/image`, Metadata API |
