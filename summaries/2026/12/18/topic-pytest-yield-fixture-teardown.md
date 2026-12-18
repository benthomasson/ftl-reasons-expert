---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Learn exactly when pytest resumes a yield fixture and whether test exceptions are thrown into the generator.

## Short answer

Pytest resumes a `yield` fixture during **teardown**, after the test call phase has finished, by calling `next()` on the generator and expecting `StopIteration`. It does **not** call `generator.throw(test_exception)`. So a failing test does **not** throw its exception into the fixture generator.

Practical consequences:

- Code after `yield` still runs when the test fails.
- `try/finally` around the `yield` runs its `finally` on test failure.
- A plain `except` around the `yield` will **not** catch test failures.
- If fixture teardown itself fails, pytest reports that as a teardown error; it is not delivered into the generator as the test’s exception.

A simplified pytest model is:

```python
gen = fixture_func()
value = next(gen)      # setup, runs to yield
test(value)            # test passes or fails; pytest records result
next(gen)              # teardown, runs after yield
# pytest expects StopIteration here
```

## Where this matters in this repo

- `tests/conftest.py:49` defines `pg_api`.
  - Setup runs through `yield api` at `tests/conftest.py:61`.
  - Cleanup is at `tests/conftest.py:64-69`.
  - Because it is a default function-scoped yield fixture, pytest resumes it after the test that requested it finishes, even if that test failed.
  - The cleanup is not protected by `try/finally`, so if `api.conn.rollback()` or a `DELETE` fails, later cleanup such as `api.conn.commit()` and `api.close()` will be skipped.

- `tests/test_mcp_server.py:15` defines another fixture, yielding `db_path` at `tests/test_mcp_server.py:24`. It follows the same default pytest yield-fixture lifecycle.

- `tests/test_pubsub.py:17` defines an autouse fixture with `yield` at `tests/test_pubsub.py:19`. Since it has no explicit scope, it is function-scoped and its teardown runs after each test in that module.

- `tests/conftest.py:9` defines `pytest_configure`; `tests/conftest.py:26` defines `pytest_sessionstart`; `tests/conftest.py:30` defines `pytest_sessionfinish`. The observations show no custom `pytest_runtest_*` hook or `addfinalizer` usage that would override pytest’s default fixture finalization.

## Exception behavior in detail

For a yield fixture that has already been set up:

- If the test passes, pytest resumes the generator normally.
- If the test fails, pytest records the call failure and still runs fixture teardown. The generator is resumed normally, not via `throw()`.
- If the fixture cleanup raises, that is a teardown error. It is reported separately from the test call failure.
- If the fixture yields more than once, pytest reports an error.
- If a fixture was never set up because an earlier setup failed, it has no teardown to run.

The observations do not include pytest’s own source or pytest version, so the exact internal method names are from standard pytest behavior rather than this repository. The repository evidence is sufficient to show these fixtures use default pytest fixture teardown, with no custom finalizer hook changing the behavior.

## Topics to Explore

- [function] `tests/conftest.py:pg_api` — Check whether cleanup should be wrapped in `try/finally` so `api.close()` is guaranteed even if rollback, delete, or commit fails.
- [file] `tests/test_pubsub.py` — Inspect the autouse yield fixture and confirm what per-test state it resets.
- [file] `tests/test_mcp_server.py` — Compare the `db_path` yield fixture’s teardown style with `pg_api`.
- [general] `pytest-yield-fixture-teardown` — Read pytest’s `_pytest/fixtures.py` teardown logic, especially `_teardown_yield_fixture`, to confirm `next()` vs `throw()`.
- [general] `fixture-test-outcome-access` — Explore how fixtures can inspect test outcome via `request.node` and `pytest_runtest_makereport` if teardown needs to branch on pass/fail.

## Beliefs

- `pg-api-is-default-function-scoped-yield-fixture` — `tests/conftest.py:pg_api` yields `api` at line 61 and performs cleanup at lines 64-69.
- `pytest-resumes-yield-fixtures-with-next-not-throw` — Pytest finalizes yield fixtures by resuming the generator with `next()` and expecting `StopIteration`, not by throwing test exceptions into it.
- `pg-api-cleanup-runs-after-test-call-regardless-of-test-outcome` — Because pytest runs fixture teardown after the call phase, `pg_api` cleanup starts even when the test fails.
- `pg-api-cleanup-not-finally-protected` — The cleanup sequence in `tests/conftest.py:64-69` is not inside `try/finally`, so an exception before `api.close()` prevents that close from running.
- `no-custom-fixture-finalizer-hooks-observed` — The observed conftest hooks are `pytest_configure`, `pytest_sessionstart`, and `pytest_sessionfinish`; no `pytest_runtest_*` or `addfinalizer` usage appears that would change default yield-fixture finalization.
