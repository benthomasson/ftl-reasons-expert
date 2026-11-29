---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Explains setup/yield/teardown semantics and how setup, test, and teardown failures are reported.

# Setup / `yield` / Teardown Semantics and Failure Reporting

## 1. What the pytest configuration actually sets

`pyproject.toml` (`[tool.pytest.ini_options]`, near the end of the file, lines ~35) only defines:

```toml
testpaths = ["tests"]
```

There is **no** `--strict-markers`, no `xfail_strict`, no `--tb=...` setting, no custom `pytest_runtest_makereport` hook, and no `addopts`. This means every test file is auto-collected from `tests/`, and all setup/teardown failure semantics come from **pytest's defaults**, not from project configuration.

`tests/conftest.py` adds only two things at the pytest level:
- `pytest_configure` registers the `pg` marker (lines 8–9) so `@pytest.mark.pg` doesn't trigger warnings.
- `skip_no_pg` (line ~13) wraps `pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")` for class-/module-level skipping.

There is no `session`- or `module`-scoped fixture in the observations, so `pg_api` and every other fixture default to **function scope**.

---

## 2. Fixture styles observed

The codebase uses three setup/teardown styles:

### (a) Return-only fixtures (setup, no teardown)

The vast majority of `@pytest.fixture` hits are one-shot factories that `return` a value without an explicit teardown:

- `tests/test_access_tags.py:10`
- `tests/test_derive.py:25, 32, 43`
- `tests/test_import_agent.py:38, 45`
- `tests/test_nogood_id.py:17`
- `tests/test_pubsub.py:17` — note this one is `@pytest.fixture(autouse=True)`, so it runs for every test in the module automatically.

In pytest, a return-only fixture has **no post-test phase**; whatever the fixture allocated is released only through garbage collection or through whatever the returned object itself does (e.g. `tmp_path` is provided by pytest and cleaned by pytest, not by the fixture).

### (b) Yield-based fixtures (setup + teardown)

The only concrete example in the observations is `pg_api` in `tests/conftest.py` (decorator at line 17):

```python
@pytest.fixture
def pg_api():
    """Provide a PgApi instance with a unique domain_id, cleaned up after test."""
    if not pg_available:                 # line ~19
        pytest.skip("DATABASE_URL not set")

    from reasons.pg import PgApi         # line ~22
    conninfo = os.environ["DATABASE_URL"]
    domain_id = str(uuid.uuid4())
    api = PgApi(conninfo, domain_id)
    api.init_db()                        # line ~27

    yield api                            # line ~29

    api.conn.rollback()                  # line ~32
    with api.conn.cursor() as cur:
        for table in ("rms_propagation_log", "rms_justifications",
                      "rms_nogoods", "rms_network_meta", "rms_nodes"):
            cur.execute(f"DELETE FROM {table} WHERE domain_id = %s", (domain_id,))
    api.conn.commit()
    api.close()
```

Semantics:

1. **Setup** — everything before `yield` runs *before* the test function. It may `pytest.skip(...)` (line ~19) if `DATABASE_URL` is absent; a skip during setup is reported as **Skipped**, and the post-`yield` teardown block is **not** executed.
2. **Yield** — the value yielded is injected into the test as the fixture argument (`pg_api`). This is the boundary between setup and teardown.
3. **Teardown** — everything after `yield` is scheduled to run after the test, regardless of whether the test passed, failed, or raised. The `rollback()` on line ~32 is deliberate: it discards any partially-completed transaction left by a failing test so the `DELETE` statements on lines ~34–35 succeed. `commit()` + `close()` release the connection.
4. **Isolation** — `domain_id = str(uuid.uuid4())` (line ~25) makes each test operate in its own logical partition; teardown only deletes rows matching that id, so parallel or retried tests do not collide.

**Caveat to flag to the reader:** if `api.init_db()` (line ~27) raises, control never reaches `yield`, so the teardown block never runs — the partially-opened `PgApi` connection is **not** closed. There is no `try/finally` / `addfinalizer` guard around the setup phase. This is a genuine resource-leak path you should call out.

### (c) xUnit-style `setup_method` / `teardown_method` / `setup_function`

Two modules use the classic (non-fixture) pytest hooks:

- `tests/test_llm.py:281` — `setup_method`, and `tests/test_llm.py:285` — `teardown_method`. A second class repeats this at `tests/test_llm.py:423`.
- `tests/test_network_cache.py:19` — `setup_function`, running before every module-level `test_*` function.

These obey the same reporting rules as yield-fixtures: a raise in `setup_method` → reported as **ERROR** and `teardown_method` is skipped; a raise in `teardown_method` → reported as **ERROR** *after* the test result.

---

## 3. Failure reporting semantics (pytest defaults)

Because no custom report hook exists, the classification is pytest's standard three-phase model:

| Phase | Where it happens | Reported as | Does later phases run? |
|---|---|---|---|
| **Setup** | `pg_api` body before `yield`, `setup_method`, `setup_function`, return-only fixture bodies, autouse `test_pubsub.py:17` fixture | **ERROR** (`E`) in the setup phase | **No** — the test call and teardown are both skipped |
| **Call** | body of the `test_*` function | **FAILURE** (`F`) | Yes — teardown after `yield`, `teardown_method`, and autouse fixture teardown **do run** |
| **Teardown** | post-`yield` block (`api.conn.rollback()`, DELETE loop, `commit`, `close` at lines ~32–39), `teardown_method` at `tests/test_llm.py:285,423` | **ERROR** (`E`) in the teardown phase | Other fixtures' teardowns still attempt to run (pytest iterates the teardown stack) |

Summary counts at the end of a run separate **failures** from **errors**, so a broken `pg_api.setup` (e.g. `init_db()` raising because the DB is unavailable) shows up as `ERROR` for each test that consumes it, not `FAILED`. Likewise, if teardown's `commit()` fails, tests that otherwise passed are still counted as `ERROR` — a pitfall worth highlighting: a green `passed` line plus `N errors` on `pg_api` teardown means the test bodies succeeded but state cleanup broke.

`pytest.skip(...)` at `conftest.py` line ~19 is a **skip**, not a failure — the test is reported as `s` in the progress line, not `E`/`F`. The `skip_no_pg` fixture-level helper applies the same at collection time.

---

## 4. What the search results imply (and where they are misleading)

Two searches returned zero matches that conflict with the direct file read:

- `search_fixture_yield_usage_in_tests` → 0 matches, but `tests/conftest.py` (lines ~29–39) clearly yields. The search was presumably scoped to non-`conftest.py` files, or the pattern didn't traverse the file. Trust the direct read.
- `search_failure_reporting_markers_in_tests` → 0 matches for `pytest.raises|pytest.fail|xfail|skip`, but `tests/conftest.py` line ~20 contains `pytest.skip(...)`. Again, the search excluded `conftest.py` or a subset of tests.

Practical consequence of the second: the observations provide **no evidence of any `pytest.raises` assertions, `xfail` markers, or inline `pytest.fail` calls** in the test suite. If you want to reason about *failure* (not *error*) reporting — i.e., how a buggy test body surfaces — the mechanism is still standard assertion failures, but the corpus of examples is not in these observations.

Also note: `pytest.ini_options` does **not** set `strict_markers = true`. An unknown marker silently warns instead of failing; so the registered `pg` marker in `conftest.py:8–9` is a convenience, not a contract enforcement.

---

## 5. Mental model to give your colleague

> Fixtures are the single place where a test obtains a resource; whether that resource is cleaned up depends on whether the fixture is **return**-based (never cleaned) or **yield**-based (cleaned in the post-yield block, *unless* setup skipped or raised). Pytest tags a raise in the pre-yield half as `ERROR` (setup phase), a raise inside the test body as `FAILURE` (call phase), and a raise in the post-yield half as `ERROR` (teardown phase). `pytest.skip` in setup is neither — it's a `Skipped`. Since `pyproject.toml` doesn't override this, and there's a single `try`-less `yield` fixture (`pg_api`), the only place teardown can silently be skipped is a failure in `pg_api`'s setup before line ~29.

---

## Topics to Explore

- [file] `tests/conftest.py` — The only yield-based fixture; inspect whether `api.init_db()` failure before `yield` leaks a connection.
- [function] `tests/test_llm.py:setup_method` — Confirm what state this xUnit-style hook isolates and whether it shadows the fixture-based style elsewhere in the suite.
- [function] `tests/test_network_cache.py:setup_function` — The only module-level xUnit setup hook; determine what global state it resets between tests.
- [function] `reasons/pubsub.py:remove_all_subscribers` — The docstring at line 122 says it is intended for test teardown; verify whether the `autouse` fixture at `tests/test_pubsub.py:17` calls it.
- [general] `pytest-scope-and-cleanup-audit` — Whether any fixture in the suite is configured with `scope="session"/"module"`, since the current observations only show function-scoped fixtures and that dictates blast radius on setup failure.

---

## Beliefs

- `conftest-fixture-uses-yield-for-teardown` — `pg_api` in `tests/conftest.py` is the only observed fixture with an explicit post-`yield` teardown block (lines ~29–39).
- `pg-fixture-skips-without-database-url` — `pg_api` calls `pytest.skip("DATABASE_URL not set")` in its setup phase, causing the test to be reported as Skipped rather than Failed/Errored, and skipping its teardown.
- `pg-teardown-rolls-back-before-delete` — Teardown executes `api.conn.rollback()` before the per-table `DELETE … WHERE domain_id = %s` statements, so a test that left a failed transaction open does not break cleanup.
- `setup-before-yield-failure-prevents-teardown` — Because the `yield` in `pg_api` has no `try/finally`, a raise in `api.init_db()` (line ~27) prevents `rollback`/`DELETE`/`commit`/`close` from running.
- `pytest-config-only-sets-testpaths` — `[tool.pytest.ini_options]` in `pyproject.toml` contains only `testpaths = ["tests"]`, so setup/call/teardown error classification follows pytest defaults with no project overrides.
- `xunit-style-hooks-in-use` — `tests/test_llm.py` defines `setup_method`/`teardown_method` at lines 281/285 and 423, and `tests/test_network_cache.py` defines `setup_function` at line 19.
- `autouse-fixture-in-pubsub-tests` — `tests/test_pubsub.py:17` registers `@pytest.fixture(autouse=True)`, so its setup (and any yield-based teardown) runs for every test in that module.
