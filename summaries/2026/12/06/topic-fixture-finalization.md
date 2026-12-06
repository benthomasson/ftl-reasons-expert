---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Understand how pytest tears down already-set-up fixtures when a later fixture skips or errors.

## How pytest unwinds fixture setup

Pytest sets up fixtures in dependency/request order. For a `yield` fixture, the fixture is considered successfully set up only when execution reaches the `yield`; at that point pytest records the code after the `yield` as the fixture’s finalizer/teardown.

When a later fixture skips or errors during setup, pytest unwinds the fixture setup stack:

1. Fixtures that were already fully set up get finalized.
2. Finalization runs in reverse setup order, i.e. LIFO.
3. The fixture that skipped/errored only gets its own post-`yield` teardown if it had already reached its `yield`.
4. If that fixture skips or raises before `yield`, its own post-`yield` block is not registered/run, though any fixtures it already caused to be set up are still finalized.
5. Scope matters: function-scoped fixtures are torn down at the end of that test’s setup/teardown cycle; session/module/class fixtures wait until their scope ends.

This is true for both `pytest.skip(...)` and an exception during fixture setup: pytest still runs finalizers for already-set-up fixtures, then reports the test as skipped or errored.

## What this means in this repo

The only fixture shown in the observations is `pg_api` in `tests/conftest.py`.

- `pg_api` is declared at `tests/conftest.py` around line 17 and is a `yield` fixture.
- It yields at line 30: `yield api`.
- The cleanup block after the yield is lines 32–39: rollback, delete rows for the unique `domain_id`, commit, and close.
- Therefore, if `pg_api` successfully reaches line 30 and a later fixture skips or errors, pytest will run the cleanup block at lines 32–39 during finalization.
- If `DATABASE_URL` is missing, `pg_api` calls `pytest.skip(...)` at lines 20–21 before constructing `PgApi` and before the `yield`. In that case, lines 32–39 never run because the fixture never reached its yield. That is fine here because no `PgApi`/connection was created yet.
- `skip_no_pg` at line 14 is a `skipif` mark. If it is applied to a test, pytest can skip before fixture setup, so `pg_api` may never be set up at all.
- `pytest_configure` at lines 9–10 only registers the `pg` marker; it does not affect fixture teardown.
- `pg_api` has no explicit `scope=`, so it uses pytest’s default function scope.

A caveat: if `api.init_db()` at line 28 raises after `api = PgApi(...)` at line 27 but before `yield api` at line 30, the cleanup block at lines 32–39 will not run. Pytest will finalize already-set-up dependencies, but this fixture’s own post-yield cleanup is not registered yet.

## What is missing from the observations

The observations do not include any test module that actually requests `pg_api`, nor any later fixture that skips or errors. So I can explain the general pytest behavior and apply it to `pg_api`, but I cannot point to a concrete test case in this repo that exercises “later fixture skips/errors.” The search results for skip/yield/finalizer patterns also appear incomplete because `tests/conftest.py` clearly contains both `pytest.skip` and `yield`.

## Topics to Explore

- [file] `tests/conftest.py` — Contains the `pg_api` yield fixture and its cleanup block; inspect lines 17–39 closely.
- [function] `tests/conftest.py:pg_api` — Verify the difference between skipping at lines 20–21 before yield and having a later fixture skip/error after line 30.
- [general] `pytest-fixture-finalization-order` — Learn how pytest finalizers are stored and run LIFO across fixture scopes.
- [general] `pytest-skipif-vs-fixture-skip` — Understand why mark-based skips can happen before fixture setup, while `pytest.skip` inside a fixture happens during setup.
- [repo] `tests` — Look for tests that request `pg_api` and any later fixture that can skip or error; those are not present in the provided observations.

## Beliefs

- `pg-api-is-a-yield-fixture` — `pg_api` in `tests/conftest.py` uses `yield api` at line 30, so its cleanup code is registered only after setup reaches that yield.
- `pg-api-cleanup-runs-after-later-fixture-skip-or-error` — If `pg_api` yields and a later fixture skips or errors, pytest runs `pg_api`’s post-yield cleanup at lines 32–39.
- `pg-api-skip-before-yield-prevents-own-cleanup` — When `DATABASE_URL` is unset, `pg_api` skips at lines 20–21 before constructing `PgApi`, so its post-yield cleanup does not run.
- `pg-api-is-function-scoped-by-default` — The `@pytest.fixture` at `tests/conftest.py` around line 17 does not specify `scope`, so `pg_api` uses pytest’s default function scope.
- `pytest-configure-has-no-teardown-role` — `pytest_configure` at lines 9–10 only registers the `pg` marker and does not add fixture finalization behavior.
