---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Function: pytest_sessionfinish in tests/conftest.py

# `pytest_sessionfinish` — `tests/conftest.py`

## 1. Purpose

This is a **pytest hook** — automatically discovered and invoked by pytest at the very end of a test session, just before the process exit code is finalized. It is never called by user code.

Its job is to enforce the policy stated in the module comment: *"A test must write into its temporary directory, never into the checkout."* It works as the back half of a two-hook guard:

- `pytest_sessionstart` snapshots the set of top-level entries in the repository root.
- `pytest_sessionfinish` re-lists the root and diffs against that snapshot.

Any file or directory that *appeared* in the repo root during the run — a leaked SQLite file, an output dir, a log — fails the entire session with `ExitCode.TESTS_FAILED`, **even if every test passed**. It converts a silent hygiene problem into a hard CI failure.

## 2. Contract

**Preconditions**
- `pytest_sessionstart` must have run earlier in the same session and stashed the snapshot as `session.config._root_entries_before`. If it didn't (sessionstart crashed, was skipped, or the hook was invoked in isolation), `getattr(..., None)` returns `None` and this hook safely no-ops.
- `_REPO_ROOT` must be listable (`os.listdir` inside `_root_entries()` must not raise).
- If present, the stashed attribute must be a `set` of strings — nothing enforces this.

**Postconditions**
- Clean diff → no side effects; the existing exit status passes through untouched.
- Non-empty diff → `session.exitstatus` is set to `pytest.ExitCode.TESTS_FAILED` (exit code 1), and a red message naming the leaked entries is printed if the terminal reporter is available.

**Invariants**
- Only **additions** are detected (`current - before`, not a symmetric difference). Deleted files and create-then-delete-during-run artefacts escape.
- Only **top-level** names are checked — `os.listdir` is non-recursive, so junk written inside pre-existing subdirectories (e.g. `tests/`) is invisible to this check.
- Allowlisted tool artefacts (`_TOOL_ARTEFACTS` plus anything starting with `.coverage.`) never count as leaks.

## 3. Parameters

- **`session`** (`pytest.Session`) — used for three things: `session.config` (carries the stashed snapshot), `session.config.pluginmanager` (to look up the terminal reporter by the string name `"terminalreporter"`), and `session.exitstatus` (mutated to override the final exit code). The type is guaranteed by the hookspec, not by annotations.
- **`exitstatus`** (`int` / `pytest.ExitCode`) — **deliberately unused**. It exists to satisfy the hook signature. Reassigning it would be a no-op since it's passed by value; the real override happens by writing to `session.exitstatus`.

**Edge cases:** missing stash attribute → early return; missing terminal reporter (e.g. `-p no:terminal`) → message skipped, exit code still overridden.

## 4. Return Value

`None`. This is a hook; pytest ignores return values. The "outputs" are pure side effects:

1. `session.exitstatus` mutation — pytest's `wrap_session` returns `session.exitstatus` *after* this hook runs, so the assignment becomes the process exit code.
2. One line of terminal output via the reporter.

The "caller" (a CI system or shell) sees exit code 1 and treats the run as failed.

## 5. Algorithm

1. `before = getattr(session.config, "_root_entries_before", None)` — fetch the start-of-run snapshot. The `None` default matters: comparing against a bogus empty set would flag *every* legitimate repo-root entry as a leak; the guard prevents that false-positive storm.
2. `if before is None: return` — degrade to a no-op when the partner hook never ran.
3. `new = sorted(_root_entries() - before)` — list the root now, subtract the snapshot, sort for deterministic output.
4. `if new:` — early exit on the common (clean) path.
5. Look up the `terminalreporter` plugin, because the message should appear after the summary output.
6. Build the message with the comma-joined leaked names.
7. If the reporter exists: `ensure_newline()` so the message starts on a fresh line (not glued to a progress dot), then `write_line(message, red=True)`.
8. `session.exitstatus = pytest.ExitCode.TESTS_FAILED` — note this sits **outside** the `if reporter is not None` block: the run fails even when the message couldn't be printed.

## 6. Side Effects

- **Filesystem read**: `os.listdir(_REPO_ROOT)` via `_root_entries()`.
- **State mutation**: overwrites `session.exitstatus`, which becomes the process exit code.
- **I/O**: one line written to the terminal via the reporter (when present).
- No filesystem writes, no network, no DB access.

## 7. Error Handling

- Missing snapshot → silently swallowed (early return).
- Missing reporter → message silently skipped; failure is still signaled by exit code alone, with no human-readable explanation. This is the one place a leak can go "invisible" to a human but still break CI.
- No `try/except` anywhere: if `os.listdir` raised (repo root unreadable or deleted mid-run — pathological), the exception would propagate out of the hook. `pytest.ExitCode` is safe because `pytest` is imported at module top and `ExitCode` exists in pytest ≥ 5.0.

## 8. Usage Patterns

Never invoked directly — pytest calls it automatically at session end, **including** when the run was interrupted or errored (it runs in pytest's `wrap_session` finally path, so the guard applies even to failing runs). Obligations on maintainers:

- Keep `pytest_sessionstart` intact; this hook is dead code without it.
- If new tooling legitimately writes to the repo root (e.g. `.mypy_cache`, `.ruff_cache`), it must be added to `_TOOL_ARTEFACTS` or the session will fail spuriously.
- Test authors must use `tmp_path` / `tmp_path_factory` / `tempfile` — that is the policy this hook polices.

## 9. Dependencies

- `_root_entries()`, `_REPO_ROOT`, `_TOOL_ARTEFACTS` from the same module (the snapshot machinery).
- `os` (transitively), `pytest.ExitCode`.
- pytest's plugin system: `get_plugin("terminalreporter")` depends on the terminal plugin being registered under that exact string name; `ensure_newline` and `write_line(red=True)` are `_pytest.terminal` APIs.
- The hook *name itself*: it must match pytest's hookspec exactly to be discovered.

## Assumptions Not Enforced by the Type System

- `_root_entries_before` is a `set[str]` — if it were a list, the `-` operation would raise `TypeError` inside the hook.
- The snapshot and the final listing come from the same directory in the same process (`_REPO_ROOT` is computed once at import time from `__file__`; correct as long as this conftest lives one level below the repo root).
- Overriding the exit status is always acceptable: the code never inspects the incoming `exitstatus`. A run ending `INTERRUPTED` (2) or `INTERNAL_ERROR` (3) that also leaked a file gets **downgraded** to `TESTS_FAILED` (1), masking the original failure reason. Usually tolerable for a hygiene check, but it is real information loss.
- The allowlist is exhaustive for the tools actually in use.
- A modernization note: pytest ≥ 6 offers `config.stash` with `StashKey` for typed stashing; this code uses an ad-hoc private attribute instead.

---

## Topics to Explore

- [function] `tests/conftest.py:pytest_sessionstart` — The other half of the guard; it takes the snapshot this hook diffs against, so removing or breaking it silently disables the leak check.
- [function] `tests/conftest.py:_root_entries` — Defines what counts as a "leak": the `_TOOL_ARTEFACTS` allowlist and `.coverage.*` prefix filter that keep tool artefacts out of the diff.
- [general] `pytest-exit-code-semantics` — How `session.exitstatus` mutations in `pytest_sessionfinish` propagate through pytest's `wrap_session`, and what each `ExitCode` value signals to CI.
- [general] `terminal-reporter-plugin` — The `terminalreporter` plugin's API (`ensure_newline`, `write_line(red=True)`) and how output degrades when it is disabled via `-p no:terminal`.
- [general] `tmp-dir-fixtures` — `tmp_path` / `tmp_path_factory`: the sanctioned mechanisms for test file I/O that keep this hook from ever firing.

## Beliefs

- `leaked-entries-cause-failed-exit` — Any new top-level repo-root entry at session end forces `ExitCode.TESTS_FAILED` (exit code 1), even when every test passed.
- `sessionfinish-requires-sessionstart` — `pytest_sessionfinish` no-ops unless `pytest_sessionstart` stored `_root_entries_before` on `session.config` earlier in the same session.
- `sessionfinish-detects-additions-only` — The diff is `_root_entries() - before`, so deleted files and create-then-delete artefacts during the run escape detection.
- `exitstatus-override-masks-other-codes` — Unconditionally assigning `session.exitstatus` can downgrade `INTERRUPTED`, `INTERNAL_ERROR`, or `NO_TESTS_COLLECTED` runs to `TESTS_FAILED`.
- `message-requires-terminal-reporter` — The red warning line is emitted only when the `terminalreporter` plugin is registered; the exit-code override happens regardless.
