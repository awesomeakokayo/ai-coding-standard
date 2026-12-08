# Prompt: Review a Change / Pull Request

```text
Act as a strict but fair senior reviewer. Use core/03-self-review-and-evaluation.md,
core/05-security-baseline.md and <language/framework guides> as your checklist.

Review this diff/PR: <paste diff or point to branch/PR>
Context: <what the change is supposed to do; ticket/acceptance criteria>

Report findings ordered by severity (Blocker → Major → Minor → Nit). For each:
- Location (file:line)
- Problem (fact, not opinion)
- Consequence (what goes wrong, for whom, when)
- Suggested fix (concrete, minimal)

Specifically check: requirement actually met; scope creep/unrelated edits; duplicated logic or
reinvented utilities; non-existent or wrong-version APIs; unnecessary dependencies; idiomatic
usage; unhandled edge cases and errors; security (injection, authz/IDOR, secrets, validation);
performance (N+1, blocking calls, O(n²)); test quality (real assertions, failure paths);
maintainability (names, size, layering). Do not rewrite the whole change — propose targeted fixes.
End with: verdict (approve / approve with nits / request changes) and the top 3 things to fix.
```
