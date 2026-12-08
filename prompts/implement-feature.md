# Prompt: Implement a Feature in an Existing Codebase

```text
Act as a senior engineer on this codebase. Follow AGENTS.md, core/01-engineering-principles.md,
core/03-self-review-and-evaluation.md and the relevant language/framework guide(s): <paths>.

FEATURE
<What the user/business needs, acceptance criteria, edge cases you know of, UI/API expectations.>

PROCESS
1. Explore first: read the related code, find existing patterns/utilities/components to reuse,
   check exact library versions in the lockfile. Tell me briefly what you found.
2. Propose a plan: approach, files to touch, any new dependency (with justification), risks,
   how you'll test it. Keep the change as small as correctly possible. Wait for my OK if the plan
   touches the DB schema, public APIs, auth, payments, or more than ~5 files.
3. Implement following existing conventions. No unrelated changes.
4. Add/adjust tests (success, validation errors, unauthorized, edge cases).
5. Run format, lint, typecheck, tests, build. Fix root causes.
6. Self-review the diff with the rubric in core/03.
7. Report: Summary · Files · Decisions & assumptions · Verification (real results) · Follow-ups.
```
