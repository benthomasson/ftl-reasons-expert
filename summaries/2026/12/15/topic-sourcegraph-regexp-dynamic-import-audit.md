---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Run the `import_module|__import__|find_spec` regexp query with `select:repo` to enumerate dynamic consumers

# Running the `import_module|__import__|find_spec` regexp query with `select:repo`

## What this query is trying to do

The query combines three Python mechanisms that allow *dynamic* (runtime) module loading — i.e., import targets that a static analyzer cannot see from a plain `import foo` statement:

| Pattern | Python API | Why it matters |
|---|---|---|
| `import_module` | `importlib.import_module("x")` | Canonical dynamic import — hides the module name from static analysis |
| `__import__` | `__import__("x")` | Dunder escape hatch for runtime imports |
| `find_spec` | `importlib.util.find_spec("x")` | Often used to *probe* for optional dependencies before importing them |

Searching for these tells you **where the codebase reaches for modules by string/name instead of by syntax** — the places where a rename, package move, or dependency removal would break silently at runtime instead of at import time. That is the "enumerate dynamic consumers" goal.

The `select:repo` modifier (as used by Sourcegraph-style query languages) collapses per-file hits to **one entry per repository** — useful when you're auditing many repos and only want to know *which* repos contain dynamic import sites, not each line.

## What actually came back

The observation set tells a narrower story than the query name implies:

1. **`find_dynamic_import_patterns` returned 3 hits — all in one file.** All three matches are the same code at `tests/test_pg_dispatch.py` lines 43, 59, and 85:
   ```python
   env = {k: v for k, v in __import__("os").environ.items()
   ```
   This is `__import__("os")` used as a one-liner to grab `os.environ`, **not** a dynamic import of a project-internal module. It is a false-positive for the goal of "which modules does the codebase load dynamically at runtime" — the target (`os`) is a stdlib module, and the test is not exercising any plug-in/import machinery.

2. **`grep_import_module_in_reasons` and `grep_import_module_in_reasons_lib` both returned `0` matches.** The two importable packages declared in `CLAUDE.md` — `reasons/` (canonical) and `reasons_lib/` (the backwards-compat shim described as *"re-exports from reasons/"*) — contain **no** `import_module`, `__import__`, or `find_spec` usage. So the *library itself* is not dynamically consuming anything.

3. **`search_select_repo_usage` returned 0 matches**, which is what you'd expect if you literally grep the source tree for the string `select:repo` — the modifier is a *query-language operator*, not source code. This is not evidence that `select:repo` was applied; it only confirms the literal token does not appear in the repo.

**Net result of the query:** exactly one repository is a dynamic-consumer candidate, and the only sites are three stdlib probes inside `tests/test_pg_dispatch.py`. If the goal was "what in `reasons` can break if we rename an internal module," the answer from these observations is: **nothing in the shipped code**, and only incidental `os.environ` lookups in the test file.

## Reading the query results as a reviewer

- **Empty in `reasons/` and `reasons_lib/` is a good sign for static analyzability.** The package structure documented in `CLAUDE.md` (a flat list of modules: `network.py`, `api.py`, `storage.py`, `cli.py`, `import_beliefs.py`, `export_markdown.py`, `check_stale.py`, `merkle.py`, `compact.py`) exposes no plug-in/registry pattern that would require string-based lookups. Merkle/compact/storage are all directly importable.
- **The `reasons_lib` shim is a re-export, not a dynamic dispatcher.** `CLAUDE.md` describes it as *"backwards-compat shim — re-exports from reasons/"*. Re-exports use plain `from reasons.x import Y`, so the grep result (zero `import_module`) is consistent with the declared architecture.
- **The one hit worth a follow-up** is `tests/test_pg_dispatch.py`. If those lines are building a subprocess env for *pg dispatch* tests, they are invoking `pytest`/CLI subprocesses that likely do their own imports — but that would live in the subprocess payload, not in the test helper. The test file itself should be checked to confirm the `__import__("os")` is inert.

## What's missing from the observations

- **The query engine is unnamed.** `select:repo` is a Sourcegraph construct, but the observation labels (`find_dynamic_import_patterns`, `search_select_repo_usage`, `grep_import_module_in_reasons`) look like wrappers from a specific MCP/search tool. Without knowing the engine, we can't confirm whether `select:repo` was actually applied or just *appended to the pattern text*.
- **No per-repo roll-up was provided.** The point of `select:repo` is a repo-level dedup; the returned `matches` array is still per-file/per-line, so the repo-level enumeration is inferred, not observed. The single repo containing matches is the `reasons` repo itself (`tests/test_pg_dispatch.py`).
- **No `find_spec` hits anywhere** — the third alternative in the regexp returned zero matches in every bucket, which is a meaningful negative result (no optional-dependency probing in the project), but worth stating explicitly.
- **No hits in `tests/` beyond `test_pg_dispatch.py`** — the other test files enumerated in `CLAUDE.md` (`test_network.py`, `test_storage.py`, `test_api.py`, `test_backtracking.py`, etc.) contain no dynamic-import constructs, which is consistent with them being direct unit tests.

## Topics to Explore

- [file] `tests/test_pg_dispatch.py` — Confirm the three `__import__("os")` sites (lines 43, 59, 85) are only env-var construction for subprocess dispatch tests, not dynamic loading of project modules
- [file] `reasons_lib/__init__.py` — Verify the backwards-compat shim uses plain `from reasons import …` re-exports (matching the "0 dynamic imports" grep result) and not lazy loading
- [general] `sourcegraph-select-repo-semantics` — Understand how `select:repo` deduplicates file-level hits to a repo-level enumeration so you can tell whether the 3 hits actually constitute a repo-level "consumer"
- [general] `pyproject-entry-points` — Check whether `reasons` registers any plug-in discovery via `importlib.metadata.entry_points` (a dynamic-consumer pattern this regexp would miss) 
- [function] `reasons/check_stale.py:hash_sources` — The one module in `CLAUDE.md` that touches external source files by path; audit whether it uses `import_module` indirectly or stays purely file-based

## Beliefs

- `reasons-package-has-no-dynamic-import-sites` — The `reasons/` package contains zero matches for `import_module`, `__import__`, or `find_spec`, making it fully statically-importable.
- `reasons-lib-is-a-plain-reexport-shim` — `reasons_lib/` is documented in `CLAUDE.md` as a re-export shim over `reasons/`, and its zero `import_module` matches are consistent with plain `from reasons… import …` re-exports.
- `test-pg-dispatch-uses-dunder-import-for-os-environ-only` — All three dynamic-import hits (lines 43, 59, 85 of `tests/test_pg_dispatch.py`) are `__import__("os")` used to read `os.environ`, not to load project modules.
- `dynamic-import-query-has-no-find-spec-matches` — The `find_spec` alternative of the regexp returned no matches, indicating the project does no optional-dependency probing.
- `select-repo-operator-is-not-source-code` — The `search_select_repo_usage` zero-result search confirms `select:repo` is a query-language modifier, never a literal token in the repository.
