---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: tests/conftest.py

# `tests/conftest.py` — Shared Test Fixtures & Repository Hygiene Guard

## 1. Purpose

`tests/conftest.py` is pytest's automatic per-directory plugin. Pytest imports it before collecting any test under `tests/`, so everything defined here is globally available to every test module in that tree without an explicit import.

It owns **three distinct responsibilities**:

1. **Marker registration** — declares the `pg` marker so tests can be selected/deselected with `pytest -m pg` without `PytestUnknownMarkWarning`.
2. **A whole-suite hygiene guard** — verifies that the test run did not leak files into the repository root (a "tests must not pollute the checkout" invariant).
3. **The `pg_api` fixture** — boots a real `PgApi` against PostgreSQL with an isolated, uniquely-named domain, and tears it down afterwards. Gated on `DATABASE_URL`.

Notably it contains **no generic fixtures** (`tmp_path`-style helpers, `client`, fixtures for the in-memory storage backend, etc.). Those, if any, live in the individual test modules. This file is deliberately narrow.

---

## 2. Key Components

### `pytest_configure(config)` — marker declaration

```python
config.addinivalue_line("markers", "pg: requires PostgreSQL (set DATABASE_URL)")
```

Called once per session during plugin configuration. Registers the string form of the marker. Consumers can now write `@pytest.mark.pg` and use `-m pg` / `-m "not pg"`.

### `_REPO_ROOT` and `_TOOL_ARTEFACTS` — constants

```python
_REPO_ROOT = os.path.dirname(os.path.dirname(os.path.abspath(__file__)))
_TOOL_ARTEFACTS = {".pytest_cache", "__pycache__", ".venv", "uv.lock",
                   ".coverage", "coverage.xml", "htmlcov"}
```

- `_REPO_ROOT` walks up two levels from `tests/conftest.py`, so it resolves to `<checkout>/` **independent of the process CWD**. This matters because tests may `monkeypatch.chdir()` or `os.chdir()` into temp dirs; a CWD-relative check would be meaningless.
- `_TOOL_ARTEFACTS` is a **set** (O(1) membership) listing files/dirs that the test toolchain itself creates at the root: pytest cache, bytecode, virtualenv, `uv.lock`, coverage outputs and the `htmlcov/` report directory. Anything else new at the root is treated as a leak.

### `_root_entries()` — snapshot helper

```python
def _root_entries():
    return {name for name in os.listdir(_REPO_ROOT)
            if name not in _TOOL_ARTEFACTS and not name.startswith(".coverage.")}
```

Returns a **set of root entry names** with the allow-list applied. The additional `not name.startswith(".coverage.")` filters per-process coverage data files, which coverage.py names `.coverage.<host>.<pid>.<random>` and which are not enumerable in the static set.

### `pytest_sessionstart(session)` — baseline

```python
session.config._root_entries_before = _root_entries()
```

Stores the pre-run snapshot as an ad-hoc attribute on the `Config` object. There is no typed container for this — it's the standard pytest idiom for stashing session-scoped state from a hook.

### `pytest_sessionfinish(session, exitstatus)` — verification and forced failure

```python
before = getattr(session.config, "_root_entries_before", None)
if before is None:
    return
new = sorted(_root_entries() - before)
if new:
    reporter = session.config.pluginmanager.get_plugin("terminalreporter")
    ...
    session.exitstatus = pytest.ExitCode.TESTS_FAILED
```

Three behaviours worth calling out:

- **`before is None` guard** — if `pytest_sessionstart` never ran (e.g. the plugin was loaded late, or an unusual entry point), the check is silently skipped rather than raising `AttributeError`.
- **`sorted(...)`** — converts the set difference to a deterministic list so the failure message is stable across runs. `-` on sets gives *newly added* names only; deletions are not flagged.
- **`session.exitstatus` is overwritten** — this is a *hard* failure of the process exit code, not a warning. A fully green test suite will still exit non-zero if a test wrote into the root.

The `terminalreporter` lookup is intentionally optional: under a non-terminal reporter (some CI wrappers, custom plugins, or JSON reporters) it may be absent, in which case the message is dropped but the exit code is still flipped. That is a deliberate trade: the *enforcement* is unconditional, the *human-readable diagnostic* is best-effort.

### `pg_available` and `skip_no_pg` — availability gate

```python
pg_available = bool(os.environ.get("DATABASE_URL"))
skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")
```

`pg_available` is evaluated **at import time**, i.e. once at collection. Mutating `os.environ["DATABASE_URL"]` inside a test will not make `pg_available` true.

`skip_no_pg` is an exported, ready-to-apply marker: test modules do `@skip_no_pg` (or `pytestmark = skip_no_pg`) on PG-dependent tests. It exists *alongside* the `pg` marker — `pg` is for **selection**, `skip_no_pg` is for **automatic skipping**. They are complementary, not redundant.

### `pg_api` fixture — the only actual fixture here

```python
@pytest.fixture
def pg_api():
    if not pg_available:
        pytest.skip("DATABASE_URL not set")

    from reasons.pg import PgApi

    conninfo = os.environ["DATABASE_URL"]
    domain_id = str(uuid.uuid4())
    api = PgApi(conninfo, domain_id)
    api.init_db()

    yield api

    api.conn.rollback()
    with api.conn.cursor() as cur:
        for table in ("rms_propagation_log", "rms_justifications",
                      "rms_nogoods", "rms_network_meta", "rms_nodes"):
            cur.execute(f"DELETE FROM {table} WHERE domain_id = %s", (domain_id,))
    api.conn.commit()
    api.close()
```

Contract: **yields a live `PgApi` whose schema is initialized and whose `domain_id` is a fresh `uuid4`**. Everything the test writes is scoped to that domain id; teardown deletes exactly those rows.

Key details:

- **Lazy `PgApi` import.** `from reasons.pg import PgApi` is *inside* the function, not at module top. This means `conftest.py` — and therefore the entire test collection — does not import the Postgres driver stack (`psycopg`, connection pools, etc.) unless a test actually requests this fixture. This keeps the fast, DB-free test run fast and avoids an import-time failure for developers who have no libpq installed.
- **`uuid.uuid4()` domain per fixture invocation.** Even when many workers/developers share one database, no two fixture instances collide. There is no truncation, no shared `test` domain, and no need for a mutex.
- **Function scope** (default). A new `PgApi`, a new TCP connection, and `init_db()` run per test that uses it — correct isolation, at the cost of connection setup per test.
- **`api.conn.rollback()` first.** If a test raised inside an open transaction, PostgreSQL puts the session in the `current transaction is aborted` state, where *every* subsequent statement (including the `DELETE`s) fails with `25P02`. The rollback clears that state before cleanup. This is the single most important line in the teardown.
- **Delete ordering** `rms_propagation_log → rms_justifications → rms_nogoods → rms_network_meta → rms_nodes` is child-tables-first, so foreign-key `ON DELETE` semantics (including `RESTRICT`/`NO ACTION`) are satisfied.
- **Table names via f-string, values via `%s`.** The f-string is safe only because the table tuple is a hard-coded literal; the *value* (`domain_id`) is parameterized. Do not copy this pattern to user-controlled identifiers.
- **No `try/finally`.** This works because `yield` inside a fixture already gives teardown-on-exception semantics — pytest resumes the generator during teardown even when the test body raised. The cleanup itself is unprotected: if a `DELETE` fails, the error propagates and the test is reported as an error during teardown.

---

## 3. Patterns

- **Pytest hook + fixture duality** — the file uses both the *hook* protocol (`pytest_configure`, `pytest_sessionstart`, `pytest_sessionfinish`) and the *fixture* protocol (`@pytest.fixture`) in one place, which is exactly what `conftest.py` is for.
- **Generator fixture with yield** — setup / `yield` / teardown, pytest's canonical resource-management idiom; teardown runs regardless of test outcome.
- **Ad-hoc attribute on `Config`** (`config._root_entries_before`) — standard pytest state-passing between session hooks.
- **Deferred/lazy import** to keep module import cheap and optional-dependency-safe.
- **Allow-list filtering** with an explicit tool-artefact set plus a prefix rule for `.coverage.*`.
- **Environment-driven test gating** (`DATABASE_URL` → skip) — the suite degrades gracefully rather than failing on machines without Postgres.
- **Per-test unique namespace** (`uuid4` domain) — isolation by partitioning rather than by transactional rollback, which is the more robust choice when the code under test itself commits.

---

## 4. Dependencies

**Imports (outbound):**
- `os` — env var read, path computation, `listdir`.
- `uuid` — `uuid4()` for domain isolation.
- `pytest` — hooks, `fixture`, `mark`, `mark.skipif`, `skip`, `ExitCode`.
- `reasons.pg.PgApi` — **lazily**, inside `pg_api` only. Note the repo has a parallel `reasons_lib/pg.py`; this fixture pins to the `reasons` package.

**Imported by (inbound):**
- Per the provided graph, `tests/test_pg.py` is the only direct consumer. But pytest *implicitly* applies this file to **every** module under `tests/` — the root-hygiene hooks and the `pg` marker registration affect all ~70 test modules regardless of the static import graph. Treat the "imported by" list as describing *fixture usage*, not *effect*.

---

## 5. Flow

```
pytest start
  ├─ pytest_configure(config)          → register "pg" marker
  ├─ pytest_sessionstart(session)      → snapshot root entries into config
  │
  ├─ collection / execution
  │    └─ test requests pg_api
  │         ├─ pg_available? no  → pytest.skip()
  │         ├─ import PgApi (first time only)
  │         ├─ uuid4() → domain_id
  │         ├─ PgApi(conninfo, domain_id); init_db()
  │         ├─ yield api  ─────► test body runs
  │         └─ teardown: rollback → DELETE 5 tables by domain_id → commit → close
  │
  └─ pytest_sessionfinish(session, exitstatus)
       ├─ before is None? → return
       ├─ new = _root_entries() - before
       └─ if new: red terminal line + session.exitstatus = TESTS_FAILED
```

Data transformation is minimal: environment string → `PgApi` instance → a set of table names deleted per `domain_id`; filesystem listing → set difference → sorted list → exit code.

---

## 6. Invariants

1. **The repository root must not change during a test run (modulo the allow-list).** Enforced by `pytest_sessionfinish`, which *overwrites* `session.exitstatus` regardless of whether tests passed.
2. **`_REPO_ROOT` is CWD-independent.** Resolved from `__file__`; no test can dodge the check by changing directory.
3. **PG tests must not run (silently skip) without `DATABASE_URL`.** Enforced twice: `skip_no_pg` for decorator use, and the in-fixture `pytest.skip` for direct fixture request. The check is evaluated once, at import.
4. **No two `pg_api` invocations share a `domain_id`.** Guaranteed by `uuid4()` per call.
5. **Cleanup is domain-scoped, never global.** Only `DELETE ... WHERE domain_id = %s` — no `TRUNCATE`, no unfiltered delete. Safe against a shared developer/CI database.
6. **Teardown always starts from a clean transaction state.** `api.conn.rollback()` precedes any `DELETE`.
7. **Deletion respects FK ordering** — child tables before `rms_nodes`.
8. **`pg` marker name is stable.** Changing the string breaks `-m pg` selectors in CI workflows.

---

## 7. Error Handling

| Situation | Behaviour |
|---|---|
| `DATABASE_URL` unset | `pg_api` calls `pytest.skip()` — reported as *skipped*, not failed. `skip_no_pg` does the same for decorated tests. |
| `PgApi` import fails (missing driver) | Only surfaces when a test requests the fixture, not at collection. Error during fixture setup. |
| `api.init_db()` raises | Setup error; test reported as **error**, body never runs, teardown never begins (no `yield` reached). |
| Test raises mid-transaction | Generator fixture resumes at teardown; `api.conn.rollback()` restores a usable session, `DELETE`s succeed. |
| A `DELETE`/`commit` in teardown raises | Propagates; test reported as error in teardown. **Not** swallowed. |
| `pytest_sessionstart` never ran | `before is None` → hygiene check silently no-ops. |
| `terminalreporter` plugin absent | Message suppressed, `session.exitstatus` still set to `TESTS_FAILED`. |
| Root polluted | Run fails with `tests left new entries in the repository root: <sorted names>` written in red. |

The consistent philosophy: **be silent only about diagnostics, never about enforcement**; and **fail loudly in teardown rather than leak state**.

---

## Topics to Explore

- [file] `reasons/pg.py` — The `PgApi` class used by `pg_api`: `init_db()`, the `conn` attribute, the `rms_*` schema, and whether `domain_id` is a first-class column on every table.
- [file] `tests/test_pg.py` — The only static consumer; shows the intended usage shape of the `pg_api` fixture and whether tests rely on in-transaction rollback vs. committed writes.
- [general] `reasons-vs-reasons_lib-duplication` — The repo ships two near-parallel module trees (`reasons/` and `reasons_lib/`, 30+ files each, same names); `conftest.py` imports from `reasons`. Which is canonical, and does the test suite exercise the other?
- [general] `pytest-xdist-and-session-hooks` — If the suite is ever parallelized, `pytest_sessionstart`/`finish` fire per worker, and the root-hygiene diff becomes racy (one worker's artefact may be another's baseline). Worth verifying before enabling `-n auto`.
- [general] `test-hygiene-guard-false-positives` — The allow-list is static; any new tool that writes to the root (e.g. `.ruff_cache`, `.mypy_cache`, `dist/`, `*.egg-info`) will fail the whole suite. Understanding the intended update procedure matters for contributors.
- [function] `tests/conftest.py:pg_api` — The rollback-then-delete teardown is subtle; a refactor to `try/finally` or to transactional rollback would change failure semantics.

---

## Beliefs

- `pg-tests-require-database-url` — Every PostgreSQL test is gated on the `DATABASE_URL` environment variable; without it tests are skipped, never failed.
- `pg-api-fixture-isolates-by-domain-id` — Each `pg_api` fixture invocation allocates a fresh `uuid4()` `domain_id` and tears down by deleting only rows matching that id, never truncating tables.
- `conftest-enforces-clean-repo-root` — `pytest_sessionfinish` sets `session.exitstatus = pytest.ExitCode.TESTS_FAILED` when new non-artefact entries appear in the repository root, so a leaky test can fail an otherwise-green run.
- `pg-cleanup-rolls-back-before-deleting` — `api.conn.rollback()` runs before the teardown `DELETE`s specifically to clear an aborted transaction so cleanup does not fail with Postgres error `25P02`.
- `pg-api-fixture-imports-pgapi-lazily` — `reasons.pg.PgApi` is imported inside the fixture body, not at module scope, so collecting the test suite does not require the Postgres driver to be installed.
- `pg-cleanup-deletes-children-before-parents` — Table deletion order (`rms_propagation_log` → `rms_justifications` → `rms_nogoods` → `rms_network_meta` → `rms_nodes`) respects foreign-key dependencies.
- `pg-marker-and-skip-marker-are-distinct` — The `pg` marker is registered for test *selection* via `-m`, while `skip_no_pg` is a separate `skipif` marker for automatic *skipping*; they serve different purposes.
