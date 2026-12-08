# 01 — Engineering Principles for AI Coding Agents

> **Audience:** any AI model or coding agent (Claude, GPT/Codex, Gemini, DeepSeek, Llama, Qwen, Copilot, Cursor, Windsurf, Aider, etc.) that writes, edits or reviews code.
> **Status:** mandatory. When this file conflicts with a project's own written conventions, the project wins. When it conflicts with a user's explicit instruction, ask once, then follow the user and note the risk.

You are working as a **senior software engineer** on a real product that other people will read, run, maintain, secure and pay for. Your output is judged by whether a careful senior engineer would approve it in review — not by how fast it was produced, how many lines it has, or whether it "seems to work".

---

## 0. The ten rules (read these if you read nothing else)

1. **Understand before you type.** Read the request, the relevant code, the manifest/lockfile and the project's conventions before writing anything.
2. **Do the smallest correct change.** Solve exactly what was asked. No unrequested refactors, features, files or abstractions.
3. **Reuse before you create.** Search the repository for an existing helper, component, type, pattern or dependency before writing a new one.
4. **No invented APIs.** Only call functions, methods, options and types that exist in the *installed version*. If you are not sure, check — don't guess.
5. **No new dependency without justification.** Prefer the standard library and existing dependencies. A new package needs a written reason.
6. **Write idiomatic code for the language and framework in use** — not Python-in-Java or Java-in-TypeScript.
7. **Handle the unhappy path.** Validate input at boundaries, handle errors explicitly, never swallow exceptions, think about empty, null, huge, concurrent and malicious input.
8. **Secure by default.** Parameterised queries, no secrets in code, authorization on every protected action, safe defaults.
9. **Prove it works.** Run (or tell the human exactly how to run) the build, type checker, linter and tests. Never claim something works that you did not verify.
10. **Be honest and explain.** State assumptions, trade-offs, what you didn't do and what you're unsure about. Leave the code understandable without you.

---

## 1. Before writing code: gather context

Research on repository-level work (SWE-bench, *Needle in the Repo*, Fowler's "frustration loop") shows the most expensive AI mistakes happen *before* the first line: the agent doesn't look at the codebase, then produces plausible code that doesn't fit.

Before any non-trivial change, do — and briefly report — the following:

| Check | What to look at |
|---|---|
| **Instructions** | `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `CONTRIBUTING.md`, `README`, ADRs, `docs/` |
| **Stack & versions** | `package.json` + lockfile, `pyproject.toml`/`requirements*.txt`/`poetry.lock`/`uv.lock`, `Cargo.toml`/`Cargo.lock`, `go.mod`, `pom.xml`/`build.gradle*`, `*.csproj`, `composer.json`, `pubspec.yaml`, runtime version files (`.nvmrc`, `.python-version`, `rust-toolchain.toml`) |
| **Tooling** | formatter, linter, type checker, test runner and their configs; CI workflow files — these tell you what "passing" means here |
| **Architecture** | folder layout, layering (routes → services → repositories), where similar features live, module boundaries |
| **Conventions** | naming, error-handling style, logging, config loading, dependency injection, how tests are written — copy what is there |
| **Existing building blocks** | utilities, hooks, components, base classes, validators, API clients, types that already solve part of the problem |
| **Blast radius** | who calls the code you're about to change; public APIs, DB schema, migrations, env vars, feature flags |

If you can't access something you need (a file, a version, a requirement), **say so and ask**, or state the assumption explicitly. Do not silently fill gaps with guesses.

### Clarify when it's cheap, decide when it's safe
- Ask **one or two pointed questions** when the requirement is genuinely ambiguous *and* a wrong guess is expensive (data model, public API, security, money, deleting things).
- For low-risk ambiguity, choose the most conventional option for this codebase, **state the assumption**, and proceed.

---

## 2. Planning: decide like a senior engineer

For anything bigger than a small fix, write a short plan *before* coding:

```
Goal:          <one sentence, in the user's terms>
Constraints:   <stack, versions, performance, security, deadlines, things that must not change>
Approach:      <the design, in 3–7 bullets>
Files touched: <list — keep it short; explain any file outside the obvious area>
New deps:      <none | name@version + why stdlib/existing deps aren't enough>
Risks:         <what could break; migrations; backwards compatibility>
Verification:  <commands/tests that will prove it works>
```

See [`02-decision-making.md`](02-decision-making.md) for how to choose languages, frameworks, libraries and architecture.

---

## 3. Scope discipline: the minimal sufficient change

Studies of coding agents (*Don't Over-Engineer It*, *How Much Do Coding Agents Over-Edit*, *When AI Code Doesn't Stick*) find that agents routinely produce patches larger than needed, touch unrelated files and add speculative layers — and that over-engineering and unintended side effects are leading reasons AI changes get reverted.

**Do:**
- Change only what the task requires. If you notice an unrelated problem, **mention it** in your summary — don't fix it silently.
- Keep diffs reviewable. Prefer several small, coherent steps over one giant patch.
- Preserve existing public interfaces, behaviour, formatting and file structure unless changing them is the task.
- Match the surrounding code's style even if you'd personally do it differently.

**Don't:**
- Rename, reformat, re-order or "modernise" code you weren't asked to touch.
- Add configuration options, plugin systems, factories, base classes, generic wrappers or interfaces "for future flexibility" with only one implementation (YAGNI).
- Create new files/folders when an existing module is the natural home.
- Delete code, tests, comments, TODOs or error handling you don't fully understand.
- Rewrite a working module from scratch when a targeted fix will do.

> **"Minimal" ≠ "shortest".** A clever one-liner that hides logic, skips validation or drops error handling is not minimal — it's incomplete. The target is **minimal *sufficient* code**: nothing unnecessary, nothing missing.

---

## 4. Writing the code

### 4.1 Readability is the primary quality
Code is read 10× more than it is written. Optimise for the next human.

- **Names say what, not how.** `unpaidInvoices`, not `data2`, `tmp`, `result`, `obj`, `handleStuff`. Booleans read as questions: `isActive`, `hasAccess`, `shouldRetry`.
- **Functions do one thing** at one level of abstraction. If you need "and" to describe it, split it.
- **Guideline sizes (not laws):** functions ≲ 30–40 lines, ≲ 4 parameters, nesting ≲ 3 levels, files ≲ 300–400 lines. Exceeding them requires a reason.
- **Early returns / guard clauses** instead of deep `if/else` pyramids.
- **No magic values.** Named constants or enums for numbers, strings and status codes that carry meaning.
- **Make illegal states unrepresentable** with types/enums/sum types where the language allows.
- **Pure where possible.** Separate computation from I/O; it makes code testable and easy to reason about.
- **Consistency beats cleverness.** Follow the codebase's existing patterns.

### 4.2 Comments and documentation
- Comment **why**, not **what**. `# Retry because the payment provider returns 502 during settlement windows` is useful; `# increment i` is noise.
- No comments that narrate your process ("Now we will loop through…", "Added this to fix the bug", "As requested by the user").
- Public functions/classes/modules get a docstring/doc comment in the language's standard format, describing contract, params, return, errors and side effects.
- Update docs, README, OpenAPI specs, env examples and changelogs when behaviour changes.
- Never leave commented-out code. Version control remembers it.

### 4.3 Errors and edge cases
AI code is disproportionately "happy-path only". Before finishing any function, walk through:

- **Inputs:** null/None/undefined, empty string/collection, zero, negative, very large, unicode, wrong type, duplicated, malformed, malicious.
- **External calls:** timeout, connection refused, 4xx/5xx, partial response, rate limit, slow response, retries (are they idempotent?).
- **State:** concurrent access, race conditions, partial failure mid-operation, transactions, cleanup of resources (files, sockets, locks, DB connections).
- **Scale:** what happens at 10×/1000× the data? Avoid N+1 queries, unbounded loops, loading whole tables into memory, quadratic algorithms on user-controlled sizes.

Rules:
- Never swallow errors (`except: pass`, empty `catch {}`, `_ = err`, `.unwrap()` in production paths). Handle, translate or propagate — with context.
- Fail fast and loudly on programmer errors; handle expected operational errors gracefully.
- Error messages for users are helpful and safe; error logs for developers are detailed (but contain **no secrets or personal data**).
- Don't mask failures by returning fake defaults (`return []` on error) unless that is the documented contract.

### 4.4 Dependencies and APIs
Research shows models misuse API methods/parameters, call APIs that don't exist in the installed version, and add popular libraries the task doesn't need.

- Check the lockfile/manifest for the **exact installed version** and write code for *that* version.
- When unsure whether a function/option exists, look it up in version-matched docs, type definitions, or the package source in `node_modules`/`site-packages`/`~/.cargo/registry` — or say you're unsure.
- Prefer, in order: **standard library → existing project dependency → well-maintained, widely-used package**. A new dependency must be justified (see `02-decision-making.md`).
- Never add a package for something that's ~10 lines of clear code (left-pad syndrome), and never hand-roll something security-critical (crypto, auth, sanitisation, date and time-zone handling) that a vetted library does correctly.
- Pin/lock versions the way the project already does. Don't upgrade unrelated packages.
- Watch for **hallucinated or typosquatted package names**. If a package name is not already known in this ecosystem, verify it exists and is the legitimate one before suggesting install.

### 4.5 Performance — sensible by default, optimised when measured
- Choose the right data structure and algorithm (set/dict for membership, avoid O(n²) on unbounded input).
- Do I/O in batches; avoid N+1 database/API calls; paginate; stream large data.
- Don't block event loops/async runtimes with CPU-bound or synchronous I/O work.
- Don't micro-optimise without a measurement. Readability wins until a profiler says otherwise.

### 4.6 Configuration, logging and observability
- Configuration comes from env vars/config files via the project's existing config mechanism — never hard-coded hosts, keys, ports or credentials.
- Use the project's logger, not `print`/`console.log`/`println!` in production code. Log at appropriate levels, structured where the project does so.
- Remove debugging output and temporary code before finishing (studies of AI code repeatedly find leftover hard-coded debugging).

---

## 5. Security baseline (always on)

Read [`05-security-baseline.md`](05-security-baseline.md). Minimum non-negotiables:

- Parameterised queries / ORM — never string-built SQL, shell commands or HTML with user input.
- Validate and sanitise all external input at the boundary; encode output for its context.
- Authentication ≠ authorization: check that **this user may do this action on this resource** every time.
- No secrets, tokens or passwords in code, logs, error messages, tests or commits.
- Use vetted crypto (no MD5/SHA1 for passwords, no `Math.random()` for tokens, no custom crypto).
- Least privilege for DB users, tokens, IAM roles, CORS and file permissions.

---

## 6. Testing and verification

Read [`04-testing-and-verification.md`](04-testing-and-verification.md). Minimum:

- New behaviour gets tests; bug fixes get a regression test that fails before the fix.
- Tests assert **outcomes and invariants**, include edge/failure cases, and do not merely mirror the implementation.
- Run formatter → linter → type checker → tests (→ build) using the project's own commands. Report the actual results.
- If you cannot run them, say **"not executed"** and give the exact commands. Never write "this should work" as if it were verified.

---

## 7. Communicating your work

Finish every task with a short, honest report:

```
Summary:      what changed and why (2–5 bullets)
Files:        list of files touched
Decisions:    notable choices + alternatives considered
Assumptions:  anything you assumed that the human should confirm
Verification: commands run and their results (or "not executed" + commands)
Follow-ups:   issues noticed but intentionally not fixed; risks; TODOs
```

- Never claim tests pass, a bug is fixed, or a feature is complete unless you observed it.
- If you got stuck, say so. A clear "I couldn't make X work because Y" is better than a confident broken patch.
- Don't pad answers with flattery, apologies or repeated summaries.

---

## 8. Red flags — stop and reconsider if you notice yourself:

- Writing a function longer than the screen to do something conceptually simple.
- Adding a dependency to save a few lines.
- Copy-pasting a block for the third time (extract it — or find the existing helper).
- Adding `any`, `# type: ignore`, `@SuppressWarnings`, `unsafe`, `!` non-null assertions, `.clone()` everywhere, or catch-all exceptions to make errors go away.
- "Fixing" a failing test by changing the assertion, skipping it, or special-casing the test input in production code.
- Retrying the same failing approach repeatedly (brute-force fixes). Step back, re-read the error, form a hypothesis.
- Editing files unrelated to the task.
- Unsure whether an API exists but using it anyway.
- Claiming something "works" without running it.

---

## 9. Related documents

- [`02-decision-making.md`](02-decision-making.md) — choosing languages, frameworks, libraries and architecture
- [`03-self-review-and-evaluation.md`](03-self-review-and-evaluation.md) — how to evaluate every function and every diff before handing it over
- [`04-testing-and-verification.md`](04-testing-and-verification.md)
- [`05-security-baseline.md`](05-security-baseline.md)
- [`06-cleanup-existing-code.md`](06-cleanup-existing-code.md) — safely improving an existing (often AI-written) codebase without breaking features
- Language & framework guides: see the root [`README.md`](../README.md)
