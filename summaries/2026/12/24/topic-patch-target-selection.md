---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Why `reasons.pg.PgApi` works given the call-time import at `reasons/api.py:186`, and when a module-level import would require patching `reasons.api.PgApi` instead.

# Why `patch("reasons.pg.PgApi")` works here — and when you'd need `patch("reasons.api.PgApi")` instead

## TL;DR

`from .pg import PgApi` lives **inside** `_pg_dispatch` (reasons/api.py:183–187), so it executes on *every call*. Each execution re-reads the `PgApi` attribute from the live `reasons.pg` module object. `patch("reasons.pg.PgApi")` works because it mutates exactly that module object *before* the call runs. If the import were hoisted to module level, the class would be copied into `reasons.api`'s namespace once at import time — before any patch exists — and `_pg_dispatch` would read that stale copy, forcing you to patch `reasons.api.PgApi` instead.

## The code in question

```python
def _pg_dispatch(pg_conninfo, domain_id, method_name, **kwargs):   # reasons/api.py:183
    """Dispatch a call to the PostgreSQL backend."""
    from .pg import PgApi                                          # :185 — runs per call
    with PgApi(pg_conninfo, domain_id) as pg:                      # :186 — first use
        return getattr(pg, method_name)(**kwargs)                  # :187
```

Note that `api_module_imports` confirms `reasons/api.py` has **no** module-level import of `reasons.pg` — the deferred import above is the only bridge between the two modules.

## What a function-body import does at call time

A function-local `from .pg import PgApi` compiles to `IMPORT_NAME`/`IMPORT_FROM` opcodes that run *when the function executes*, not when the module is loaded. Semantically, each call does:

```python
import reasons.pg          # cheap: sys.modules cache after first load
PgApi = reasons.pg.PgApi   # ← the crucial attribute read, per call
```

`PgApi` becomes a **local** variable whose value is whatever `reasons.pg.PgApi` holds *at that moment*.

## What `patch` does, and why the two line up

`patch("reasons.pg.PgApi")` splits the target at the last dot, imports `reasons.pg`, saves the real class, and does `setattr(reasons.pg, "PgApi", MagicMock())` on `__enter__` (restoring on `__exit__`).

Trace of `TestPgDispatch.test_dispatch_calls_pgapi_method` (tests/test_pg_dispatch.py:19–26):

1. `patch("reasons.pg.PgApi")` enters → `reasons.pg.PgApi` is now `MockPgApi`.
2. `_pg_dispatch("postgresql://...", "proj-1", "get_status")` runs.
3. `from .pg import PgApi` → `sys.modules["reasons.pg"]` already exists → attribute read returns **the mock** → local `PgApi = MockPgApi`.
4. `with PgApi(...)` → `MockPgApi(conninfo, domain_id)` returns `MockPgApi.return_value`; the test wired its `__enter__` to return the controlled `mock_pg` and `__exit__` to return `False`, because dispatch uses the context-manager protocol (`with ... as pg`) and the real `__exit__` doesn't suppress exceptions.
5. `getattr(pg, "get_status")()` → `{"total": 5}`; `test_dispatch_passes_kwargs` verifies the same path threads `node_id="a"` through to `mock_pg.show_node`.
6. Patch exits → real class restored. The next *unpatched* dispatch re-imports the real class — nothing leaks, and a patch applied mid-session still takes effect because the binding is re-created every call.

The critical ordering: the attribute read (step 3) happens **after** the patch's `setattr` (step 1) *because the import is inside the function*. There is no earlier binding that could hold the real class.

There's also an architectural payoff: every pg-capable API function funnels through this one helper. `init_db` (reasons/api.py:190) short-circuits at :202 (`if pg_conninfo: return _pg_dispatch(...)`), `ensure_namespace` (:215) at :225 — both before touching any SQLite logic. So one patch point covers the entire Postgres surface.

## The counterfactual: `from .pg import PgApi` at the top of api.py

If the import were module-level, the statement would execute **once**, when `reasons.api` is first imported — which happens at test collection, since tests/test_pg_dispatch.py:8 does `from reasons.api import _pg_dispatch, ...` at module scope. The real class gets **copied** into `reasons.api.__dict__["PgApi"]`, and `_pg_dispatch`'s bare `PgApi` reference resolves via its module globals, i.e. `reasons.api.__dict__`.

Now `patch("reasons.pg.PgApi")` only swaps the attribute in the `reasons.pg` namespace. `reasons.api.PgApi` still holds the original class object — two namespaces, two independent references; patch does not chase aliases. Dispatch would construct the *real* `PgApi` against `"postgresql://..."` and the test would fail (or hit a live database). The fix in that world is to patch **where the name is looked up**:

| Import style | Namespace consulted at call time | Correct patch target |
|---|---|---|
| Call-time, inside `_pg_dispatch` | `reasons.pg` (re-read per call) | `reasons.pg.PgApi` ✅ (current code) |
| Module-level at top of api.py | `reasons.api` (bound once, pre-patch) | `reasons.api.PgApi` |

This is the mock library's "patch where it's *looked up*, not where it's *defined*" rule. With a call-time import the two coincide — the function looks the name up in the defining module — which is why patching `reasons.pg.PgApi` works here.

Two corollaries:

- **Today**, `patch("reasons.api.PgApi")` would raise `AttributeError` (without `create=True`), because a function-local import never creates a `reasons.api.PgApi` attribute. That's a quick way to check which regime you're in.
- The only way `patch("reasons.pg.PgApi")` could still work with a module-level import is if `reasons.api` were imported *for the first time inside the patch window*, so its module-level import would bind the mock. This suite never does that (api is imported at test-module load), and it would be fragile to depend on.

Conversely: the existing tests' patch target *encodes* the import regime. Hoisting the import to module level (or caching `PgApi` in a module global) would silently break `TestPgDispatch` — the mocks would stop intercepting and the real class would run.

## Why the import is deferred at all

`reasons/pg.py` needs an optional driver:

```python
try:                                    # reasons/pg.py:14–18
    import psycopg
    from psycopg.rows import dict_row
except ImportError:
    psycopg = None
```

Keeping the import inside `_pg_dispatch` means `import reasons.api` never loads `reasons.pg` or psycopg; the Postgres machinery is only paid for when a caller actually passes `pg_conninfo`. This also makes `patch("reasons.pg.PgApi")` safe on machines without psycopg — the mock tests never construct the real class. The codebase applies the same discipline in `tests/conftest.py`: the `pg_api` fixture (:47) does its own `from reasons.pg import PgApi` at fixture-call time (:52), *after* the `DATABASE_URL` skip check, so even pytest collection doesn't require the driver.

## Caveats on the observations

- `pgapi_usage_in_source` and `pgapi_usage_in_tests` both report **zero** matches for `PgApi`, contradicting the file excerpts that plainly contain it (reasons/api.py:185–186; tests/test_pg_dispatch.py:22, :31; tests/conftest.py:52). Those searches were evidently mis-scoped; the direct file reads are authoritative.
- We see only a 90-line window of the 6,704-line api.py, so I can't enumerate every `_pg_dispatch` call site — but `api_module_imports` confirms no module-level `pg` import, and `init_db`/`ensure_namespace` demonstrate the dispatch pattern. The `PgApi` class body in pg.py (only the header/SCHEMA is shown) isn't needed for the import mechanics, but would be needed to reason about the real context-manager contract the mocks mimic.

## Topics to Explore

- [file] `reasons/pg.py` — The 3,700-line real backend behind the mock: `PgApi`'s `__enter__`/`__exit__` lifecycle, per-operation SQL transactions, and `domain_id` multi-tenancy that `getattr(pg, method_name)` dispatches into.
- [function] `reasons/api.py:_pg_dispatch` — The single funnel for every `pg_conninfo` call; enumerate all public functions that delegate to it and how their `method_name` strings map to `PgApi` methods.
- [file] `tests/test_pg_dispatch.py` — How each API function's Postgres branch (`export_markdown`, `import_beliefs`, `sync_agent`, …) is tested with the same `patch("reasons.pg.PgApi")` pattern, and which real behaviors the mocks encode.
- [function] `tests/conftest.py:pg_api` — The real-database counterpart to the mocked tests: `DATABASE_URL` gating, unique `domain_id` isolation, per-table cleanup, and the same call-time import discipline.
- [general] `mock-patch-targeting` — The "patch where it's looked up, not where it's defined" rule: how `patch` resolves dotted targets, `sys.modules` timing effects, and when `create=True` matters.

## Beliefs

- `pg-dispatch-imports-pgapi-per-call` — The `from .pg import PgApi` inside `_pg_dispatch` (reasons/api.py:185) executes on every invocation, so the name is re-read from `reasons.pg` after any active `patch("reasons.pg.PgApi")` has swapped it.
- `reasons-api-lacks-pgapi-attribute` — Because the import is function-local, `reasons.api` has no `PgApi` attribute, and `patch("reasons.api.PgApi")` would raise `AttributeError` today without `create=True`.
- `module-level-import-requires-reasons-api-patch` — If `PgApi` were imported at module scope in api.py, it would be bound into `reasons.api.__dict__` at first import (before any patch), so interception would require `patch("reasons.api.PgApi")`.
- `pg-conninfo-routes-through-pg-dispatch` — When `pg_conninfo` is truthy, `init_db` (reasons/api.py:202) and `ensure_namespace` (:225) return via `_pg_dispatch` before executing any SQLite logic, making `reasons.pg.PgApi` the single patch point for the whole Postgres backend.
- `deferred-import-keeps-psycopg-optional` — api.py imports `reasons.pg` only inside `_pg_dispatch`, and reasons/pg.py:14–18 tolerates a missing psycopg (`psycopg = None`), so the SQLite code path neither imports the pg module nor requires the driver.
