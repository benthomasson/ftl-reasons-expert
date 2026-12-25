---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Explains why per-test temporary directories provide isolation and when cleanup occurs.

# Per-Test Temporary Directories: Why They Isolate, and When Cleanup Happens

**TL;DR:** Isolation here comes from *uniqueness, not deletion*. Every test gets a never-before-used directory from pytest's built-in `tmp_path` fixture, so no test can observe another's leftovers — and the artifacts live outside the repository, which `tests/conftest.py` enforces with a session-finish tripwire. Cleanup runs on two clocks: temp files are **not** deleted per-test (pytest lazily garbage-collects old session temp dirs), while shared-database state from the `pg_api` fixture **is** scrubbed immediately at test teardown.

## The mechanism

Two pieces of infrastructure cooperate:

**1. `tests/test_storage.py:13–15`** — a thin fixture derives a database path from `tmp_path`:

```python
@pytest.fixture
def db_path(tmp_path):
    return tmp_path / "test_reasons.db"
```

`tmp_path` is a pytest built-in: a `pathlib.Path` to a fresh, empty, uniquely numbered directory (e.g. `/tmp/pytest-of-<user>/pytest-27/test_premises0/`) created specifically for the test requesting it. Every `TestRoundTrip` test takes `db_path`, so each one builds its `Storage` instance against a file path that has never existed before.

**2. `tests/conftest.py:13–15`** — a written policy plus an enforcement tripwire:

> *"A test must write into its temporary directory, never into the checkout. The run fails when a file or directory appears in the repository root that was not there when it started..."*

The tripwire works in two halves: `pytest_sessionstart` (conftest.py:26–27) snapshots the repo root's entries into `session.config._root_entries_before`; `pytest_sessionfinish` (conftest.py:30–41) recomputes the set via `_root_entries()` and, if anything new appeared (excluding the `_TOOL_ARTEFACTS` whitelist and `.coverage.*` files), prints a red terminal message and forces `session.exitstatus = pytest.ExitCode.TESTS_FAILED` — even if every individual test passed.

## Why this provides isolation

1. **Uniqueness replaces deletion as the isolation mechanism.** Because each test's directory is brand new, no test can read a previous test's `test_reasons.db`. That eliminates order dependence between tests, makes re-runs deterministic, and would make the suite safe under `pytest-xdist` parallel workers — without anyone needing to remember to delete anything.
2. **Artifacts never touch the checkout.** The SQLite file lands under the OS temp dir. If a test instead wrote `test_reasons.db` into the working directory, the `pytest_sessionfinish` diff would catch it and fail the entire run.
3. **The write location is caller-controlled.** The greps found no `tempfile` usage and no default DB path in the library — tests always pass an explicit path to `Storage(db_path)`. The library cannot decide to write somewhere unfortunate; isolation is purely a test-side decision.
4. **Contrast: the PG fixture isolates logically, not physically.** `pg_api` (conftest.py:48–70) shares one PostgreSQL instance across all tests. Isolation comes from a per-test `uuid.uuid4()` `domain_id` (line 57) namespacing every row. SQLite tests get *physical* isolation (separate files); PG tests get *logical* isolation (separate keys in shared tables).

## When cleanup occurs — two clocks

| Artifact | Created | Cleaned up |
|---|---|---|
| `tmp_path` tree, incl. `test_reasons.db` | Per test, by pytest | **Deferred** — pytest prunes old session temp dirs lazily (default: keeps the last 3 base dirs, removes older ones at the start of a later session) |
| SQLite connection | Per test (`Storage(db_path)`) | Per test, explicitly via `store.close()` in each test body |
| PG rows for `domain_id` | Per test | **Immediate** — `pg_api` teardown: rollback → `DELETE ... WHERE domain_id = %s` across the five `rms_*` tables → commit → close |

The key asymmetry: nothing in this repo ever deletes the temp files — the greps found no `rmtree` or `TemporaryDirectory` in the library or tests (with a caveat below). Cleanup of `tmp_path` is pytest's job, and it deliberately *doesn't* happen at test end, so you can inspect a failed test's database afterwards. Isolation doesn't depend on that cleanup happening promptly; it depends on the next run getting a new numbered directory.

## Gaps and caveats in the observations

- **The test-side grep is unreliable.** `grep_temp_dir_usage_in_tests` claims zero matches for `tmp_path|tempfile|...`, yet `tests/test_storage.py:3` imports `tempfile` and line 14 uses `tmp_path`. The grep was presumably mis-scoped or stale — trust the file contents. Consequence: I can't confirm how widely `tmp_path` is used across the rest of the suite.
- **`tests/test_storage.py` lines ~120–154 are unseen.** The `tempfile` and `Path` imports are unused in the visible portion, so they're presumably used in the remainder — possibly a `TemporaryDirectory()` context manager, which would be an *immediate*-cleanup counterexample worth checking.
- **`reasons/storage.py` was not read.** I'm inferring it accepts a path and creates the file on `save()`. Also unknown: whether it uses SQLite WAL mode, which creates `-wal`/`-shm` sidecars next to the DB file — harmless under `tmp_path`, but a hazard if the path ever pointed at the repo.
- **The tripwire only covers the repo root.** `_root_entries()` (conftest.py:21–23) calls `os.listdir(_REPO_ROOT)` — a test writing into a subdirectory (e.g. `reasons/scratch.db`) would evade detection.
- **No pytest config was observed** (pyproject/pytest.ini), so retention defaults (`tmp_path_retention_count = 3`, `tmp_path_retention_policy = "all"`) are assumed, not confirmed.

## Topics to Explore

- [file] `reasons/storage.py` — Verify how `Storage` consumes the path: when the DB file is created, whether WAL mode produces sidecar files, and confirmation that nothing writes outside the given path.
- [function] `tests/conftest.py:pytest_sessionfinish` — The enforcement tripwire: how the root-entry diff, the `_TOOL_ARTEFACTS` whitelist, and the `exitstatus` override turn stray artifacts into a failed session.
- [general] `pytest-tmp-path-retention` — pytest's actual cleanup policy: `tmp_path_retention_count`, `tmp_path_retention_policy`, and `--basetemp` — this is where temp-dir cleanup really happens.
- [file] `tests/test_storage.py` — The unseen lines 120–154, where the `tempfile` import is likely used; check whether it demonstrates immediate cleanup via `TemporaryDirectory`.
- [function] `tests/conftest.py:pg_api` — The contrasting cleanup model: immediate per-test teardown with uuid4-scoped row deletion against a shared PostgreSQL instance.

## Beliefs

- `db_path-derives-from-tmp-path` — The `db_path` fixture in `tests/test_storage.py` returns `tmp_path / "test_reasons.db"`, giving every requesting test a unique, never-before-used SQLite file path outside the repository.
- `stray-root-entries-cause-session-failure` — `pytest_sessionfinish` in `tests/conftest.py` sets `session.exitstatus = pytest.ExitCode.TESTS_FAILED` whenever the repo root contains entries absent at session start, excluding `_TOOL_ARTEFACTS` and `.coverage.*` files.
- `pg_api-deletes-domain-rows-per-test` — The `pg_api` fixture's teardown immediately deletes all rows for its uuid4-generated `domain_id` from the five `rms_*` tables, so PostgreSQL test isolation is logical (per-domain_id), not physical.
- `tmp-dir-cleanup-is-deferred-to-pytest` — No code in the repo removes per-test temp directories; cleanup relies on pytest's lazy retention, which by default keeps the three most recent session base temp dirs and prunes older ones when later sessions start.
- `storage-write-location-is-caller-controlled` — The library contains no tempfile or default-path usage, and tests always pass an explicit path to `Storage`, so the location of test artifacts is decided entirely by the caller.
