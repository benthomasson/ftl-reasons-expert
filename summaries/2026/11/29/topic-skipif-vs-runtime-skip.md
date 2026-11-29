---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Compare marker-based skips with `pytest.skip` inside a fixture setup and their effects on fixture setup/finalization.

The raw `tests/conftest.py` content is authoritative here. The aggregated search results are unreliable: they report zero matches for `pytest.skip`, `mark.skipif`, and `yield`, but `tests/conftest.py` clearly contains all three at lines 14, 21, and 30. So I’ll explain from the conftest content directly.

## What the code defines

- `tests/conftest.py:9-10` registers a custom `pg` marker, but the skip helper uses built-in `skipif`.
- `tests/conftest.py:13` computes `pg_available = bool(os.environ.get("DATABASE_URL"))` once at import time.
- `tests/conftest.py:14` defines `skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")`.
- `tests/conftest.py:17-39` defines the `pg_api` generator fixture.
- `tests/conftest.py:20-21` calls `pytest.skip("DATABASE_URL not set")` if the fixture is requested while PostgreSQL is unavailable.
- `tests/conftest.py:23-28` imports `PgApi`, constructs it, and calls `api.init_db()`.
- `tests/conftest.py:30` yields the `api` object.
- `tests/conftest.py:32-39` contains post-yield cleanup: rollback, delete rows, commit, and close.

## Marker-based skip behavior

If a test is decorated with `@skip_no_pg`, pytest evaluates the `skipif` condition before the test’s fixture setup. So when `DATABASE_URL` is absent:

- `pg_api` at `tests/conftest.py:17` is never entered.
- The check at `tests/conftest.py:20-21` is never reached.
- `PgApi` is never imported or constructed at `tests/conftest.py:23-28`.
- `yield api` at `tests/conftest.py:30` never executes.
- The cleanup block at `tests/conftest.py:32-39` never executes, because the fixture was never set up.

This is the cleanest path when the marker is applied at test/module/class level: no fixture setup, no finalization, and no database connection attempt.

Caveat: the code defines `skip_no_pg` as a marker object at `tests/conftest.py:14`; it does not show how tests apply it. Applying `skipif` to a fixture function is not the same as applying it to a test, so the intended usage matters.

## `pytest.skip` inside fixture setup

If a test requests `pg_api` and `DATABASE_URL` is absent, pytest enters the fixture setup body:

1. `tests/conftest.py:20-21` raises `Skipped` via `pytest.skip`.
2. The test is reported as skipped.
3. Because the skip occurs before `yield api` at `tests/conftest.py:30`, the generator fixture never yields.
4. Therefore the cleanup block at `tests/conftest.py:32-39` does not run for `pg_api`.
5. No database cleanup is needed for `pg_api` in this specific code, because the skip happens before `PgApi` is imported/constructed at `tests/conftest.py:23-28`.

If `pytest.skip` were raised after resources had been created but before `yield`, that would be dangerous unless those resources were registered for cleanup separately. In this fixture, the early check at line 20 avoids that problem.

Also, if `pg_api` has already successfully yielded and a later fixture skips during the same test setup, pytest will tear down `pg_api` and its post-yield cleanup at `tests/conftest.py:32-39` should run.

## Comparison

| Mechanism | When skip is decided | Does `pg_api` setup run? | Does `pg_api` finalization run? | Main effect |
|---|---|---|---|---|
| `@skip_no_pg` marker from `tests/conftest.py:14` | Before fixture setup for the decorated test | No | No | Avoids entering `pg_api` entirely |
| `pytest.skip` at `tests/conftest.py:20-21` | When `pg_api` fixture is requested and its setup body runs | Yes, enters `pg_api`, then skips before creating `PgApi` | No, because `yield` at line 30 is never reached | Acts as a fixture-level fallback for tests that request `pg_api` without the marker |
| Skip in a later fixture after `pg_api` has yielded | During later fixture setup | `pg_api` setup completed | Yes, cleanup at lines 32-39 runs | Existing `pg_api` resources are cleaned up despite the test being skipped |

The two mechanisms share the same `pg_available` boolean from `tests/conftest.py:13`, so their conditions are consistent. The marker is better for avoiding fixture setup entirely; the in-fixture `pytest.skip` is useful as a defensive fallback if a test forgets the marker.

What is missing from the observations: actual test files showing whether `skip_no_pg` is applied, the exact pytest version, and the fixture dependency graph for tests using `pg_api`. Those determine whether marker-based skips are the primary path or whether the fixture-level skip is the main safety net.

## Topics to Explore

- [file] `tests/conftest.py` — Confirm marker definition, fixture setup order, and cleanup behavior around `skip_no_pg` and `pg_api`.
- [general] `pytest-skip-ordering` — Verify in this project’s pytest version when `skipif` is evaluated relative to fixture setup and teardown.
- [function] `tests/conftest.py:pg_api` — Trace the two paths: marker skip before fixture setup vs. `pytest.skip` inside `pg_api` setup.
- [general] `fixture-finalization` — Understand how pytest tears down already-set-up fixtures when a later fixture skips or errors.
- [file] `pyproject.toml` — Check pytest configuration at lines 33-34 and whether any plugins alter skip or fixture behavior.

## Beliefs

- `skip-no-pg-is-skipif-marker` — `skip_no_pg` at `tests/conftest.py:14` is a `pytest.mark.skipif` marker whose condition depends on `pg_available`.
- `pg-api-skips-before-yield` — `pg_api` calls `pytest.skip` at `tests/conftest.py:20-21` before constructing `PgApi` or reaching `yield api` at line 30.
- `pg-api-finalization-requires-yield` — The cleanup block at `tests/conftest.py:32-39` is only reached after `yield api` at line 30 executes.
- `marker-skip-prevents-pg-api-setup` — A test decorated with `skip_no_pg` and no `DATABASE_URL` is skipped before the `pg_api` fixture body runs.
- `pg-available-is-read-once` — `pg_available` is computed at import time from `DATABASE_URL` at `tests/conftest.py:13`, so changing the environment later in the same pytest process does not change either the marker or fixture guard.
