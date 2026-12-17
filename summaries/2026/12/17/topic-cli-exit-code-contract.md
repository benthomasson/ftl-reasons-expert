---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Compare with `tests/conftest.py` and any subprocess-based tests (`subprocess.run`, `--pg` skips) to see whether exit codes are also asserted outside `run_cli`.

# Comparing Exit-Code Assertions Outside `run_cli`

## Bottom line

**In the sliced code, all exit-code assertions are mediated by `run_cli` in `tests/test_cli.py`. `tests/conftest.py` does not assert CLI exit codes, and no `subprocess.run`-based exit-code test appears in the returned slices.** However, the observation set is *incomplete and internally inconsistent*, so this is a "not visible" rather than a "does not exist" finding (details below).

## What `tests/conftest.py` actually contributes

`tests/conftest.py` (71 lines, fully returned) contains **no CLI exit-code assertions**. Its responsibilities are:

- **Marker registration** via `pytest_configure` (`config.addinivalue_line("markers", "pg: ...")`) — declares the `pg` marker.
- **Repository-root hygiene hook** (`pytest_sessionstart` / `pytest_sessionfinish`): it snapshots `_root_entries()` at session start and, if new non-artefact entries appear at the end, sets `session.exitstatus = pytest.ExitCode.TESTS_FAILED` and logs a red line.
  - This is the **only place** in the observed code that mutates an exit code. It is a **session-level pytest exit code**, not an asserted CLI `returncode`. It is `assert`-free — it's a side-effect hook, so it isn't tested by anything; it just fires.
- **Postgres availability gate**: `pg_available = bool(os.environ.get("DATABASE_URL"))` and `skip_no_pg = pytest.mark.skipif(not pg_available, reason="DATABASE_URL not set")`. These are the `--pg`-style skips, but they are **skip conditions**, not exit-code assertions.
- **`pg_api` fixture**: raises `pytest.skip(...)` synchronously if `DATABASE_URL` isn't set (belt-and-braces alongside `skip_no_pg`), then yields a `PgApi` with a unique `domain_id` and cleans up tables on teardown (`rms_propagation_log`, `rms_justifications`, `rms_nogoods`, `rms_network_meta`, `rms_nodes`).

Nothing here inspects `SystemExit.code`, `subprocess` return codes, or `main()`'s exit behaviour.

## Subprocess-based tests

The grep for `subprocess.run` returned **0 matches**. Confirmed in the reads: `tests/test_cli.py` imports `json`, `sys`, `StringIO`, `unittest.mock.patch`, and `reasons.cli.main` — no `subprocess`. `tests/test_pg.py` imports only `json`, `pytest`, and `skip_no_pg`.

The test harness invokes `main()` **in-process** by patching `sys.argv`, `sys.stdout`, and `sys.stderr` inside `run_cli`, then re-catching `SystemExit`:

```python
def run_cli(*args, db_path=None):
    ...
    with patch.object(sys, "argv", argv), \
         patch.object(sys, "stdout", stdout), \
         patch.object(sys, "stderr", stderr):
        try:
            main()
        except SystemExit as e:
            return stdout.getvalue(), stderr.getvalue(), e.code
    return stdout.getvalue(), stderr.getvalue(), 0
```

So the exit code being asserted (`code == 0` / `code == 1`) is **`SystemExit.code`**, not an OS-level subprocess `returncode`. This means all exit-code coverage depends on the success path *not* calling `sys.exit(0)` (it returns the default `0`) and the failure path calling `sys.exit(1)` via an argparse/handler error.

## `--pg`-style skips

`tests/test_pg.py` (1335 lines total, first 200 returned) sets at module scope:

```python
pytestmark = [pytest.mark.pg, skip_no_pg]
```

This is the only observed use of `skip_no_pg`. The grep for `--pg|pg_skip|skipif.*pg|pg.*skipif` returned 0, but that's a *grep-scoping* artifact, not evidence of absence — see caveats. The first 200 lines of `test_pg.py` show no `code ==` assertions at all; failures are expressed as `pytest.raises(...)` (e.g. `KeyError` for phantom antecedents, `Exception` for duplicate adds). If any exit-code assertion exists in the remaining ~1135 lines, the returned slice does not show it.

## Where exit codes *are* asserted (all via `run_cli`)

The remaining 1607 lines of `tests/test_cli.py` are not visible, but the first 200 lines already establish the pattern clearly:

- `TestInit.test_init_creates_db`: `assert code == 0`
- `TestInit.test_init_refuses_existing`: `assert code == 1`, plus `"--force" in err`
- `TestInit.test_init_force`: `assert code == 0`
- `TestAdd.test_add_duplicate_fails`: `assert code == 1`
- `TestAddJustification.test_add_justification_missing_node`: `assert code == 1`
- `TestRetractAssert.test_retract_missing`: `assert code == 1`

Every one of these unpacks the tuple `(out, err, code) = run_cli(...)`. There is no alternate path.

## Caveats — why the observations are insufficient

Two problems make a definitive answer impossible from this slice alone:

1. **Truncated reads.** `tests/test_cli.py` is 1807 lines but only 200 were returned; `tests/test_pg.py` is 1335 lines but only 200 returned. Exit-code assertions could exist farther down, particularly in `test_cli.py` once the suite moves past `status`/`all`/`--all` handling.

2. **The grep results contradict the file contents.** 
   - `grep_run_cli_definition` / `grep_run_cli_usages` returned **0 matches**, yet `tests/test_cli.py` visibly defines and uses `run_cli`. 
   - `grep_exit_code_assertions` for `returncode|exit_code|exit code` returned **0 matches**, but this pattern also fails to match `code == 0`/`code == 1` — so even a correctly-scoped grep would miss the actual assertions in this codebase.
   - `grep_pg_skips` returned 0 even though `skip_no_pg` is used in `test_pg.py`.

   The most likely explanation is that the grep index was scoped to a subset (e.g. `src/` or a stale workspace) or the patterns were too literal. Either way, **do not trust the zero-match grep results as evidence of absence** — trust the file reads.

To close the gap, re-grep with patterns that actually match this codebase: `run_cli\(`, `code ==`, `SystemExit`, `sys\.exit`, `pytestmark`, and `skip_no_pg`. And read the untruncated `tests/test_cli.py` (lines 200–1807) and `tests/test_pg.py` (lines 200–1335).

## Topics to Explore

- [file] `tests/test_cli.py` — Lines 200–1807 are unread; confirm whether any assertion bypasses `run_cli` (e.g. calling `main()` directly or asserting on `SystemExit.code`).
- [function] `reasons/cli.py:main` — Determines whether any non-error path calls `sys.exit(0)` explicitly; `run_cli` assumes `main()` returning normally means exit code `0`.
- [function] `tests/conftest.py:pytest_sessionfinish` — The single observed exit-code mutation in the suite; understand whether this session-level override affects any downstream CI assertion on exit status.
- [file] `tests/test_pg.py` — Lines 200–1335 to check for any `pytest.raises`-independent failure signaling (e.g. a helper that shells out).
- [general] `exit-code-contract` — Whether CLI handlers uniformly use `sys.exit(1)` for user-facing errors (as `SystemExit.code == 1` assertions imply) vs. raising and letting the boundary convert.

## Beliefs

- `run-cli-is-the-only-exit-code-harness` — In the observed code, all CLI exit-code assertions come from the `(out, err, code)` tuple returned by `run_cli` in `tests/test_cli.py`, which derives `code` from `SystemExit.code`.
- `conftest-does-not-assert-cli-exit-codes` — `tests/conftest.py` contains no CLI exit-code assertions; its only exit-status interaction is setting `session.exitstatus = pytest.ExitCode.TESTS_FAILED` in `pytest_sessionfinish` when new root entries appear.
- `subprocess-run-is-absent-from-observed-tests` — Neither `tests/conftest.py`, the read slice of `tests/test_cli.py`, nor the read slice of `tests/test_pg.py` imports or calls `subprocess`.
- `skip-no-pg-is-a-skip-condition-not-an-exit-code-check` — `skip_no_pg` (defined in `tests/conftest.py`) and the `pytestmark = [pytest.mark.pg, skip_no_pg]` in `tests/test_pg.py` gate test execution, not exit-code assertions.
- `run-cli-requires-main-not-sys-exit-on-success` — `run_cli` returns `0` when `main()` returns without raising `SystemExit`, so `reasons/cli.py:main` must not call `sys.exit(0)` for zero-exit paths to be asserted correctly.
- `grep-results-are-unreliable-for-absence-claims` — The provided grep returned 0 matches for `run_cli` and `skip_no_pg` despite both being present in the read files, so zero-match greps should not be treated as evidence of absence.
