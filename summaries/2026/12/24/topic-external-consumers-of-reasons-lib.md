---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Search docs, issues, and downstream packages before removing the shim.

# Why you can't delete `reasons_lib/` based on a repo grep alone

`reasons_lib/` is a 33-file backwards-compatibility shim left over from the package rename. Inside this repo it's completely inert — but it ships in the public PyPI distribution, which means its real users are people you can't see from inside the repo. That asymmetry is the entire point of the instruction: a codebase search only measures *internal* coupling, and internal coupling is not what a compat shim exists for.

## What the shim actually is

Every module under `reasons_lib/` is nothing but a line-1 docstring plus re-exports — e.g. `reasons_lib/api.py:1`: *"Backwards-compatibility shim — use `from reasons.api` instead."* The grep found 33 such files (`api.py`, `ask.py`, `cli.py`, `mcp_server.py`, `mind_service.py`, `pubsub.py`, `pg.py`, `network.py`, and so on).

Its origin is documented in two places:

- `CLAUDE.md:35` — `reasons_lib/  # backwards-compat shim — re-exports from reasons/`
- `CHANGELOG.md`, version 0.3.0 — *"Renamed from `rms` to `reasons` (CLI, library, package)… Published to PyPI as `ftl-reasons`"*

The shim is the compat cost of that rename. Note two details that matter for downstream searching:

1. The shim covers **far more modules** than the 10 listed for `reasons/` in CLAUDE.md's structure block (`ask`, `hf`, `cluster`, `contradictions`, `derive`, `review`…), but **does not include** `storage.py` or `merkle.py`. The shim freezes the module surface as it existed under the old name — a useful fingerprint when grepping downstream code.
2. The changelog says the rename was `rms` → `reasons`, yet the shim is named `reasons_lib` — implying an intermediate `reasons_lib` era the visible history doesn't record. The rename diff is where to confirm what the legacy import path actually was.

## What the internal evidence already establishes

The repo-side case for removal looks airtight:

- `reasons_modules_importing_reasons_lib` returned **zero matches** — no module in the canonical `reasons/` package references the shim.
- Both console scripts in `pyproject.toml` (`reasons = "reasons.cli:main"`, `reasons-mcp = "reasons.mcp_server:main"`) resolve into the canonical package. CLI users never touch the shim.

Delete `reasons_lib/` today and every test in this repo still passes. That's precisely the trap: "nothing here uses it" is true and irrelevant.

## Why internal safety isn't enough

`pyproject.toml`'s `[tool.setuptools]` section ships both packages: `packages = ["reasons", "reasons_lib"]`. The shim is compiled into the `ftl-reasons` wheel that has been on PyPI since 0.3.0. Anyone downstream writing `import reasons_lib` or `from reasons_lib.api import …` — exactly the patterns the shim docstrings argue against — gets it from the installed distribution, not from this repo.

And there's reason to believe library consumers exist: CLAUDE.md describes `api.py` as the *"Functional Python API (returns dicts, for CLI + LangGraph)"*, and the optional-dependencies (`mcp`, `langchain-anthropic`, `langchain-google-vertexai`, `openai`, `langfuse`) describe an integration surface where the package is *embedded* in other systems. Shim modules like `mind_service.py` and `pubsub.py` are service-style entry points that may be referenced by deployment configs (`python -m reasons_lib.mind_service`) — configs that live in *other* repos.

## The three searches, and where the observations fall short

**Docs — partially done, and under-reported.** Searching for the word "shim" finds one hit (`CLAUDE.md:35`), but the structure block earlier in CLAUDE.md also says `reasons/  # importable as import reasons (also aliased as reasons_lib for backwards compat)` — a mention a "shim"-only grep misses. Lesson: grep for the module *name*, not just the word. Both references must be updated on removal. The structure block's drift (10 documented modules vs. ~29 shim modules) is further evidence that doc search alone under-reports here.

**Issues — not done.** No issue-tracker data was gathered. The only historical proxy, `CHANGELOG.md`, is itself stale: its newest entry is **0.18.0** while `pyproject.toml` declares **0.59.0** — roughly 41 releases of undocumented history. The changelog cannot tell you whether a deprecation was already announced, whether anyone reported breakage during the rename, or whether there's an open request to keep `reasons_lib`. This search has to be run against the actual issue tracker.

**Downstream packages — not done.** No PyPI-dependent or code-search data was gathered. This is the biggest gap, because downstream consumers are the shim's entire reason for existing. What's needed: PyPI/libraries.io dependents of `ftl-reasons`, GitHub code search for `import reasons_lib` and `from reasons_lib`, and a sweep of deployment/config repos for module-path references.

One more gap: the observations captured only **line 1** of each shim file. We don't know whether the re-exports are `from reasons.api import *` (fragile — silently drops unexported names) or explicit (predictable), or whether the shim already emits `DeprecationWarning`.

## Bottom line

If all three searches come back clean: delete `reasons_lib/`, drop `"reasons_lib"` from the pyproject packages list, update both CLAUDE.md references, and bump the version deliberately. If any downstream usage surfaces: add a `DeprecationWarning` to the shim, announce it, and remove it a release or two later. The internal grep is the *start* of the safety argument, never the end of it.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — Read in full to see the re-export mechanism (wildcard vs. explicit names) and whether a DeprecationWarning is already emitted; the observations only captured line 1 of each shim file
- [general] `downstream-consumers` — Search PyPI dependents of `ftl-reasons` and GitHub code search for `import reasons_lib` / `from reasons_lib` to size the blast radius before deletion
- [general] `issue-tracker-history` — Search issues/PRs for "reasons_lib", "shim", "rename", and "deprecat", especially across the 0.18.0→0.59.0 window missing from CHANGELOG.md
- [diff] `0.2.0...0.3.0` — The rename release (rms → reasons, first PyPI publish) to confirm what the legacy import path actually was and when `reasons_lib` users adopted it
- [general] `deprecation-policy` — Decide the removal protocol (DeprecationWarning, changelog revival, version bump) given the package is public at 0.59.0

## Beliefs

- `reasons-lib-re-exports-reasons` — Every file in `reasons_lib/` is a backwards-compat shim whose line-1 docstring redirects to the corresponding `reasons/` module (33 files, e.g. `reasons_lib/api.py:1`)
- `reasons-does-not-import-reasons-lib` — No module under `reasons/` references `reasons_lib` (zero grep matches), so the shim's only possible consumers are external
- `ftl-reasons-contains-reasons-lib` — `pyproject.toml` ships `reasons_lib` in the distribution via `packages = ["reasons", "reasons_lib"]`, making the shim part of the public PyPI API
- `console-scripts-bypass-reasons-lib` — Both entry points (`reasons` → `reasons.cli:main`, `reasons-mcp` → `reasons.mcp_server:main`) resolve into the canonical package, so CLI invocation never loads the shim
- `changelog-lags-pyproject-version` — CHANGELOG.md's newest entry is 0.18.0 while `pyproject.toml` declares 0.59.0, leaving ~41 releases without changelog coverage, so it cannot serve as a deprecation record
