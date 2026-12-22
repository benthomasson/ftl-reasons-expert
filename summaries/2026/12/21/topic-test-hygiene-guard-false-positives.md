---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: The allow-list is static; any new tool that writes to the root (e.g. `.ruff_cache`, `.mypy_cache`, `dist/`, `*.egg-info`) will fail the whole suite. Understanding the intended update procedure matters for contributors.

# The static allow-list in `tests/conftest.py`

*(Line numbers below are 0-indexed to match the observation data; add 1 for your editor.)*

## Where the list lives — and why grepping for "allowlist" finds nothing

The "allow-list" is `_TOOL_ARTEFACTS`, a module-level set literal at `tests/conftest.py:16–17`:

```python
_TOOL_ARTEFACTS = {".pytest_cache", "__pycache__", ".venv", "uv.lock",
                   ".coverage", "coverage.xml", "htmlcov"}
```

This explains two otherwise confusing search results:

- The searches for `ALLOWED|allowed_|allowlist|allow-list` returned **zero matches** because the code never uses that vocabulary — it says "artefacts" (British spelling). A contributor who hits the failure and greps for "allowlist" will find nothing. The only discoverable strings are `_TOOL_ARTEFACTS` and the error message `"tests left new entries in the repository root"`.
- The search for `listdir|iterdir|scandir` also returned zero matches even though `os.listdir` sits in `_root_entries()` (line 21) — that's a search-scope artifact, not absence of code. The direct file read is authoritative.

The seven names map cleanly onto the two documented workflows: `.pytest_cache`/`__pycache__` come from pytest itself; `.coverage`/`coverage.xml`/`htmlcov` from pytest-cov (CONTRIBUTING.md:21–22 says it's the only plugin); `.venv`/`uv.lock` from the `uv run --extra test pytest` invocation in CLAUDE.md. There is also one *pattern* rule, separate from the set: `_root_entries()` (lines 20–22) excludes anything starting with `.coverage.` to cover parallel coverage data files (`.coverage.<host>.<pid>.<rand>`), which a static set can't enumerate.

## How enforcement works — and when it actually fires

The guard is a **session-window diff** across two hooks:

- `pytest_sessionstart` (lines 25–26) snapshots the repo root's top-level entries into `session.config._root_entries_before`.
- `pytest_sessionfinish` (lines 29–40) recomputes the set, diffs, and on any new entry: prints the names in red via the terminal reporter (lines 35–39) and sets `session.exitstatus = pytest.ExitCode.TESTS_FAILED` (line 40). Note the hook *receives* an `exitstatus` parameter and ignores it — the override is unconditional.

Two consequences contributors must internalize:

**The suite fails as a unit, not per-test.** All 211 tests can pass and the process still exits 1. There is no failing test to `-k` down to — `pytest -v` shows green with one red line at the bottom. And if the terminal reporter isn't available, the exit code changes with *no visible message at all*.

**Only writes inside the session window count.** The precise trigger is a top-level entry that exists at session finish but not at session start. This qualifies the headline claim:

- `pip install -e ".[test]"` (the documented setup in CONTRIBUTING.md:12) leaving `*.egg-info/` in the root, or `python -m build` leaving `dist/` — both happen *before* pytest launches, so they land in the baseline snapshot and **pass**.
- A tool writing *during* the session — a new pytest plugin, a test that shells out to ruff/mypy, an IDE's ruff language server creating `.ruff_cache/` while pytest runs, or a CI step interleaved with the test process — **fails the whole suite**.

That second case is the nasty one: the failure becomes *cache-state dependent*. Warm `.ruff_cache` → green; fresh checkout or an editor racing the run → red. Classic flaky-CI material. Note also that the message blames "tests" regardless of what actually wrote the file. Minor mechanical caveats: the diff sees only top-level names (`os.listdir`), so writes *inside* an existing directory are invisible; deletions are ignored; and if `pytest_sessionstart` never ran, `before is None` (lines 31–32) silently disables the check.

## What can't even be expressed

The search for `ruff_cache|mypy_cache|egg-info` returning zero matches is genuinely accurate: none of those names appear anywhere. `.ruff_cache`, `.mypy_cache`, `dist/`, `build/`, `*.egg-info/` are all in `.gitignore` (lines 4, 6–8) — but the guard never reads `.gitignore`; the two lists are maintained by hand and have already diverged. Worse, the allow-list mechanism has **no glob support**: matching is exact set membership plus the single hardcoded `.coverage.` prefix. `*.egg-info` literally cannot be allow-listed today — the concrete name depends on the distribution name (which the observations don't reveal, since `pyproject.toml` wasn't read), so a contributor would have to hardcode it or extend `_root_entries()` with pattern support.

## The intended update procedure — implied, nowhere documented

This is the gap you asked about. Nothing in the repository documents it:

- **CONTRIBUTING.md** (45 lines) never mentions the guard. Its step 3 — "Make sure the full test suite passes (`pytest`)" — is exactly where a contributor first hits the failure, with no hint what the red message means.
- **CLAUDE.md** documents the test command and test count but not the hygiene guard.
- The only guidance is the comment block at `tests/conftest.py:12–14`: *"A test must write into its temporary directory, never into the checkout... artefacts of the test tools are allowed."*

From that comment, the de facto procedure can be reconstructed — and the order of the questions matters:

1. The guard fires and names the offending entries (line 36).
2. **First ask: tool artefact, or a test writing into the checkout?** Getting this backwards defeats the guard.
3. If it's a **test** leaking files into the root (`beliefs.md`, `network.json`, `*.db`, `logs/` — all gitignored, all *deliberately* not allow-listed), the fix is the test, not the list: make it use pytest's `tmp_path`.
4. If it's a **genuine tool artefact** created mid-session, add the literal name to `_TOOL_ARTEFACTS` (lines 16–17). There is no config file, env var, or CLI escape hatch — every allow-list change is a code change that goes through review, which appears to be the point.

The tell that this fork is intentional: `beliefs.md` and `network.json` are in `.gitignore` but not in `_TOOL_ARTEFACTS`. Gitignored ≠ allowed — `.gitignore` handles VCS noise; this guard enforces test hygiene. The wrong reflex ("suite failed, add the name to the list") would silently neuter it. Deriving the allow-list from `.gitignore` would do the same.

## What the observations can't answer

To predict which of `.ruff_cache`/`.mypy_cache`/`dist/`/`*.egg-info` would actually trip in practice, we'd need: `pyproject.toml`/`pytest.ini` (is `--cov` in `addopts` by default? what's the distribution name?), the CI workflow (does any job write to the root inside the pytest session window?), the repo root listing (the baseline), and whether any test currently shells out to an external tool. The single highest-leverage fix is a short paragraph in CONTRIBUTING.md's "Running tests" section stating the decision rule above.

## Topics to Explore

- [file] `pyproject.toml` — Not in the observations; holds pytest `addopts` (is `--cov` on by default?), the distribution name that determines the concrete `*.egg-info` directory, and any ruff/mypy configuration.
- [function] `tests/conftest.py:_root_entries` — The filter combining exact set membership with the lone `.coverage.` prefix rule; the extension point if glob/pattern support is ever needed.
- [function] `tests/conftest.py:pytest_sessionfinish` — Where a hygiene violation is converted into `ExitCode.TESTS_FAILED` regardless of test results, and where the diagnostic message is emitted.
- [file] `.gitignore` — Compare against `_TOOL_ARTEFACTS` to see which gitignored names (`beliefs.md`, `network.json`, `logs/`, `entries/`) the guard is deliberately positioned to catch.
- [general] `session-window-writes` — Audit everything that can write to the repo root between `pytest_sessionstart` and `pytest_sessionfinish` (plugins, tests shelling out, IDE language servers, CI step ordering) — the only writes the guard can see.

## Beliefs

- `new-root-entry-causes-tests-failed-exit` — `tests/conftest.py:pytest_sessionfinish` sets `session.exitstatus = pytest.ExitCode.TESTS_FAILED` whenever a top-level root entry appears during the session, even if all tests pass.
- `root-guard-requires-mid-session-write` — Only entries created between `pytest_sessionstart` and `pytest_sessionfinish` trip the guard; artefacts like `dist/` or `*.egg-info` created before the run are absorbed into the baseline snapshot and pass.
- `tool-artefact-list-has-exact-name-matching-only` — `_TOOL_ARTEFACTS` matches exact names, with the hardcoded `.coverage.` prefix in `_root_entries()` as the sole pattern, so `*.egg-info` cannot be allow-listed without hardcoding a concrete name or extending the filter.
- `gitignore-diverges-from-tool-artefacts` — `.gitignore` contains root-level names absent from `_TOOL_ARTEFACTS` (`dist/`, `build/`, `*.egg-info/`, `logs/`, `entries/`, `beliefs.md`, `network.json`), and the guard never reads `.gitignore`.
- `contributing-guide-omits-root-guard-procedure` — Neither CONTRIBUTING.md nor CLAUDE.md documents the root-entry guard or how to update `_TOOL_ARTEFACTS`; the only in-repo guidance is the comment at `tests/conftest.py:12–14`.
