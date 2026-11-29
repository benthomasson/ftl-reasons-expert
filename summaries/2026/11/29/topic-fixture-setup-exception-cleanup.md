---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Explore `request.addfinalizer` and `try/finally` for cleanup when setup fails before `yield`.

## Explanation

The current `pg_api` fixture in `tests/conftest.py` is a yield fixture:

- `@pytest.fixture` at `tests/conftest.py:17`
- `def pg_api():` at `tests/conftest.py:18`
- setup before yield:
  - `api = PgApi(conninfo, domain_id)` at `tests/conftest.py:27`
  - `api.init_db()` at `tests/conftest.py:28`
- `yield api` at `tests/conftest.py:30`
- teardown after yield:
  - rollback, delete rows, commit, close at `tests/conftest.py:32-39`

The key cleanup problem is this: with a plain yield fixture, the code after `yield` is only reached if fixture setup successfully reaches the `yield`. If `PgApi(...)` or `api.init_db()` raises before line 30, the teardown block at lines 32-39 does not run. That can leave a connection or partial database state behind.

The observations show no existing mitigation:

- `find_addfinalizer_usage` found `0` matches.
- `find_request_fixture_usage` found `0` matches.
- `find_try_finally_in_tests` found `0` `try:` matches.
- `find_pytest_fixtures` reports `54` pytest fixtures, but only `tests/conftest.py` is shown in full.

So this codebase currently does not demonstrate either `request.addfinalizer` or `try/finally` cleanup for setup failure before `yield`.

One caveat: `find_yield_fixtures_in_conftest` reports `0` matches for `yield`, but `tests/conftest.py` line 30 clearly contains `yield api`. That search result appears inconsistent; the file content is the useful evidence here.

### `request.addfinalizer` pattern

`request.addfinalizer` lets a fixture register cleanup as soon as a resource exists, before risky setup continues. Pytest will run registered finalizers during teardown, including when setup fails after the finalizer was registered.

For `pg_api`, the shape would be roughly:

```python
@pytest.fixture
def pg_api(request):
    ...
    api = PgApi(conninfo, domain_id)

    def cleanup():
        api.conn.rollback()
        with api.conn.cursor() as cur:
            for table in (...):
                cur.execute(...)
        api.conn.commit()
        api.close()

    request.addfinalizer(cleanup)
    api.init_db()
    yield api
```

Important ordering: register the finalizer after `api = PgApi(...)` but before `api.init_db()`. If `init_db()` fails, pytest can still run `cleanup`. If the `PgApi(...)` constructor itself fails after opening a connection, this pattern cannot clean it up because `api` was never assigned; the constructor/factory must handle its own partial-resource cleanup.

### `try/finally` pattern

A plain Python `try/finally` around setup and `yield` also protects against setup failure after `api` exists:

```python
@pytest.fixture
def pg_api():
    ...
    api = None
    try:
        api = PgApi(conninfo, domain_id)
        api.init_db()
        yield api
    finally:
        if api is not None:
            api.conn.rollback()
            with api.conn.cursor() as cur:
                ...
            api.conn.commit()
            api.close()
```

If `api.init_db()` raises, the fixture never reaches `yield`, but the `finally` block still runs and can close the connection. This is simpler than `request.addfinalizer` for a single locally scoped resource. `request.addfinalizer` is often better when multiple resources are acquired and each needs cleanup registered independently, or when you want pytest's finalizer stack to manage ordering.

The practical rule for `tests/conftest.py:pg_api` is: acquire the `PgApi` instance, immediately register or wrap cleanup, then run `api.init_db()` before yielding.

## Topics to Explore

- [file] `tests/conftest.py` — Inspect the `pg_api` fixture and its setup/teardown boundary around lines 27-39.
- [function] `tests/conftest.py:pg_api` — Focus on the failure path where `PgApi(...)` or `api.init_db()` raises before `yield api`.
- [general] `pytest-addfinalizer-setup-failure` — Confirm pytest behavior for finalizers registered before a fixture setup failure.
- [general] `yield-fixture-try-finally` — Compare `try/finally` around `yield` with `request.addfinalizer` for cleanup ordering and readability.
- [general] `fixture-cleanup-audit` — Audit the other 54 pytest fixtures for similar setup-before-yield cleanup gaps.

## Beliefs

- `pg-api-setup-precedes-yield` — `tests/conftest.py:pg_api` calls `PgApi(...)` and `api.init_db()` before `yield api` at lines 27-30.
- `pg-api-teardown-is-after-yield` — The cleanup block in `tests/conftest.py:pg_api` is at lines 32-39, after `yield api`, so it is not reached if setup fails before line 30.
- `addfinalizer-is-unused` — The observed codebase has `0` `addfinalizer` matches.
- `request-fixture-is-unused` — The observed codebase has `0` `request` matches.
- `try-finally-is-unused-in-tests` — The observed test code has `0` `try:` matches.
