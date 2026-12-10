---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Use `MagicMock(spec=PgApi)` or `create_autospec(PgApi)` so tests fail when dispatch targets are missing from the real class.

## Why `MagicMock(spec=PgApi)` / `create_autospec(PgApi)` matters here

### The current pattern is silently permissive

In `tests/test_pg_dispatch.py:20-27`, the test does:

```python
mock_pg = MagicMock()
mock_pg.get_status.return_value = {"total": 5}
with patch("reasons.pg.PgApi") as MockPgApi:
    MockPgApi.return_value.__enter__ = MagicMock(return_value=mock_pg)
    MockPgApi.return_value.__exit__ = MagicMock(return_value=False)
    result = _pg_dispatch("postgresql://...", "proj-1", "get_status")
```

The third argument to `_pg_dispatch` is a **string** (`"get_status"` at line 26, `"show_node"` at line 36). Whatever `_pg_dispatch` does with it — most plausibly `getattr(pg, name)(**kwargs)` — a plain `MagicMock` answers **any** `getattr` with an auto-created child mock. So if `PgApi` never had a `get_status` or `show_node` method, these tests would still pass. The mock is not a safety net; it's a rubber stamp.

### What `spec=` and `create_autospec` change

- `MagicMock(spec=PgApi)` restricts attribute access to names that exist on the real class. Accessing `mock_pg.some_typo` raises `AttributeError` — causing the test to fail the same way production would.
- `create_autospec(PgApi)` goes further: it also copies method signatures, so it validates the constructor args `(conninfo, domain_id)` and each method's kwargs. In `test_dispatch_passes_kwargs` (line 37) the assertion is `mock_pg.show_node.assert_called_once_with(node_id="a")`. With `spec=` only, that call succeeds even if the real `show_node` takes a different kwarg name; with `create_autospec`, it fails.

Together, spec/autospec turn the dispatch tests into **contract tests against the real `PgApi`** — exactly the goal.

### Applying it in this codebase

1. `PgApi` is defined at `reasons/pg.py:98`. Import it in the test module (or capture it via the patch target) so the spec refers to the *real* class.
2. Replace the bare `MagicMock()` with `MagicMock(spec=PgApi)`.
3. For stronger checks, use `create_autospec(PgApi)` and wire `__enter__`/`__exit__` on the result — `PgApi` defines `__enter__`/`__exit__` at ~`reasons/pg.py:112-120`, so they are part of the spec and won't be rejected.
4. Keep patching `reasons.pg.PgApi`. `reasons/api.py:186` does `from .pg import PgApi` **inside** `_pg_dispatch` (the snippet shows it indented with 8 spaces), so the patched attribute is picked up at call time. Taking the spec from the same `PgApi` symbol the runtime uses keeps mock and production in sync. (If the import had been module-level, the test would need to patch `reasons.api.PgApi` instead; that nuance is worth verifying.)

### Caveats from the observations

- `find_mock_usage_in_tests` returned `0` matches despite `MagicMock`/`patch` being visible in the test file — that search result is unreliable.
- `find_dispatch_implementation` also returned no matches, so the body of `_pg_dispatch` (the exact `getattr`/method-map mechanism) is not shown. The string-argument signature and the two tests strongly imply name lookup, but this should be confirmed before quoting it as fact.
- Only the first 300 of 3738 lines of `reasons/pg.py` were returned, so we can't verify that `get_status` and `show_node` actually exist on `PgApi`. Ironically, that's the very gap the recommendation closes: with the current bare mock, the test suite cannot tell us either way.

## Topics to Explore

- [file] `reasons/pg.py` — Full class definition to confirm `get_status` and `show_node` (and their signatures) actually exist on `PgApi`; use `dir(PgApi)` to enumerate.
- [function] `reasons/api.py:_pg_dispatch` — Read the exact dispatch logic to confirm whether it uses `getattr(pg, method_name)` or an explicit method map; this determines how `spec=` will fail (AttributeError vs. KeyError).
- [file] `tests/test_pg_dispatch.py` — Update the ~10 bare `MagicMock()` sites to `MagicMock(spec=PgApi)` or `create_autospec(PgApi)` and observe which tests now break (the breakage localizes missing methods).
- [general] `mock-spec-vs-autospec` — Understand the precise difference: `spec=` restricts membership only; `create_autospec` also enforces signatures on the class, methods, and callable attributes.
- [general] `patch-target-selection` — Why `reasons.pg.PgApi` works given the call-time import at `reasons/api.py:186`, and when a module-level import would require patching `reasons.api.PgApi` instead.

## Beliefs

- `pgapi-defined-in-reasons-pg` — `PgApi` is defined once, at `reasons/pg.py:98`.
- `pgapi-implements-context-manager` — `PgApi` defines `__enter__` and `__exit__`, so `spec=PgApi`-based mocks will permit manual wiring of those dunders.
- `tests-patch-reasons-pg-pgapi` — All 90 `PgApi` references in tests target `reasons.pg.PgApi` via `patch(...)`, not `reasons.api.PgApi`.
- `api-imports-pgapi-indented` — `reasons/api.py:186` imports `PgApi` with 8-space indentation, indicating the import occurs inside `_pg_dispatch` at call time rather than at module scope.
- `dispatch-invoked-by-string-name` — `_pg_dispatch` is called with string method names (`"get_status"`, `"show_node"`) in `tests/test_pg_dispatch.py:26,36`, so dispatch resolves methods by name at runtime.
- `bare-magicmock-hides-missing-methods` — Because `MagicMock()` auto-creates arbitrary attributes, the dispatch tests cannot currently detect methods missing from the real `PgApi`.
