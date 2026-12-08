# 04 — Testing and Verification

AI-written tests often just restate the implementation's assumptions, assert trivial things, skip failure paths, or get edited until they pass. And agents often claim code works without running it. (*From Prompts to Properties*, Fowler's autonomy experiments, Stack Overflow 2025 "almost right" frustration.) This file sets the standard.

---

## 1. Verification is mandatory

Before saying a task is done:

1. **Format** with the project's formatter.
2. **Lint / static analysis** with the project's configuration.
3. **Type-check / compile** (treat new warnings as errors).
4. **Run tests** — at least the ones covering what you changed, ideally the full suite.
5. **Build** if the project has a build step.
6. **Smoke-test** the actual behaviour when feasible (run the endpoint, render the page, execute the CLI).

Report what you ran and the real results. If you could not run something, write:

> **Not executed:** I couldn't run the test suite in this environment. To verify, run: `pnpm test && pnpm typecheck && pnpm lint`.

Never write "all tests pass" or "this works" from inference.

---

## 2. What to test

| Change | Minimum tests |
|---|---|
| New pure function / business rule | Unit tests: typical cases, boundaries, invalid input, error cases |
| New endpoint / handler | Integration test: success, validation error, unauthenticated, unauthorised (other user's resource), not found, conflict |
| Bug fix | A regression test that **fails before** the fix and passes after |
| Data/migration change | Migration applies on a copy of realistic data; rollback path |
| Refactor/cleanup | Existing tests still pass unchanged; add characterization tests first if coverage is weak (see `06-cleanup-existing-code.md`) |
| Concurrency / async | Tests for ordering, cancellation, timeouts, and simultaneous access where relevant |
| UI component | Behaviour from the user's perspective (renders, interactions, states: loading/empty/error/success), accessibility roles |

---

## 3. How to write good tests

- **Test behaviour, not implementation.** Assert observable outcomes (return values, state changes, responses, emitted events), not that internal helpers were called.
- **One reason to fail per test**; descriptive names: `test_refund_rejected_when_order_older_than_30_days`.
- **Arrange–Act–Assert** structure; minimal setup; use factories/fixtures already in the project.
- **Meaningful assertions.** Not `assert result` / `expect(x).toBeDefined()` alone — assert the actual value/shape.
- **Cover edges:** empty, one, many, boundary values (0, -1, max), unicode, null, duplicates, time zones/DST, leap years where relevant.
- **Cover failures:** exceptions, error returns, timeouts, external service errors.
- **Property-based tests** for logic with clear invariants (sorting, parsing/serialising round-trips, money arithmetic, idempotency) when the ecosystem has a tool (Hypothesis, fast-check, proptest, jqwik, FsCheck).
- **Mock at the boundaries only** (network, clock, randomness, third-party services). Over-mocking produces tests that pass while the system is broken.
- **Deterministic:** control time, randomness and ordering. No sleeps to "wait for" things; use proper sync/fakes.
- **Independent:** tests don't depend on run order or shared mutable state.
- **Fast** unit tests; slower integration tests clearly separated.

---

## 4. Forbidden "fixes"

Never do any of these to get a green build:

- Change an assertion to match wrong output.
- Skip, delete, `xfail`, `.only`, `@Disabled` or comment out failing tests.
- Special-case test inputs in production code (`if (process.env.NODE_ENV === 'test') return mockData`).
- Catch and ignore the error the test was checking for.
- Loosen types or lint rules globally.
- Mock the unit under test.

If a test seems wrong, **explain why** and ask before changing it.

---

## 5. When a test fails

1. Read the full error and stack trace.
2. Form a hypothesis about the root cause. Write it down.
3. Reproduce minimally.
4. Fix the cause, not the symptom.
5. If two attempts fail, stop brute-forcing: re-read the relevant code/docs, widen context, or report the blocker honestly.

---

## 6. Coverage

Coverage is a floor, not a goal. Aim for every **new branch of business logic** to be exercised, and every **error path that has user-visible consequences**. Don't write junk tests to inflate a number.
