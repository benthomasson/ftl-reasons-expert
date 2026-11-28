---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: `shim_import_patterns` shows zero in-repo consumers of `reasons_lib`; worth confirming whether the 33 shims are truly external-compat-only before investing in curation.

## What the claim says

The claim bundles three assertions:

1. **Evidence**: `shim_import_patterns` reports zero in-repo consumers of `reasons_lib`.
2. **Inference**: therefore the 33 shims might be purely external-compat artifacts.
3. **Recommendation**: confirm the external-only hypothesis before spending effort curating the shims.

## What the observations confirm (the local half)

The "zero in-repo consumers" half is well-supported:

- **Grep across code is empty**: `grep_reasons_lib_in_code` returns `total_count: 0` — no `.py` file in `reasons/`, `tests/`, or elsewhere imports `reasons_lib`.
- **No dynamic loading path**: `grep_reasons_lib_dynamic_import` returns only `importlib.metadata.version` (`reasons/metadata.py:17`, `reasons/cli.py:13`) and a test-only `__import__("os")` (`tests/test_pg_dispatch.py:43,59,85`). None resolve a module string like `reasons_lib`, so there's no entry-point/plugin indirection keeping the shim alive internally.
- **Shims are trivially pure re-exports**:
  - `reasons_lib/__init__.py:1–2` — docstring then `from reasons import *  # noqa: F401,F403`.
  - `reasons_lib/api.py:1–2` — docstring then `from reasons.api import *  # noqa: F401,F403`.
  - No logic, no side effects beyond the import itself. The real implementation lives at `reasons/api.py` (6,316 lines, of which the first 60 are shown in `read_reasons_api_real_impl`).
- **Intent is stated in docs**: `CLAUDE.md:24` says "also aliased as reasons_lib for backwards compat"; `CLAUDE.md:35` says "backwards-compat shim — re-exports from reasons/"; `CHANGELOG.md:136` describes `reasons_lib.api` as the historical "Python API layer", which is consistent with a rename to `reasons`.
- **The package is still shipped**: `pyproject.toml:33` lists `packages = ["reasons", "reasons_lib"]`, so any external `pip install ftl-reasons` user can still `import reasons_lib` / `from reasons_lib.api import ...`. That's the only remaining path where these files can execute at all.

## What the observations do **not** confirm (the gap)

The claim moves from "no in-repo consumers" to "worth confirming external-only" — that step is sound — but the data does not let you actually confirm it, and it also does not support the "33 shims" premise:

- **"33 shims" is not verifiable from these observations.** Only two files under `reasons_lib/` are shown (`__init__.py`, `api.py`). If "33" means submodule shims, we need a directory listing of `reasons_lib/`. If "33" means curated exports, we need `__all__` from `reasons/__init__.py` and `reasons/api.py` — neither is shown. So the specific scope of "curation of 33 shims" is unsupported here.
- **External usage is invisible to repo grep.** Zero internal consumers says nothing about PyPI download counts, downstream GitHub code search, or issue reports. The strongest in-repo evidence is intent statements in docstrings and `CLAUDE.md`.
- **`from reasons.api import *` may not be a curated surface.** `reasons/api.py` is 6,316 lines but only the first 60 are shown. If it lacks `__all__`, `import *` in `reasons_lib/api.py:2` will leak incidental names (`logging`, `json`, `os`, `re`, `sqlite3`, `sys`, `Path`, `Justification`, `pubsub`, `Network`, `Storage`, `build_meta`, `PROPOSALS_SCHEMA`, `logger`, etc.). Adding `__all__` during "curation" would then be a *breaking* change for any downstream caller relying on those leaks.
- **No deprecation signal in the shims.** The docstrings say "backwards compat", but there's no `warnings.warn(DeprecationWarning)` in either file. If curation's goal is to nudge consumers off the alias, that mechanism is currently absent, so there's no in-repo signal either way.

## What to confirm cheaply, in order

1. **Reconcile "33"**: list `reasons_lib/` to see whether it's 2 shim files or many more.
2. **Check `__all__`** in `reasons/__init__.py` and `reasons/api.py`. This determines whether the current shim surface is explicit or leaky, and whether subsequent curation is additive or breaking.
3. **External signal**: PyPI download stats for `ftl-reasons` and GitHub code search for `import reasons_lib` / `from reasons_lib`. That is the only way to actually validate "external-compat-only" vs. "dead weight".
4. **Changelog archaeology**: `CHANGELOG.md` history for when `reasons_lib` was introduced and how long it has been in the wild. Long-lived aliases with zero traffic are the classic drill-down target.

### Bottom line

The "zero in-repo consumers" observation is solid and reproducible from this repo. The "external-compat-only" conclusion is *plausible* (docstrings at `reasons_lib/__init__.py:1` and `reasons_lib/api.py:1`, `CLAUDE.md:24/35`, packaging at `pyproject.toml:33`) but not *confirmable* from in-repo data alone — you need external usage telemetry, plus a directory listing to even validate the "33" number, plus `__all__` inspection to know whether "curation" would be a breaking change. So yes: confirm before investing, but the confirmation isn't more grep — it's PyPI/GitHub signal plus two file inspections.

## Topics to Explore

- [file] `reasons_lib/` — Directory listing to reconcile the "33 shims" count against the two files shown (`__init__.py`, `api.py`).
- [file] `reasons/api.py` — Check for a module-level `__all__`; that decides whether `from reasons.api import *` in `reasons_lib/api.py:2` is a curated surface or a leaky one.
- [file] `reasons/__init__.py` — Same question for `from reasons import *` in `reasons_lib/__init__.py:2`; confirm `Node`, `Justification`, `Nogood` are the intended exports.
- [general] `reasons-lib-external-usage` — Pull PyPI download stats and GitHub code search for `import reasons_lib` to determine if the alias has real external consumers.
- [general] `deprecation-shim-policy` — Decide whether curation should include `warnings.warn(DeprecationWarning)` (currently absent) and whether that's appropriate given likely long-tail usage.

## Beliefs

- `reasons-lib-shims-are-star-reexports` — Both `reasons_lib/__init__.py` and `reasons_lib/api.py` are 3-line star-import shims with a docstring, an import, and a `# noqa`; no logic and no deprecation warnings.
- `reasons-lib-has-zero-in-repo-importers` — `grep` for `reasons_lib` across `.py` files returns 0 matches; the only in-repo mentions are `CHANGELOG.md:136` and `CLAUDE.md:24,35`.
- `ftl-reasons-ships-both-reasons-and-reasons_lib` — `pyproject.toml:33` sets `packages = ["reasons", "reasons_lib"]`, so external callers can import either name.
- `reasons-lib-re-export-surface-is-unverified` — `reasons_lib/api.py:2` uses `from reasons.api import *`, and `__all__` is not visible in the first 60 lines of `reasons/api.py`, so the shim's actual public surface is currently undefined by observation.
- `reasons-lib-is-not-dynamically-resolved` — No `import_module`, `importlib`, `__import__`, or `entry_points` reference in the repo resolves the string `reasons_lib`; only `importlib.metadata.version` and a test-only `__import__("os")` are present.
