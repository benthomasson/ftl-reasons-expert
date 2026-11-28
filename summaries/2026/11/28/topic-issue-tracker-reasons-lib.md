---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Search issues/PRs for `reasons_lib` and “removal” to find roadmap intent not captured in docs.

# Searching for `reasons_lib` Removal Intent

## What the observations actually establish

**1. `reasons_lib` is explicitly a compatibility shim.**
`CLAUDE.md` line 24 says the real package is `reasons/` ("importable as `import reasons` (also aliased as `reasons_lib` for backwards compat)"), and line 35 names `reasons_lib/` directly as a "backwards-compat shim — re-exports from `reasons/`". So the alias has no purpose other than preserving the old import path.

**2. The shim's origin is the `rms` → `reasons` rename.**
`CHANGELOG.md` line 136 (under `[0.1.0]`) references `reasons_lib.api` as the original Python API layer. Later, in `[0.3.0]` (lines roughly around the "Renamed from `rms` to `reasons`" entry), the project renamed itself. The shim in `reasons_lib/` is the artifact of that rename — old import paths kept working while the canonical package became `reasons`.

**3. No removal language exists in the repo.**
`search_for_removal_language` (pattern `removal|remove|deprecat|roadmap|migration`) hit only `.claude/skills/reasons/SKILL.md:109`, and that match is about retracting a *justification*, not the package. There is **no** deprecation notice, sunset date, `DeprecationWarning`, or "TODO: remove shim" marker anywhere in the searched markdown.

**4. The shim is still being shipped and still scanned.**
`pyproject.toml` (`[tool.setuptools]`) lists `packages = ["reasons", "reasons_lib"]` at version **0.58.0**, so removal is not imminent in packaging terms. Meanwhile `.forge/proposed-entries.json` contains 13 `entries/2026/04/23/reasons_lib-*.md` files (`__init__`, `api`, `cli`, `compact`, `derive`, `import_agent`, `network`, `storage`, …), showing the diary pipeline still treats the shim's modules as live source. Note that `.forge/report.json` shows `"accepted": 0`, so none of those 260 proposed beliefs were ingested into the network.

**5. The code-search miss is a red herring.**
`search_code_for_reasons_lib` returned **0 matches**, yet `reasons_lib/` is packaged and its files were scanned. This is consistent with the shim being written as `from reasons import *` (or `from reasons.api import ...`) — the literal string `"reasons_lib"` never appears inside its own files, so a grep for the identifier only matches docs and config.

## The roadmap intent, as far as evidence goes

The implicit roadmap is: **`reasons_lib` exists only for backwards compatibility and is intended to be retired once downstream users switch to `import reasons`.** But this is *inferred*, not documented — there is no issue, PR, changelog entry, or code comment stating a removal plan.

## What is missing from the observations

The task asks to "search issues/PRs" — the observations contain **no GitHub issue or PR search results**. `search_for_issue_references` scanned *source/markdown* and found things like `tests/test_access_tags.py:1` (issue #38), `tests/test_check_stale_issue25.py` (issue #25), `tests/test_dangling_dependents.py` (issue #22), etc. — none of which mention `reasons_lib`. To actually settle the question you need:

- `gh issue list --search "reasons_lib in:title,body" --state all`
- `gh pr list --search "reasons_lib" --state all`
- `git log --all -S reasons_lib -- pyproject.toml` and `git blame pyproject.toml`
- A check of whether `reasons_lib/__init__.py` contains an `__getattr__`/`DeprecationWarning` hook

Until those are run, the honest conclusion is: **"No documented removal intent exists; the shim is shipped and unmarked as of 0.58.0."**

## Topics to Explore

- [repo] `gh issue list --search "reasons_lib"` — The missing evidence: only an actual GitHub issue/PR search can reveal a sunset issue or roadmap discussion.
- [file] `reasons_lib/__init__.py` — Confirm the shim mechanism (`from reasons import *` vs. per-symbol re-exports) and whether any `DeprecationWarning` is emitted.
- [function] `reasons/cli.py:main` — The `[project.scripts]` entry point points at `reasons.cli:main`, not `reasons_lib.cli:main`, showing the shim is not on the primary execution path.
- [file] `pyproject.toml` — `[tool.setuptools] packages` is the single source of truth for whether the shim is still published.
- [general] `rms-to-reasons-rename` — The 0.3.0 rename in `CHANGELOG.md` is the causal origin of the shim; its release notes may hint at compatibility windows.

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/` only re-exports from `reasons/`, per `CLAUDE.md:35`.
- `pyproject-ships-both-packages` — `pyproject.toml` `[tool.setuptools].packages` includes both `reasons` and `reasons_lib` at version 0.58.0.
- `no-deprecation-language-for-reasons-lib` — The only `removal|deprecat|roadmap` match is `SKILL.md:109`, which concerns justification retraction, not the package.
- `reasons-lib-code-search-returns-zero` — `search_code_for_reasons_lib` found 0 matches despite packaging, consistent with shim files that never self-reference by name.
- `rms-to-reasons-rename-causes-compat-shim` — `CHANGELOG.md` `[0.3.0]` rename from `rms` to `reasons` introduces the need for the `reasons_lib` alias retained through 0.58.0.
