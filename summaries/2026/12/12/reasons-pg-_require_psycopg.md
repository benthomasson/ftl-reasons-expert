---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Function: _require_psycopg in reasons/pg.py

## `_require_psycopg` — Runtime dependency guard

### Purpose

This is a **lazy import guard** for the optional `psycopg` dependency. The module `reasons/pg.py` is an *optional* backend — a user may want to import it (for type checking, discovery, or to use the SQLite backend side-by-side) without having `psycopg` installed. To make that safe, the top of the file does:

```python
try:
    import psycopg
    from psycopg.rows import dict_row
except ImportError:
    psycopg = None  # type: ignore[assignment]
```

That means `reasons.pg` is always importable; `psycopg` is either the real module or `None`. `_require_psycopg` is the single chokepoint that converts that `None` into an actionable `ImportError` *only when a caller actually tries to exercise the PostgreSQL path*. It also produces a user-friendly install hint instead of the raw, low-level error a failed `import` would produce.

### Contract

- **Preconditions**: None explicitly enforced. It assumes the module-level name `psycopg` was initialized by the try/except at module load (which always runs before any function in the module can be called).
- **Postconditions**:
  - If `psycopg is not None`, the function returns `None` and the caller may safely assume the module is importable and exposes `psycopg.connect(...)`.
  - If `psycopg is None`, an `ImportError` is raised with a specific message.
- **Invariants**: Pure function — reads a module-level name, never mutates anything.
- **Not enforced by the type system**: 
  - That `psycopg` is actually usable (i.e., that `psycopg.connect` exists, that `dict_row` is bound, that the version is ≥ 3.1 as the message suggests).
  - That `dict_row` imported successfully — this is indirectly guaranteed because the surrounding try/except capsulates *both* imports: any `ImportError` during `from psycopg.rows import dict_row` falls into the same except and sets `psycopg = None`. So if `_require_psycopg` passes, both the module and `dict_row` were available at import time.
  - That the version constraint `>=3.1` from the error message is actually met.

### Parameters

None.

### Return Value

- Implicitly `None` on success. Callers do not need to inspect a result — success is "did not raise."
- Never returns a falsy sentinel; raising is the only failure mode.

### Algorithm

1. Read the module-global `psycopg`.
2. If it is `None` (set by the top-of-file `except ImportError` branch), raise `ImportError` with a static message including the exact pip command.
3. Otherwise, fall through and do nothing.

That is the entirety of the logic — one branch, one raise.

### Side Effects

- No mutations, no I/O, no logging, no network calls.
- The only observable side effect is an exception raised on the failure path.

### Error Handling

- The only exception is `ImportError`, raised eagerly with a helpful message:
  ```
  psycopg is required for PostgreSQL support. Install it with: pip install 'psycopg[binary]>=3.1'
  ```
- Errors are **not swallowed**; the failure is loud and timed to actual use, not to module import.
- Caveat: the message advertises `>=3.1` but the function does *not* inspect `psycopg.__version__`. If someone imported a 3.0.x build, the guard would silently pass and downstream APIs that changed in 3.1 could fail later.

### Usage Patterns

The single production caller is `PgApi.__init__`:

```python
def __init__(self, conninfo, domain_id):
    _require_psycopg()
    if isinstance(conninfo, str):
        self.conn = psycopg.connect(conninfo, autocommit=False)
    ...
```

It is intentionally called **before** any attribute of `psycopg` is touched, so that the failure mode is a clear `ImportError` rather than an `AttributeError: 'NoneType' object has no attribute 'connect'`.

Caller obligations:
- Call this before touching `psycopg` state.
- Do not catch `ImportError` in a way that hides it from the end user — the message is the user-facing doc.
- Do not call this from modules whose import must never fail (e.g., `reasons/__init__.py`). It is *only* for actual PostgreSQL use.

### Dependencies

- **Module-level**: `psycopg` (or `None`), set by the `try/except ImportError` at the top of `reasons/pg.py`.
- **Also implicitly guaranteed by that same try/except**: `dict_row` from `psycopg.rows`, used later by cursor construction in `PgApi.__init__`.
- No coupling to project-internal modules.

### Edge cases worth knowing

- **Test monkeypatching**: Because `_require_psycopg` reads a module-global, tests can force the failure path with `monkeypatch.setattr("reasons.pg.psycopg", None)` — see `tests/test_pg.py`/`tests/test_pg_dispatch.py` for likely usage.
- **`psycopg2` installed instead of `psycopg`**: `import psycopg` raises `ImportError` (different package name), so `psycopg` is `None` and the guard triggers. The pip hint disambiguates the two.
- **Broken `psycopg` (e.g. bad `.so`)**: If the initial `import psycopg` raises something other than `ImportError` (e.g., `OSError`), the module fails at import time — `_require_psycopg` won't help because the try/except only catches `ImportError`.

## Topics to Explore

- [function] `reasons/pg.py:PgApi.__init__` — The only production caller; shows exactly how `_require_psycopg` gates use of `psycopg.connect` and how `_owns_conn` is derived.
- [file] `tests/test_pg.py` — Likely contains the test that forces `psycopg = None` and asserts the `ImportError` message.
- [file] `tests/test_pg_dispatch.py` — Dispatch tests probably check the SQLite vs. Postgres routing, exercising this guard through the public API.
- [general] `optional-dependency-handling` — The pattern of `try/except ImportError` + module-level sentinel + guard function is worth generalizing across backends (SQLite, Postgres, future ones).
- [general] `lazy-import-guard-pattern` — The invariants this pattern relies on (which imports must stay batched in the same `try`) and where it can silently leak version assumptions like `>=3.1`.

## Beliefs

- `_require-psycopg-raises-import-error-when-missing` — When the module-level `psycopg` is `None`, the function raises `ImportError` containing the exact pip install command.
- `_require-psycopg-is-called-by-pgapi-init` — `PgApi.__init__` is the only production caller and invokes the guard before touching `psycopg.connect`.
- `psycopg-is-optional-dependency` — `reasons.pg` imports successfully without `psycopg` installed because the top-of-file try/except assigns `psycopg = None`.
- `import-error-is-caught-by-try-except` — Any `ImportError` from either `import psycopg` or `from psycopg.rows import dict_row` sets `psycopg = None`, so a passing guard also implies `dict_row` was importable.
- `guard-does-not-validate-version` — The error message advertises `psycopg>=3.1`, but neither the try/except nor `_require_psycopg` inspects `psycopg.__version__`; version enforcement is not implemented.
