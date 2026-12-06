---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Compare `try/finally` around `yield` with `request.addfinalizer` for cleanup ordering and readability.

## Observed context

The only concrete fixture shown is `tests/conftest.py:pg_api` (`tests/conftest.py:17-39`). It is a standard yield fixture:

- Setup: `tests/conftest.py:20-28`
- Suspension point: `yield api` at `tests/conftest.py:30`
- Cleanup after yield: `tests/conftest.py:32-39`
  - rollback: line 33
  - delete test data: lines 34-37
  - commit: line 38
  - close: line 39

The observations report no `request.addfinalizer` usages and no `finally` blocks in tests. However, the search results are internally inconsistent: they report zero matches for `yield` and `pytest.fixture` even though `tests/conftest.py` clearly contains both. So treat the search-result absence as unreliable for codebase-wide claims.

## Comparison

### Cleanup ordering

With a yield fixture, pytest runs the code after `yield` during fixture teardown. In `pg_api`, the teardown order is explicit and top-to-bottom:

1. `api.conn.rollback()` at `tests/conftest.py:33`
2. delete rows in the listed tables at `tests/conftest.py:34-37`
3. `api.conn.commit()` at `tests/conftest.py:38`
4. `api.close()` at `tests/conftest.py:39`

This is easy to reason about because it is written in execution order. The weakness is that if an earlier teardown statement raises, later statements are skipped. For example, if the delete loop at lines 34-37 raises, `api.close()` at line 39 will not run.

A `try/finally` around the yield can make cleanup more defensible:

```python
api = PgApi(conninfo, domain_id)
try:
    api.init_db()
    yield api
finally:
    api.close()
```

That protects `api.close()` if `api.init_db()` fails before the yield or if the generator is closed abnormally. But note that a single `finally` block does not automatically guarantee every cleanup step if an earlier statement inside the `finally` raises; you may still need nested `try/finally` or a separate finalizer for `close`.

`request.addfinalizer` uses a different ordering model: finalizers are registered during setup and pytest runs them in reverse order of registration. That is deterministic but requires mentally reversing registration order. It is useful for registering cleanup immediately after acquiring a resource:

```python
api = PgApi(conninfo, domain_id)
request.addfinalizer(api.close)
api.init_db()
yield api
# cleanup test data here
```

That would ensure `api.close()` is called even if `api.init_db()` at `tests/conftest.py:28` raises, because the fixture never reaches the yield and therefore never reaches the post-yield cleanup block.

### Readability

For the current `pg_api` fixture, the yield style is readable and linear: setup above the yield, teardown below it, all in one place.

`request.addfinalizer` can be cleaner when you have multiple independent resources or conditional cleanup, because each resource can register its own finalizer near where it is acquired. The downside is that teardown is no longer in one visual block, and ordering is LIFO rather than top-to-bottom.

A `try/finally` around `yield` improves readability when you want an explicit resource boundary, especially for partial setup failures. But adding `try/finally` everywhere in pytest yield fixtures can be redundant for normal test pass/fail teardown, because pytest already resumes yield fixtures after the test.

### Applied to `pg_api`

The current fixture does not accept a `request` argument (`tests/conftest.py:18`), so using `request.addfinalizer` would require changing the signature to `def pg_api(request):`.

For this fixture, the most important gap is that `api.close()` at `tests/conftest.py:39` is not guaranteed if:

- `api.init_db()` at `tests/conftest.py:28` fails before the yield, or
- any teardown statement at `tests/conftest.py:33-38` fails.

If close must always run, either register `request.addfinalizer(api.close)` immediately after `api = PgApi(...)`, or structure the fixture with a `try/finally` whose `finally` at least closes the API connection.

## Topics to Explore

- [file] `tests/conftest.py` — Inspect the real fixture context and confirm the exact setup/teardown boundaries around `pg_api`.
- [function] `tests/conftest.py:pg_api` — Trace what happens if `init_db()` or any teardown statement raises before `api.close()`.
- [general] `pytest-yield-fixture-teardown` — Learn exactly when pytest resumes a yield fixture and whether test exceptions are thrown into the generator.
- [general] `pytest-addfinalizer-lifo` — Verify finalizer registration and LIFO ordering when mixing `request.addfinalizer` with yield-fixture teardown.
- [general] `fixture-cleanup-failure-handling` — Explore patterns for ensuring connection close runs even if rollback/delete/commit cleanup fails.

## Beliefs

- `pg-api-fixture-uses-yield-teardown` — `tests/conftest.py:pg_api` performs cleanup after `yield api` at line 30 rather than via `request.addfinalizer`.
- `pg-api-cleanup-order-is-explicit` — The current teardown order is rollback, delete, commit, close at `tests/conftest.py:33-39`.
- `pg-api-close-not-guaranteed-on-cleanup-exception` — If rollback/delete/commit at `tests/conftest.py:33-38` raises, `api.close()` at line 39 is skipped.
- `pg-api-close-not-guaranteed-on-init-db-failure` — If `api.init_db()` at `tests/conftest.py:28` raises before the yield, the post-yield cleanup block never runs.
- `request-addfinalizer-requires-request-param` — Converting `pg_api` to use `request.addfinalizer` would require adding a `request` parameter to the fixture signature at `tests/conftest.py:18`.
