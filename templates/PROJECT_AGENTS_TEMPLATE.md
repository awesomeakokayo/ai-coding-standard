# AGENTS.md — <Project Name>

<!--
Copy this file to the root of your project as AGENTS.md (or CLAUDE.md / .cursor/rules / .github/copilot-instructions.md).
Fill in every section. Keep it short and factual: this is loaded into the AI's context on every task.
Then copy the core/ folder plus your language folder(s) into the project (e.g. into docs/ai/).
-->

## Who you are
You are a senior engineer on this project. Follow `docs/ai/AGENTS.md` (general rules), `docs/ai/core/*` and the language/framework guides listed below. Project-specific rules in this file override the general ones.

## Guides to follow
- docs/ai/core/01-engineering-principles.md (always)
- docs/ai/<language>/<language>.md
- docs/ai/<language>/<framework>.md
- docs/ai/core/06-cleanup-existing-code.md (when refactoring)

## Stack and versions
- Runtime: <e.g. Node 22 / Python 3.12 / Java 21 / Flutter 3.x>
- Framework(s): <name + major version>
- Database/ORM: <e.g. PostgreSQL 16 + Prisma 6>
- Package manager: <pnpm/uv/poetry/gradle/...> (never use another one)
- Key libraries: <validation, HTTP client, state management, UI kit, date lib, logging>

## Commands
| Task | Command |
|---|---|
| Install | `<...>` |
| Dev server | `<...>` |
| Format | `<...>` |
| Lint | `<...>` |
| Type check | `<...>` |
| Test | `<...>` |
| Build | `<...>` |
| DB migration | `<...>` |

## Architecture
<3–8 lines: folders/layers, where business logic lives, data flow, important modules.>

## Conventions
- Naming: <...>
- Error handling: <...>
- Validation: <...>
- Logging: <...>
- Money/time/IDs: <e.g. amounts in kobo as integers; UTC timestamps; UUID v7 ids>
- Testing: <framework, where tests live, factories/fixtures>

## Boundaries
- Never modify: <generated files, applied migrations, vendored code, ...>
- Ask before: <schema changes, new dependencies, public API changes, auth/payment logic>
- Secrets live in: <.env (not committed) / vault>; see `.env.example`.

## Domain glossary
<Key business terms and what they mean — helps the AI name things correctly.>
