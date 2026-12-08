---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/conftest.py (02835d41)

## Step 1: Relevance Check

The diff is still relevant: the current `tests/conftest.py` contains the added constants `_REPO_ROOT` / `_TOOL_ARTEFACTS`, the `_root_entries()` helper, and both `pytest_sessionstart` / `pytest_sessionfinish` hooks exactly as introduced. The only later textual change is unrelated (the `pg_api` fixture body below it).

## Explanation

The commit adds a **test-suite hygiene guard**, not test functionality. It establishes a new invariant: a test run must not permanently create files in the checkout root (tests should use `tmp_path`/temp dirs). Implementation-wise:

- A baseline set of root directory entries is snapshotted at `pytest_sessionstart` and stashed on `session.config` (not module-global), so it's per-session, not per-plugin-import.
- At `pytest_sessionfinish`, only entries that are *new relative to the baseline* are flagged — pre-existing untracked files or a dirty working tree do not fail the run. This makes the check tolerant of developer-local state while still catching leakage by the run itself.
- The allowlist covers tooling noise that pytest/coverage/uv legitimately create (`.pytest_cache`, `__pycache__`, `.venv`, `uv.lock`, `.coverage`, `coverage.xml`, `htmlcov`), plus a prefix filter for `.coverage.<suffix>` files produced by parallel coverage runs. Note `.venv` and `uv.lock` are environment/lockfile artefacts rather than strictly "test tool" artefacts — they're tolerated because they commonly materialize at the root.
- Failure semantics: instead of raising, the hook prints a red terminal message naming the offenders and overrides `session.exitstatus = pytest.ExitCode.TESTS_FAILED`, so the run fails with the standard test-failure exit code and existing CI reporting keeps working.
- Robustness: if the baseline attribute is absent (`pytest_sessionstart` never ran, e.g. plugin loaded late or xdist quirks), the hook silently no-ops rather than crashing.
- Scope limit: it only inspects top-level names in the repo root; nested writes, modifications to existing files, and deletions are not detected.

## Beliefs

- `tests-must-not-leave-new-entries-in-repo-root` — A test run is required to leave the repository root unchanged; any top-level file or directory present after the run that was absent before it is treated as a test failure.
- `repo-root-guard-is-baseline-relative` — The guard compares against a snapshot taken in `pytest_sessionstart`, so pre-existing untracked root files are tolerated and only additions made during the run are reported.
- `repo-root-guard-fails-via-exitstatus-override` — Violations do not raise; `pytest_sessionfinish` sets `session.exitstatus = pytest.ExitCode.TESTS_FAILED` and writes a red terminal line listing the new entries by name.
- `repo-root-guard-has-tool-artefact-allowlist` — `.pytest_cache`, `__pycache__`, `.venv`, `uv.lock`, `.coverage`, `coverage.xml`, `htmlcov`, and names starting with `.coverage.` are excluded from the comparison and never cause a failure.
- `repo-root-guard-requires-sessionstart-baseline` — If `session.config._root_entries_before` is missing, `pytest_sessionfinish` returns early and enforcement is skipped (fail-open, not fail-closed).
- `repo-root-guard-only-detects-top-level-additions` — Enforcement is limited to a non-recursive `os.listdir` of the repo root; nested writes, file modifications, and deletions are not detected.

## Belief Maintenance Signals

- `conftest-only-defines-fixtures-and-markers` — Any belief describing `tests/conftest.py` as purely fixture/marker configuration is now outdated: it also hosts session-level hooks and module-level constants implementing the root-hygiene guard.
- `tests-may-write-artefacts-freely` — A belief that test tooling output (coverage data, caches, lockfiles) can be written anywhere without consequence should be narrowed to the explicit allowlist; anything else at the repo root now fails the run.
- `test-failures-originate-only-from-test-bodies` — Beliefs about how a test run can fail now need to account for a late-stage session hook that can flip a passing run to `TESTS_FAILED`.
- `no-prior-beliefs-found` — reasons_search returned no existing beliefs about repository-root artefacts or pytest session hooks, so no prior beliefs require direct invalidation; the signals above describe concept-level impact only.

No existing beliefs were surfaced by search to be directly invalidated.
