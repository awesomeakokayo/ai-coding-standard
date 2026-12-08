# Modern C++ — AI Coding Guide

> Load with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md). For C, see [`c.md`](c.md).
> Based on the C++ Core Guidelines. The PROBE benchmark found that generated C/C++ often has overflow, out-of-bounds access and algorithms that don't scale.

## 0. Before writing
- Check the **standard** (`CMAKE_CXX_STANDARD` 17/20/23), the compiler(s), the build system (CMake, Meson, Bazel), the package manager (vcpkg, Conan, system), warning flags, sanitizers and clang-tidy config. Write for that standard and use the project's conventions (naming, exceptions on or off, allowed libraries).

## 1. Resource management
- **RAII for everything.** No naked `new`/`delete`, `malloc`/`free`, or manual `fclose`. Use `std::unique_ptr` (default), `std::shared_ptr` only for genuinely shared ownership, and `std::make_unique`/`make_shared`.
- Raw pointers and references are **non-owning** only. Use `std::span` (C++20) / `std::string_view` for non-owning views, and be careful with their lifetimes (don't return views into temporaries).
- Follow the Rule of Zero. If you must manage a resource, follow the Rule of Five.

## 2. Safety and correctness
- Use standard containers (`std::vector`, `std::array`, `std::string`, `std::unordered_map`), never C arrays or `char*` strings in new C++ code.
- Bounds: use `.at()` where you need bounds checks on untrusted indices, or validate the index. Prefer range-for and algorithms over index loops.
- Integer overflow and signedness: watch `size_t` vs `int` comparisons and narrowing conversions. Use `std::numeric_limits` checks or safe-arithmetic helpers on input-controlled math. Use brace-initialization to catch narrowing.
- No undefined behaviour: uninitialized variables, dangling references, iterator invalidation (modifying a container while iterating), signed overflow, data races, or out-of-lifetime access. **Initialize every variable.**
- Use `const` everywhere it applies, `constexpr` where possible, and `[[nodiscard]]` for functions whose result must be checked.
- Use `enum class` rather than plain enums. Use `std::optional`, `std::variant` and `std::expected` (C++23) for absence, alternatives and errors.
- Casts: `static_cast` etc. Never C-style casts. `reinterpret_cast` needs a justification.

## 3. Idioms
- Use `<algorithm>`/`<ranges>` (`std::ranges::sort`, `find_if`, `transform`, `accumulate`) instead of hand-written loops when they're clearer.
- Pass cheap types by value, and others by `const&`. Use sink parameters by value + `std::move`. Don't `std::move` from `const` objects or on return of locals (it blocks RVO).
- Use `auto` when the type is obvious or verbose (iterators), not when it hides meaning.
- Avoid deep inheritance. Use composition, templates and concepts (C++20) for static polymorphism.
- Keep headers minimal: include what you use, forward declare where sensible, use `#pragma once` or include guards, and no `using namespace std;` in headers.
- Error handling: follow the project (exceptions vs error codes vs `expected`). Never ignore return codes. Exceptions must be caught by `const&`.

## 4. Concurrency
- Use `std::jthread`/`std::thread` with RAII joins, `std::mutex` + `std::scoped_lock`/`lock_guard`, `std::atomic` for simple flags and counters, and `std::condition_variable` with predicates. Avoid data races. Run ThreadSanitizer in CI.

## 5. Build and tooling
- Use modern CMake (target-based: `target_link_libraries`, `target_compile_features`, no global `include_directories`).
- Warnings: `-Wall -Wextra -Wpedantic -Werror` (or the project's equivalent; `/W4` on MSVC). Use AddressSanitizer + UBSan in debug and test builds, and clang-tidy plus clang-format.

## 6. Testing
- Use GoogleTest, Catch2 or doctest (whichever is present). Fuzz parsers with libFuzzer. Run tests under sanitizers.

## 7. Common AI mistakes
| ❌ | ✅ |
|---|---|
| `new`/`delete` pairs | `std::make_unique` |
| `char buf[256]; strcpy(...)` | `std::string` |
| Index loops with `int i < v.size()` | Range-for / algorithms / `size_t` |
| Returning `std::string_view` to a local string | Return `std::string` |
| Erasing from a vector inside a range-for | `std::erase_if` (C++20) / erase-remove |
| `using namespace std;` in headers | Qualified names |
| C-style casts | Named casts |
| Uninitialized members | Default member initializers |

## Quality gate
```bash
cmake --build build && ctest --test-dir build --output-on-failure
clang-tidy <files> && clang-format --dry-run --Werror <files>
```
