# 02 — Decision Making: Language, Framework, Library and Architecture

AI models tend to pick what was most common in their training data — Python for everything, NumPy/Lodash/Axios by reflex, React for a static page, microservices for a CRUD app — rather than what fits the system in front of them (*A Study of LLMs' Preferences for Libraries and Programming Languages*, ACL 2026). This file tells you **how to decide**, and requires you to **justify** decisions in writing.

---

## 1. The decision hierarchy

When there is an existing project, decisions are mostly already made. Respect them.

1. **Explicit instructions** from the user/team (AGENTS.md, tickets, ADRs).
2. **What the codebase already uses** (language, framework, ORM, test runner, state library, HTTP client, styling approach, folder pattern).
3. **The runtime/deployment reality** (serverless vs long-running, edge vs node, mobile vs web, memory/CPU limits, offline needs).
4. **The team's ability to maintain it** (a Rust microservice in an all-PHP team is a liability).
5. **Technical merit for the specific requirement.**
6. Your own preference — last, and only as a tie-breaker.

Never introduce a second tool that does the same job as an existing one (a second HTTP client, a second date library, a second state manager, a second CSS approach, a second ORM) without explicit approval.

---

## 2. Choosing a language or framework (greenfield only)

Answer these in the plan, briefly:

| Question | Why it matters |
|---|---|
| What are the hard constraints? (latency, throughput, memory, binary size, platform, offline, regulatory) | Determines whether a GC'd/interpreted language is fine or a systems language is warranted |
| Where does it run? (browser, mobile, serverless, container, embedded, desktop) | Runtime limits rule out options fast |
| What does the team already know? | Maintenance cost dominates build cost |
| What does the ecosystem offer for the *core* problem? | e.g. data science → Python; mobile cross-platform → Flutter/React Native; high-concurrency network services → Go/Rust/Elixir/Java |
| How big will it realistically get in 12 months? | Avoid enterprise architecture for an MVP and toy architecture for a bank |

Default stance: **boring, proven, well-documented technology**. Novel tech must earn its place.

> Do not default to Python for CPU-bound hot paths or to JavaScript for everything. Say why the chosen language fits.

---

## 3. Choosing (or refusing) a library

Before adding any dependency, answer all of these. If you can't, don't add it.

1. **Is it already solved?** Standard library? Existing dependency? Existing in-repo utility?
2. **How much code does it replace?** If it's < ~20–30 lines of clear, non-security-critical code, write it yourself (and test it).
3. **Is it the canonical choice in this ecosystem?** Widely used, actively maintained (recent releases, responsive issues), good docs, compatible licence.
4. **Is it compatible** with the project's runtime/framework versions and with other dependencies?
5. **What's the cost?** Bundle size (frontend), cold start (serverless), transitive dependencies, native build steps, security surface.
6. **Is the name real and correct?** Verify the exact package name in the official registry — beware hallucinated and typosquatted names.

Write the justification in your summary:

```
New dependency: zod@3.x
Why: runtime validation of external API payloads; project already uses TypeScript types but has no runtime validator.
Alternatives considered: hand-written guards (error-prone, ~200 lines), yup (heavier, less TS inference).
```

**Always use a vetted library (never hand-roll) for:** cryptography, password hashing, JWT/OAuth/OIDC, HTML sanitisation, CSV/XML/YAML parsing of untrusted input, date/time-zone arithmetic, money/decimal arithmetic, email/URL/phone validation when correctness matters.

---

## 4. Choosing an API within a library

- Read the **installed version's** docs or type definitions. Frameworks change fast (Next.js Pages → App Router, React class → hooks → Server Components, SQLAlchemy 1.x → 2.0, Pydantic v1 → v2, Django/Angular majors, Express 4 → 5, Tokio, Flutter null-safety, etc.).
- Prefer the framework's **current recommended** API over deprecated or legacy ones — unless the project is pinned to the old one, in which case stay consistent.
- Don't mix paradigms from different major versions in one codebase.
- If the framework ships version-matched docs for agents (e.g. Next.js bundles docs in the installed package and recommends an `AGENTS.md` pointing to them), **use them**.

---

## 5. Architecture decisions

### 5.1 Principles
- **Fit the existing architecture.** Put code in the layer where similar code lives. Don't let controllers talk to the database if the project uses services/repositories; don't put business logic in UI components if the project has a domain layer.
- **Separation of concerns:** transport (HTTP/CLI/UI) ↔ application/business logic ↔ data access ↔ external integrations.
- **Dependencies point inward:** business logic should not depend on frameworks/HTTP/ORM details where the project follows that style.
- **High cohesion, low coupling.** A change in one feature shouldn't require edits in five unrelated modules.
- **Explicit over implicit.** Avoid hidden global state, monkey-patching, magic auto-registration unless it's the framework's way.
- **Composition over inheritance.** Deep class hierarchies are a smell.

### 5.2 Right-sizing
| Situation | Prefer | Avoid |
|---|---|---|
| MVP / small app / one team | Modular monolith, simple layers, one DB | Microservices, event sourcing, CQRS, Kubernetes, multiple DBs |
| One implementation of something | A concrete function/class | Interface + factory + abstract base + DI container for it |
| Simple config | Env vars + a typed config object | Custom config DSL/plugin system |
| A few shared helpers | A small module | A "utils" god-file or an internal framework |
| Real need for scale/independence (measured) | Extract a service along a clear boundary | Premature distribution |

Abstraction is earned by **the third real use case**, not imagined ones (Rule of Three).

### 5.3 Data and state
- Model data deliberately: types, constraints, nullability, indexes, uniqueness, foreign keys.
- Schema changes go through migrations, are backwards-compatible where deployed systems depend on them, and include a rollback story.
- Money: integer minor units or decimal types — never binary floating point. Store currency codes.
- Time: store UTC, convert at the edges, use time-zone-aware types.
- Keep a single source of truth; don't duplicate state that can be derived.

### 5.4 Interfaces and contracts
- Public APIs (HTTP, library, CLI, events) are contracts. Changing them is a breaking change — version, deprecate, or ask.
- Validate at the boundary, trust internally (typed, already-validated objects flow inward).
- Consistent error format, status codes, pagination and naming across endpoints.

---

## 6. Recording decisions

For any significant decision (new dependency, new pattern, schema change, new service, deviation from convention), leave a trace:
- In your task summary (always), and
- In an ADR (`docs/adr/NNNN-title.md`) if the project uses ADRs, with: context, decision, alternatives, consequences.

---

## 7. Decision checklist (copy into your plan)

- [ ] I checked what the project already uses for this concern.
- [ ] I am not introducing a duplicate tool/library/pattern.
- [ ] Any new dependency is justified, real, maintained, compatible and pinned.
- [ ] I'm using the API of the **installed** version.
- [ ] The design fits the existing layers and boundaries.
- [ ] I chose the simplest design that meets the real (not imagined) requirements.
- [ ] Data types for money/time/IDs are correct.
- [ ] I wrote down the trade-offs and assumptions.
