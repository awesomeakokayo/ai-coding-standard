# C — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md). Reference: SEI CERT C Coding Standard and MISRA C (where the project requires it).

## Before writing
- Check the standard (C99/C11/C17/C23), the compiler, the target (embedded or hosted), warning flags, and whether dynamic allocation is allowed (often banned in embedded/MISRA projects).

## Memory safety rules
- **Never use** `gets`, `strcpy`, `strcat`, `sprintf`, or `scanf("%s")` without a width. Use bounded versions (`snprintf`, `strncpy` with explicit termination, or better, track lengths explicitly).
- Check every `malloc`/`calloc`/`realloc` result. Use `realloc` safely (assign to a temp first). `free` exactly once, and set the pointer to `NULL` afterward where it helps.
- Use a single exit or `goto cleanup` pattern for releasing resources in functions with multiple allocations. Be consistent with the codebase.
- Validate all sizes and indices before use. Watch out for integer overflow in size calculations (`n * sizeof(T)`). Check before multiplying.
- Use `size_t` for sizes and indices. Be careful with signed/unsigned comparisons.
- Initialize all variables. Use `const` for read-only pointers and data.
- Use `static` for file-local functions and variables.
- Check return values of every library and system call (`fopen`, `read`, `write`, `close`, `pthread_*`).
- No undefined behaviour: out-of-bounds access, use-after-free, double free, signed overflow, strict-aliasing violations, or unsequenced modifications.

## Style
- Keep functions small and single-purpose. Header files declare the public API, with include guards. Make the ownership and lifetime of returned pointers obvious in names and comments.
- Avoid complex macros. Prefer `static inline` functions and `enum` constants.

## Tooling
- Use `-Wall -Wextra -Wpedantic -Werror -Wconversion` (or the project's flags), plus ASan, UBSan and Valgrind in testing. Use static analysis (clang-tidy, cppcheck, Coverity/CodeQL). Fuzz input parsers.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| `strcpy(dst, src)` | Length-checked copy |
| Unchecked `malloc` | Check for `NULL` and handle it |
| `malloc(n * size)` without an overflow check | Check, or use `calloc` |
| Ignored return values | Check every call |
| Leaks on error paths | `goto cleanup` pattern |
