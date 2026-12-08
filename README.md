# AI Coding Standard

**Engineering guidelines you feed to your AI coding assistant so it writes code like a senior engineer, not like a fast intern.**

Works with Claude, ChatGPT/Codex, Gemini, DeepSeek, Copilot, Cursor, Windsurf, Aider, Cline, Continue and any other model or agent that can read instructions.

---

## Why this exists

AI coding tools are fast, and they really do help. They also make the same mistakes over and over, and research and developer surveys keep documenting them:

- They pick libraries and languages **out of habit**, not because they fit, and add dependencies the task doesn't need.
- They **invent APIs**, or write code for the wrong version of a framework.
- Their code **passes tests but is hard to maintain**: bloated functions, duplication, speculative abstractions, weak structure.
- They **over-edit**: they touch unrelated files and rewrite what wasn't asked for.
- They **handle only the happy path**: errors get swallowed and edge cases get missed.
- They write **insecure code that works**: injection, missing authorization checks, hard-coded secrets.
- They write tests that prove nothing, and they say "it works" without running anything.
- When asked to "clean up" code, they can **break features or introduce new problems**.

Teams then pay engineers to fix it later. These guidelines target those failure modes. They give the AI the habits a senior engineer brings to a codebase: understand the system first, make the smallest correct change, reuse what exists, write idiomatic and readable code, handle failure, stay secure, verify the work, and be honest about what was done.

See [`RESEARCH.md`](RESEARCH.md) for the evidence behind each rule (52 sources, including counter-evidence).

---

## What's inside

```
ai-coding-standard/
├── README.md                ← you are here
├── AGENTS.md                ← compact, always-on rules (drop into any project)
├── RESEARCH.md              ← failure modes → rules → sources
├── core/                    ← general engineering guidelines (language-agnostic)
│   ├── 01-engineering-principles.md   how to think, plan, write and report
│   ├── 02-decision-making.md          choosing language, framework, libraries, architecture
│   ├── 03-self-review-and-evaluation.md  rubric for every function and every diff
│   ├── 04-testing-and-verification.md
│   ├── 05-security-baseline.md
│   └── 06-cleanup-existing-code.md    fix messy/AI-written code WITHOUT breaking features
├── python/                  python · fastapi · django · flask · sqlalchemy · pandas/numpy
├── javascript-typescript/   typescript · node/express · nestjs · react · next.js · vue/nuxt · react-native · prisma
├── java/                    java · spring-boot · jpa/hibernate
├── kotlin/                  kotlin · android/compose
├── csharp/                  c# · asp.net core · ef core
├── go/                      go · web services (net/http, chi, gin, echo)
├── rust/                    rust · axum/tokio · sqlx/diesel/seaorm
├── cpp/                     modern c++ · c
├── php/                     php · laravel
├── dart-flutter/            dart · flutter
├── swift/                   swift · swiftui
├── prompts/                 copy-paste prompts: new project, feature, bug fix, cleanup, review
└── templates/               project AGENTS.md template to fill in
```

Each language folder has its own `README.md` saying which file to load for which framework.

---

## How to use it

### Option A: quickest (any chat AI: ChatGPT, Claude.ai, Gemini, DeepSeek)
1. Open [`AGENTS.md`](AGENTS.md) and the guide for your language (for example [`python/python.md`](python/python.md)) and, if relevant, your framework (for example [`python/fastapi.md`](python/fastapi.md)).
2. Paste them at the start of your conversation, or into a **Project / Custom Instructions / Gem / custom GPT** so they apply to every chat.
3. Then use one of the [prompts](prompts/) for your task.

### Option B: recommended for coding agents in a repository (Claude Code, Cursor, Codex, Copilot, Windsurf, Aider, Cline)
1. Copy the guidelines into your project, for example:
   ```bash
   # from your project root
   git clone --depth 1 https://github.com/awesomeakokayo/ai-coding-standard.git /tmp/acs
   mkdir -p docs/ai
   cp -r /tmp/acs/core /tmp/acs/AGENTS.md docs/ai/
   cp -r /tmp/acs/python docs/ai/           # your language folder(s)
   ```
2. Copy [`templates/PROJECT_AGENTS_TEMPLATE.md`](templates/PROJECT_AGENTS_TEMPLATE.md) to the project root and fill it in with your stack, commands, architecture and conventions. Save it under the file name your tool reads:

   | Tool | File it reads |
   |---|---|
   | Codex, Jules, Gemini CLI, Aider, Zed, many others | `AGENTS.md` |
   | Claude Code | `CLAUDE.md` (you can write `@AGENTS.md` inside it to import) |
   | Cursor | `.cursor/rules/*.mdc` (or `AGENTS.md`) |
   | GitHub Copilot | `.github/copilot-instructions.md` (or `AGENTS.md`) |
   | Windsurf | `.windsurf/rules/` / `.windsurfrules` |
   | Cline | `.clinerules` |

   Tool conventions change, so check your tool's docs for the current file name.
3. Keep the file short. It points to the detailed guides in `docs/ai/`, and the agent reads them when the task needs them.

### Option C: as a git submodule (stays up to date)
```bash
git submodule add https://github.com/awesomeakokayo/ai-coding-standard.git docs/ai-standards
```
Then reference `docs/ai-standards/...` paths from your project's `AGENTS.md`/`CLAUDE.md`.

### Cleaning up an existing (AI-written) codebase
Use [`prompts/cleanup-codebase.md`](prompts/cleanup-codebase.md) together with [`core/06-cleanup-existing-code.md`](core/06-cleanup-existing-code.md). The AI first **audits without changing anything**, adds tests that pin down current behaviour, then improves the code in small verified steps, **keeping every feature working**.

---

## Guidelines aren't enough on their own: enforce them

Prompts guide behaviour. Tools enforce it. Research and practitioner write-ups agree that quality gates in the environment work better than instructions alone. For best results also:
- Configure a **formatter, linter, type checker and tests** and run them in **CI** on every pull request.
- Turn on **branch protection** so nothing merges without passing checks and a human review.
- Add **security scanning** (Dependabot/Renovate, `npm audit`/`pip-audit`/`cargo audit`, CodeQL/Semgrep).
- Keep PRs small, and **read what the AI wrote**. You're still accountable for it.

---

## Principles in one screen

1. Understand before you type.
2. Make the smallest correct change.
3. Reuse before you create.
4. Don't invent APIs. Check the installed version.
5. Don't add a dependency without a reason.
6. Write idiomatic code for the language and framework.
7. Handle the unhappy path.
8. Be secure by default.
9. Prove it works.
10. Be honest and explain your work.

---

## Contributing
Corrections, new languages and frameworks, and better examples are welcome. See [`CONTRIBUTING.md`](CONTRIBUTING.md).

## License
[MIT](LICENSE). Use it freely in personal and commercial projects.
