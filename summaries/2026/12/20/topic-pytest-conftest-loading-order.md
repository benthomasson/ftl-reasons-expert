---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Understand the difference between initial conftest loading and collection-time nested conftest loading.

# Initial vs. Collection-Time Conftest Loading

## The mental model

pytest loads `conftest.py` files in **two distinct phases**, and nearly every conftest-related surprise ("my `pytest_configure` never runs", "`--strict-markers` fails only in CI", "the option I defined in a subdirectory conftest is unknown") traces back to conflating them. The key insight: **"initial" is a property of the *invocation*, not of the file.** The same conftest can be initial under one command and collection-time under another.

## Phase 1 — Initial conftest loading

Very early, while the `Config` object is still being assembled (during preparsing, via the `pytest_load_initial_conftests` hook), pytest takes the invocation's initial path arguments — here supplied by `testpaths = ["tests"]` at the end of `pyproject.toml`, or by whatever path you type on the CLI. For each argument it computes an **anchor directory** (the directory itself for a dir arg, the parent for a file arg), then walks **upward** from the anchor to `confcutdir` (which defaults to the rootdir — the repo root here, because `pyproject.toml` carries `[tool.pytest.ini_options]`), importing and registering every `conftest.py` it finds as a plugin. Nothing *below* the arguments is touched.

The purpose is to have plugins in place early enough to participate in:

- `pytest_addoption` (option definitions — must complete before command-line parsing finishes; this hook is *only ever called for initial conftests*),
- `pytest_plugins` / dynamic plugin registration that affects parsing,
- `pytest_configure` and everything after.

In this repo, that means exactly one file: `tests/conftest.py`. Whether you run `pytest`, `pytest tests`, or `pytest tests/test_pg.py`, the anchor is `tests` and the upward walk includes `tests/conftest.py` — so it is registered **before any hook fires**, every time. (The `def pytest_` grep confirms no other conftest hooks exist anywhere in the project, and no repo-root `conftest.py` surfaced.)

## Phase 2 — Collection-time (nested) conftest loading

Later, the `Session` starts collecting. As it lazily descends into each directory it hasn't seen, pytest imports and registers that directory's `conftest.py`, caches it per path, and builds a **per-directory hook proxy** that decides which conftest plugins answer subtree-scoped hooks like `pytest_collect_file` and `pytest_ignore_collect`. This is what makes `pytest tests/test_pg.py` cheap: conftests in uncollected directories are never imported.

The catch: by the time Phase 2 runs, several hooks have **already fired exactly once** — `pytest_addoption` (during parsing), `pytest_configure`, `pytest_sessionstart`. pluggy does not replay hooks for plugins registered late. So a collection-time conftest:

- never has `pytest_addoption` called (period),
- never has `pytest_configure` or `pytest_sessionstart` called (already fired),
- but *does* receive everything from collection onward: subtree collect hooks, fixtures, `pytest_collection_modifyitems` (fires after all conftests are loaded), `pytest_runtest_*`, and the teardown-side `pytest_sessionfinish` / `pytest_unconfigure`.

And the invocation-relativity: a hypothetical `tests/unit/conftest.py` would be **initial** under `pytest tests/unit/test_x.py` (it's in the anchor's ancestor chain) but **collection-time** under `pytest tests` — so its `pytest_configure` would run in the first case and silently not in the second. That's the trap.

## The asymmetry in one table

| Hook / feature | Initial conftest | Collection-time conftest |
|---|---|---|
| `pytest_addoption` | ✅ | ❌ never called |
| `pytest_configure` | ✅ | ❌ already fired |
| `pytest_sessionstart` | ✅ | ❌ already fired |
| `pytest_collect_file` / `pytest_ignore_collect` | ✅ | ✅ (own subtree, via hook proxy) |
| Fixtures | ✅ | ✅ (resolved per-node at setup time) |
| `pytest_collection_modifyitems` | ✅ | ✅ (fires after all conftests load) |
| `pytest_sessionfinish` / `pytest_unconfigure` | ✅ | ✅ (still registered) |

## How this codebase maps onto the two phases

**There is no Phase 2 here.** The `tests/` listing is completely flat — all 71 entries are files, not a single subdirectory — so no nested conftest exists and collection-time loading never occurs. The repo has structured itself (deliberately or conveniently) so its only conftest is *always* an initial one. Each piece of `tests/conftest.py` then depends on that fact:

- **Marker registration (`tests/conftest.py:9-10`).** `pytest_configure` adds the `pg` marker via `config.addinivalue_line`. Because the conftest is initial, this is guaranteed to run after registration but before collection, for any invocation granularity. If this lived in a hypothetical `tests/pg/conftest.py`, the marker would exist when running `pytest tests/pg` but not when running `pytest` — exactly the failure mode that bites with `--strict-markers` (not enabled here; `grep_collection_related_config` shows no `addopts` anywhere). Note the phase-independent alternative: declaring `markers = [...]` in `[tool.pytest.ini_options]` would sidestep conftest timing entirely.
- **The session-scoped cleanliness guard (`:26` and `:30`).** `pytest_sessionstart` snapshots the repo root onto `session.config._root_entries_before`; `pytest_sessionfinish` diffs and forces `ExitCode.TESTS_FAILED` if tests littered the checkout. This pairing only works because the conftest is initial — `pytest_sessionstart` fires before collection, i.e., before any collection-time conftest could register. Look closely at `:31`: `before = getattr(session.config, "_root_entries_before", None)` — if `pytest_sessionstart` never ran (precisely the situation a nested conftest would face, since it *would* still receive `pytest_sessionfinish`), the check degrades to a silent no-op rather than raising `AttributeError`. That one line is a defense against the hook-timing asymmetry.
- **Fixtures are phase-insensitive (`pg_api`).** The `pg_api` fixture (with its unique `domain_id` and DB cleanup) works identically regardless of when its defining conftest was registered; fixtures are looked up per-node at setup time. The phase distinction bites only on the *hooks*, not the fixtures.
- **Module-level state (`pg_available` / `skip_no_pg`).** Evaluated once at import — which, for an initial conftest, happens before collection. `tests/test_pg.py:7` imports it directly (`from tests.conftest import skip_no_pg`); that's necessary because pytest injects *fixtures*, not arbitrary names, into test modules. The empty `tests/__init__.py` (1 line) makes this safe: under the default prepend import mode, pytest itself imports the conftest as `tests.conftest` with the repo root on `sys.path`, so the direct import resolves to the **same module object** pytest registered as a plugin — no duplicated module-level state.

Finally, the greps confirm nothing perturbs the default model: no `pytest_plugins`, no `collect_ignore`, no `addopts` anywhere in the project.

## What the observations can't confirm

- **pytest version** — the `test` extra pins `pytest` loosely. pytest 7 used `Package` directory collectors; pytest 8+ uses `Dir`. The two-phase model and hook timing are identical, but the source locations for lazy loading moved.
- **Repo-root contents** — the root itself wasn't enumerated, so a hook-less root `conftest.py` can't be 100% excluded (the `def pytest_` grep strongly suggests none exists).
- **CI invocation details** — env vars or CLI flags (e.g., coverage) aren't captured, though none would change the loading analysis.

These gaps don't block the conclusion: with one conftest in a flat tree, every load here is an initial load.

## Topics to Explore

- [function] `_pytest/config/__init__.py:pytest_load_initial_conftests` — The hook implementation that performs initial conftest loading during preparsing; compare with the lazy per-path loading path (`Config._getconftestmodules` / `_importconftest`) used at collection time.
- [general] `confcutdir-and-load-suppression` — How `--confcutdir`, `--noconftest`, and `-p no:...` bound or disable conftest loading; the default confcutdir here is the rootdir established by `pyproject.toml`.
- [general] `nested-conftest-experiment` — Temporarily add a `tests/sub/conftest.py` defining `pytest_configure` and `pytest_sessionstart` with print statements, then verify they fire only when that subdirectory is the invocation target — never when collecting from `tests/`.
- [file] `tests/test_pg.py` — The only direct conftest consumer; shows why module-level exports like `skip_no_pg` require the explicit import at line 7 and the package marker `tests/__init__.py`.
- [general] `pytest-7-vs-8-collection-nodes` — How the pytest 8 `Dir` collector replaced pytest 7's `Package` for directory traversal, and where collection-time conftest loading hooks into each.

## Beliefs

- `tests-conftest-is-always-initially-loaded` — Because `testpaths = ["tests"]` and the rootdir is the repo root, `tests/conftest.py` is loaded in the initial phase for every standard invocation (`pytest`, `pytest tests`, `pytest tests/test_pg.py`), so its `pytest_configure` always runs.
- `tests-tree-has-no-nested-conftests` — `tests/` contains only files (all 71 entries, no subdirectories), so this repository never exercises collection-time conftest loading as currently laid out.
- `initial-conftest-load-precedes-pytest-configure` — The initial load registers `tests/conftest.py` before `pytest_configure` fires, guaranteeing the `pg` marker added at `tests/conftest.py:9-10` exists before any test item is collected.
- `late-conftest-registration-prevents-startup-hook-calls` — A conftest first registered at collection time never receives `pytest_addoption`, `pytest_configure`, or `pytest_sessionstart` (hooks are not replayed to late-registered plugins), though it still receives `pytest_sessionfinish` and `pytest_unconfigure`.
- `sessionfinish-getattr-guard-prevents-attributeerror` — The `getattr(session.config, "_root_entries_before", None)` check at `tests/conftest.py:31` makes `pytest_sessionfinish` a safe no-op instead of raising when `pytest_sessionstart` never ran.
