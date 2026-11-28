---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Search downstream repositories for `import reasons_lib` and `from reasons_lib` patterns to measure real external usage.

# Searching Downstream Repositories for `import reasons_lib` Patterns

## What this task is supposed to do

The goal is to find **real external usage** of the library by searching downstream repositories (e.g. via GitHub Code Search) for imports of `reasons_lib`. That is a two-part proposition:

1. **Local search** — confirm this repo itself doesn't reference the imports (it wouldn't, since it *is* the library).
2. **External search** — query something like `api.github.com/search/code?q="import reasons_lib"` to count actual consumer repos.

## What the observations actually show

- **`find_reasons_lib_import_patterns` returned 0 matches** for `import reasons_lib|from reasons_lib`. This is expected: this repository is the source of `reasons_lib`, so it does not import itself. The 0 tells us nothing about external adoption.
- **`find_downstream_or_external_usage_mentions` returned 0 matches** for `downstream|real external usage|external usage`. There is no existing code, comment, or documentation in the repo that measures external usage.
- **`search_github_code_search_usage` returned 0 matches** for `api.github.com|search/code|GITHUB_TOKEN|code search`. There is **no code-search tooling**: no HTTP client call to the GitHub Search API, no token handling, no dedicated job.
- **`list_github_workflows`** shows a single workflow, `.github/workflows/tests.yml`. There is no `usage-scan.yml` or equivalent. So no scheduled external scan exists.
- **`read_pyproject`** shows the published distribution name is `ftl-reasons` (line 5) while `[tool.setuptools] packages = ["reasons", "reasons_lib"]` (near line 29–30) confirms both import roots ship in the wheel. So an external consumer would `pip install ftl-reasons` and then either `import reasons` or `import reasons_lib`.
- **`read_forge_proposed_entries`** lists 17 generated entries, but every one is an **internal** `reasons_lib-*` module (e.g. `reasons_lib-network-_propagate.md`) or a `topic-*`/`scan-*` entry. None are downstream-usage scans.
- **`.claude/skills/reasons/SKILL.md`** exists as a bundled skill doc but is not connected to any cross-repo search capability.

## Conclusion: what's missing

The observations are **insufficient** to measure real external usage — in fact they show the capability is **not implemented**. Three concrete gaps:

1. **No query mechanism** — nothing in the repo calls `api.github.com/search/code` (or alternatives such as Sourcegraph, grep.app, or the PyPI dependents graph).
2. **No credentials plumbing** — no code references `GITHUB_TOKEN`, so even authenticated search could not run anonymously at meaningful volume (GitHub code search requires auth).
3. **No scheduling** — the only workflow is `tests.yml`; a periodic job (e.g. weekly) that greps and stores counts would be required for a trend, not just a snapshot.

A minimal implementation would add a script (e.g. `scripts/measure_external_usage.py`) that hits `GET /search/code?q="import reasons_lib"` (and `"from reasons_lib"`) with a token, records per-repo hits, and run it from a new workflow — then wire the result into the Forge entry set alongside the existing `reasons_lib-*` docs.

## Topics to Explore

- [file] `pyproject.toml` — Line 5 (`name = "ftl-reasons"`) vs. the packaged import roots `reasons` and `reasons_lib`; these two names are what an external consumer's imports actually reference.
- [file] `.github/workflows/tests.yml` — The only CI workflow; a real external-usage scan would have to be added here or in a sibling workflow file.
- [general] `github-code-search-integration` — Endpoint, auth scopes, rate limits, and file-type qualifiers (`language:python`) for `/search/code` queries.
- [general] `alternative-usage-signals` — Sourcegraph, grep.app, Libraries.io dependents, and PyPI download stats as alternatives or complements to GitHub code search.
- [file] `.forge/proposed-entries.json` — Current auto-generated entry set; shows where a downstream-usage entry would need to slot in next to the existing `reasons_lib-*` entries.

## Beliefs

- `reasons-lib-has-no-external-usage-measurement-tooling` — No file in the repo references `api.github.com`, `search/code`, `GITHUB_TOKEN`, or "code search", so no automated external search currently exists.
- `ftl-reasons-publishes-reasons-and-reasons_lib` — `pyproject.toml` declares `packages = ["reasons", "reasons_lib"]`, so external consumers of the `ftl-reasons` wheel import `reasons_lib` by module name.
- `only-ci-workflow-is-tests` — `.github/workflows/tests.yml` is the sole workflow, and it does not perform any external-usage scan.
- `local-import-search-returns-zero-by-design` — The `import reasons_lib|from reasons_lib` search finds 0 matches because this repository is the library itself and does not import its own package by name.
- `forge-proposed-entries-contain-no-downstream-scans` — All 17 entries in `.forge/proposed-entries.json` describe internal `reasons_lib-*` modules or topic/scan entries; none reference downstream or external usage.
- `github-code-search-requires-token` — Any future cross-repo import count via GitHub Code Search would require a `GITHUB_TOKEN` with `read:packages`/`public_repo` scopes; no such token or plumbing exists in the repo.
