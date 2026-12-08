# Python — AI Coding Guide

> Load together with [`../core/01-engineering-principles.md`](../core/01-engineering-principles.md). The core rules always apply; this file adds what is specific to Python.
> Framework guides in this folder: [FastAPI](fastapi.md) · [Django](django.md) · [Flask](flask.md) · [Data: pandas/NumPy](data-pandas-numpy.md) · [SQLAlchemy](sqlalchemy.md)

---

## 0. Before writing Python

- Find the **Python version** (`pyproject.toml` `requires-python`, `.python-version`, Dockerfile, CI). Don't use syntax the target version doesn't support (`match` needs 3.10+, `X | Y` type unions need 3.10+, `Self` needs 3.11+, `type` aliases need 3.12+).
- Find the **package manager**: uv, Poetry, PDM, pip + `requirements*.txt`, or conda. Add dependencies with *that* tool, and update its lockfile.
- Find the **tooling**: Ruff (or Black + isort + Flake8), mypy or Pyright, pytest. Follow their configuration in `pyproject.toml`.
- Check how the project is laid out (`src/` layout or flat), how config is loaded, and how logging is set up.

## 1. Idioms and style

- Follow **PEP 8** and whatever formatter the project uses. Names are `snake_case` for functions and variables, `PascalCase` for classes and `UPPER_SNAKE` for constants.
- Prefer built-ins and the standard library: `sum`, `any`, `all`, `min`/`max(key=)`, `sorted(key=)`, `enumerate`, `zip(strict=True)`, `collections` (`Counter`, `defaultdict`, `deque`), `itertools`, `functools`, `pathlib`, `dataclasses`, `enum`, `contextlib`, `datetime` with `zoneinfo`.
- Use a comprehension when it's simple. Switch to a loop once it needs more than one condition or nested logic.
- Use context managers (`with`) for files, locks, connections and transactions.
- Use `pathlib.Path` rather than string-joining paths.
- Use f-strings for formatting, but **never** to build SQL, shell commands or HTML.
- Use EAFP (`try`/`except`) where it's idiomatic, but catch **specific** exceptions.
- Don't use mutable default arguments (`def f(x=[])`). Use `None` and create the object inside.
- Avoid `global` and module-level mutable state. Pass dependencies in.
- Add `if __name__ == "__main__":` for scripts. Keep import-time side effects out of modules.

## 2. Types

- Type-hint every public function signature and every dataclass or model field. Code should pass the project's type checker.
- Use modern syntax for the target version (`list[str]`, `dict[str, int]`, `X | None`).
- Use `dataclass(slots=True, frozen=True)` for simple value objects. Use Pydantic, attrs or msgspec when you need validation and the project already uses one of them.
- Use `Enum`/`StrEnum` or `Literal` instead of magic strings. Use `TypedDict` or `Protocol` where they fit.
- Avoid `Any`. Never sprinkle `# type: ignore` to silence errors. If you must use it, add the error code and a reason: `# type: ignore[attr-defined]  # stub missing in libfoo 1.2`.
- Use `typing.cast` only when you can prove the type, and leave a comment saying why.

## 3. Errors

```python
# ❌ Common AI output
try:
    user = repo.get(user_id)
except Exception as e:
    print(e)
    return None

# ✅
try:
    user = repo.get(user_id)
except UserNotFoundError:
    raise HTTPException(status_code=404, detail="User not found") from None
```

- Never use a bare `except:` or `except Exception: pass`. Catch what you expect and let the rest propagate.
- Chain exceptions with `raise NewError(...) from err` to keep the cause.
- Define a small hierarchy of domain exceptions (`class OrderError(Exception)`). Don't raise a bare `Exception("...")`.
- Use `logging.getLogger(__name__)` and `logger.exception(...)` inside `except` blocks. Don't use `print` in library or server code.
- Don't use `assert` for runtime validation, because asserts are stripped under `-O`.

## 4. Async and concurrency

- Don't call blocking I/O (`requests`, `time.sleep`, sync DB drivers, heavy CPU work) inside `async def`. Use async clients (`httpx.AsyncClient`, `asyncpg`, async SQLAlchemy). If you have to call blocking code, offload it with `await asyncio.to_thread(...)`.
- Don't mix sync and async frameworks carelessly. Check whether the project is sync or async before adding code.
- Use `asyncio.gather` or `TaskGroup` (3.11+) for concurrent awaits, and set timeouts (`asyncio.timeout`).
- Reuse HTTP clients and sessions. Don't create a new client per request.
- Use `concurrent.futures`/`multiprocessing` for CPU-bound work, not threads (because of the GIL), unless you're on free-threaded builds and know why.

## 5. Project structure

- Keep modules cohesive. A `utils.py` that grows into a god-module is a smell.
- Separate layers: API/CLI → services (business logic) → repositories/clients (I/O).
- Load configuration once into a typed settings object (for example `pydantic-settings`) from environment variables.
- Avoid circular imports by fixing the dependency direction. Don't hide them with local imports.

## 6. Dependencies

- Do you really need it? `requests` vs the existing `httpx`? `numpy` for summing a list? `pandas` for reading a small CSV (use the `csv` module)? `arrow`/`pendulum` when `datetime` + `zoneinfo` is enough?
- Check the installed major version. These differ significantly: **Pydantic v1 vs v2** (`.dict()` → `.model_dump()`, `validator` → `field_validator`, `Config` → `model_config`), **SQLAlchemy 1.x vs 2.0** (`select()` style, `Session.execute`), **pandas 1 vs 2**, **NumPy 1 vs 2**, and the **OpenAI/Anthropic SDK** majors.

## 7. Security specifics

- SQL: always use parameters (`cursor.execute("... WHERE id = %s", (id,))`) or the ORM. Never f-strings.
- Subprocess: `subprocess.run([...], check=True)`, with no `shell=True` on input and no `os.system`.
- Never `pickle.load`, `yaml.load` (use `yaml.safe_load`), `eval` or `exec` on untrusted data.
- Use `secrets` for tokens, never `random`. Hash passwords with `argon2-cffi`/`bcrypt` or the framework's hasher.
- Use `defusedxml` for untrusted XML.
- Path traversal: `resolved = (base / name).resolve(); resolved.is_relative_to(base)`.
- `requests`/`httpx`: always set a `timeout`, and never `verify=False` in production.

## 8. Testing

- Use **pytest**: plain `assert`, fixtures, `@pytest.mark.parametrize` for tables of cases, and `tmp_path` for files.
- Mock at boundaries (`respx`/`responses` for HTTP, freezegun/time-machine for clocks). Avoid deep `mock.patch` chains into internals.
- Use **Hypothesis** for property-based tests of parsers, serializers and pure business rules.
- For async tests, use `pytest-asyncio` or `anyio`, whichever the project uses.

## 9. Common AI mistakes in Python

| ❌ Mistake | ✅ Instead |
|---|---|
| `for i in range(len(items)): x = items[i]` | `for item in items:` / `for i, item in enumerate(items):` |
| Manual counting dicts | `collections.Counter` |
| `if x == True` / `if len(lst) == 0` | `if x:` / `if not lst:` |
| `open(f)` without `with` | `with open(f, encoding="utf-8") as fh:` |
| `datetime.now()` naive / `utcnow()` | `datetime.now(tz=UTC)` |
| Floats for money | `decimal.Decimal` or integer minor units |
| `requests.get(url)` without a timeout | `requests.get(url, timeout=10)` |
| Using `import numpy as np` for trivial math | Built-ins / `math` / `statistics` |
| Huge class with only static methods | Module-level functions |
| Getters and setters Java-style | Plain attributes / `@property` when needed |
| Re-implementing `dataclass` with `__init__` boilerplate | `@dataclass` |
| `except Exception: pass` | Catch the specific exception, then handle it or re-raise |
| Leftover `print()` debugging | `logger.debug(...)` or remove |
| `from module import *` | Explicit imports |

## 10. Quality gate (adapt to the project)

```bash
ruff format --check . && ruff check . && mypy . && pytest -q
# security/deps (when relevant)
bandit -r src/ && pip-audit
```

## 11. Python cleanup checklist

- [ ] Remove unused imports, variables and functions (`ruff --select F`, `vulture`).
- [ ] Replace bare or broad excepts with specific ones.
- [ ] Add type hints to public functions, then get the type checker passing.
- [ ] Replace hand-rolled loops with built-ins where it makes the code clearer.
- [ ] Turn magic strings into `Enum`s or constants.
- [ ] Replace `print` with `logging`.
- [ ] Add timeouts to every network call.
- [ ] Move business logic out of views and routes into services.
