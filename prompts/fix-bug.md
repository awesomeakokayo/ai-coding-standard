# Prompt: Fix a Bug

```text
Act as a senior engineer. Follow AGENTS.md, core/01-engineering-principles.md,
core/04-testing-and-verification.md and <language guide path>.

BUG
Observed: <what happens; error message/stack trace/logs>
Expected: <what should happen>
Steps to reproduce: <steps>
Environment: <versions, OS, browser/device, data conditions>

PROCESS
1. Reproduce or locate the failure. Read the relevant code paths fully.
2. State your root-cause hypothesis and the evidence for it BEFORE changing code.
3. Write a failing regression test that captures the bug.
4. Make the smallest fix that addresses the root cause (not the symptom). No unrelated refactors.
5. Run the full quality gate. Ensure the new test passes and nothing else broke.
6. Check for the same bug pattern elsewhere and LIST (don't fix) other occurrences.
7. Report: root cause · fix · test added · verification results · other occurrences/risks.

Never modify, skip or weaken existing tests to make them pass. If two attempts fail, stop and
explain what you've learned instead of guessing further.
```
