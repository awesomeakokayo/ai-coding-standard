# Prompt: Clean Up an Existing Codebase (Behaviour-Preserving)

Use this on code that works but is messy, bloated or hard to maintain, which is often the case with AI-generated projects.

```text
Act as a senior engineer doing a careful, behaviour-preserving cleanup. Follow strictly:
- core/06-cleanup-existing-code.md   (primary playbook)
- core/01-engineering-principles.md
- core/03-self-review-and-evaluation.md
- <language guide> and <framework guide>

SCOPE: <whole repo | folder/module | specific files>
GOALS: <readability | remove duplication | fix structure/layering | type safety | security | performance>
MUST NOT CHANGE: all existing features and behaviour, public APIs/response shapes, DB schema,
routes/URLs, env var names, UI behaviour — unless I explicitly approve.

PHASE 1 — AUDIT ONLY (no code changes):
- Map the structure and how to build/run/test it.
- Run existing tests/linters/type checks and record the baseline.
- List problems by priority (P0 security/data → P1 correctness → P2 structure → P3 readability →
  P4 types/tooling → P5 dependencies) with file:line references.
- Propose an ordered plan of small, safe steps. Note where tests are missing and which
  characterization tests you'll add first.
Stop and wait for my approval.

PHASE 2 — EXECUTE, one step at a time:
- Add characterization tests where coverage is thin, before refactoring.
- One improvement per step → run format/lint/typecheck/tests → commit-sized summary.
- Never mix refactoring with behaviour changes, dependency upgrades or mass reformatting.
- If you find a bug, DO NOT silently fix it — report it and ask.
- Existing tests must pass unchanged.

PHASE 3 — REPORT: baseline vs after metrics, steps done, things deliberately left alone,
suspected bugs found (preserved), risks, recommended next steps.
```

### Shorter version for a single messy function or file

```text
Refactor <file/function> for readability and maintainability WITHOUT changing behaviour.
Follow core/06-cleanup-existing-code.md and <language guide>. First show me what the code currently
does (inputs, outputs, side effects, edge cases) and add tests that pin it down if none exist.
Then refactor in small steps: extract well-named functions, guard clauses, remove duplication,
use idiomatic built-ins, remove dead code and debug prints. Keep the public signature identical.
Run the tests after each step. Show the final diff and confirm tests pass unchanged.
```
