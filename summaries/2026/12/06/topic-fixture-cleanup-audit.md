---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Audit the other 54 pytest fixtures for similar setup-before-yield cleanup gaps.

## Audit Result

The requested audit of “the other 54 pytest fixtures” cannot be completed reliably from these observations. The fixture inventory is incomplete and internally inconsistent:

- `list_pytest_fixtures` reports `total_count: 0`, but `tests/conftest.py` visibly contains `@pytest.fixture` at `pg_api` and `tests/test_storage.py` contains `@pytest.fixture` at `db_path`.
- `list_yield_usage` reports `total_count: 0`, but `tests/conftest.py` visibly contains `yield api`.
- Only two fixture definitions are visible in the returned file contents: `tests/conftest.py:pg_api` and `tests/test_storage.py:db_path`.
- `tests/test_pg.py` only returned the first 200 of 1,313 lines, and those 200 lines contain no fixture definitions.

So the only useful conclusion is: **the search/inventory step is broken or scoped incorrectly, and the observations do not expose the 54 fixtures named in the task.**

## Observed Fixture Audit

| Fixture | Lines | Yield? | Setup-before-yield cleanup gap? | Notes |
|---|---:|---|---|---|
| `tests/conftest.py:pg_api` | ~17–39 | Yes, line 30 | **Yes** | `PgApi` is constructed at line 27 and `api.init_db()` is called at line 28 before `yield api` at line 30. If `init_db()` raises, the post-yield cleanup at lines 32–39 never runs, so `api.close()` at line 39 is skipped. |
| `tests/test_storage.py:db_path` | ~13–15 | No | No | It returns `tmp_path / "test_reasons.db"` and delegates cleanup to pytest’s `tmp_path` fixture. No yield-based teardown is present. |
| `tests/test_pg.py` | 1–200 returned | No fixture definitions in slice | Unknown | The returned slice consumes `pg_api` but defines no fixtures. The remaining 1,113 lines were not observed. |

The concrete issue in `pg_api` is this pattern:

```python
api = PgApi(conninfo, domain_id)  # line 27
api.init_db()                     # line 28
yield api                         # line 30

# cleanup only runs if yield was reached
api.conn.rollback()
...
api.close()                       # line 39
```

If `api.init_db()` fails, pytest never reaches the `yield`, so the teardown block is skipped. There is also a secondary teardown-safety gap: if `api.conn.rollback()`, the `DELETE` loop, or `commit()` raises, `api.close()` is skipped because the cleanup body is not wrapped in `try/finally`.

A safer shape would be to register cleanup immediately after resource acquisition, or wrap setup and yield in `try/finally`:

```python
api = PgApi(conninfo, domain_id)
try:
    api.init_db()
    yield api
finally:
    # cleanup, with close guaranteed even if rollback/delete fails
    try:
        api.conn.rollback()
        ...
        api.conn.commit()
    finally:
        api.close()
```

## Missing Information

To actually audit the other 54 fixtures, we need:

- A corrected fixture inventory across all test files, including `tests/test_pg.py` beyond line 200.
- A corrected search for `yield`.
- Full contents of every test file that defines fixtures.
- Accurate line-numbered search results for `addfinalizer`, `request.addfinalizer`, `try/finally`, context managers, and teardown helpers.
- A clear definition of “setup-before-yield cleanup gap”: whether it means setup failure before `yield`, teardown failure after `yield`, or both.

## Recommended Audit Procedure

For each fixture:

1. Determine whether it uses `yield`.
2. If it does not use `yield`, check whether it still acquires a resource manually that needs cleanup.
3. For yield fixtures, list every resource acquired before `yield`.
4. Check whether setup failure before `yield` leaves that resource unclosed.
5. Check whether cleanup after `yield` is protected by `try/finally` so `close()` is guaranteed.
6. Prefer `request.addfinalizer()` immediately after acquisition, or a `try/finally` around setup and yield.

## Topics to Explore

- [file] `tests/conftest.py` — Contains the fully visible `pg_api` yield fixture and its cleanup path.
- [function] `tests/conftest.py:pg_api` — Inspect setup-failure and teardown-failure behavior around `api.init_db()` and `api.close()`.
- [file] `tests/test_pg.py` — Only 200 of 1,313 lines were observed; the remaining file may contain fixture definitions or fixture usage patterns.
- [general] `pytest-fixture-inventory` — Rerun fixture and yield searches across the full test tree; the current zero-count results are false negatives.
- [general] `setup-before-yield-audit-pattern` — Apply a consistent checklist for resources acquired before `yield` and cleanup guaranteed after `yield`.

## Beliefs

- `fixture-search-is-incomplete` — The `@pytest\.fixture` search reports zero matches despite `tests/conftest.py` and `tests/test_storage.py` containing fixture decorators.
- `pg-api-allocates-before-yield` — `tests/conftest.py:pg_api` constructs `PgApi` and calls `init_db()` before `yield`, so a setup exception before `yield` bypasses post-yield cleanup.
- `pg-api-cleanup-not-exception-safe` — In `tests/conftest.py:pg_api`, `api.close()` runs only after rollback and DELETE/commit succeed, so a teardown exception skips close.
- `db-path-has-no-yield-cleanup` — `tests/test_storage.py:db_path` returns a path from `tmp_path` and has no yield-based teardown.
- `other-fixtures-not-observable` — The observations expose only two fixture definitions, not the 54 fixtures named in the task.
