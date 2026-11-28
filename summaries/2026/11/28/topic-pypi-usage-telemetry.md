---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Check PyPI download or import telemetry for `reasons_lib` consumption.

# Checking PyPI Download / Import Telemetry for `reasons_lib`

## Summary

**There is no in-repo telemetry for `reasons_lib` consumption** — neither download tracking nor import-time analytics. The library ships with zero runtime dependencies and no outbound network calls.

## Evidence

### 1. `reasons_lib` is a pure shim, not an instrumented package
The three inspected files under `reasons_lib/` are each three lines long and do nothing but re-export from the canonical `reasons` package:

- `reasons_lib/__init__.py` (3 lines): docstring + `from reasons import *`
- `reasons_lib/metadata.py` (3 lines): docstring + `from reasons.metadata import *`

Per `CLAUDE.md` lines 24 and 35, this split is deliberate: `reasons/` is the real importable module, and `reasons_lib/` exists only as a "backwards-compat shim — re-exports from `reasons/`." Any code added to `reasons_lib` would only matter for callers still on the legacy import path.

### 2. No telemetry/analytics dependencies declared
`pyproject.toml` declares `dependencies = []`. The optional extras (`test`, `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) cover testing, Postgres, clustering, MCP, and LLM providers — but none of them are analytics/telemetry SDKs. There is no `posthog`, `sentry-sdk`, `segment`, `mixpanel`, `amplitude`, or `pypistats` anywhere in the manifest.

The telemetry keyword search across the repo matched only a false positive in `reasons/build_wiki.py:25` (the word "segments" in a docstring about tokenizing node IDs). That is unrelated to usage tracking.

### 3. No outbound network calls from `reasons_lib`
Searching for `requests.`, `httpx.`, `urllib`, `fetch(`, `post(`, `send(`, `track(`, `report(` inside `reasons_lib` returned **0 matches**. Importing `reasons_lib` triggers a `from reasons import *` (a side-effect-free dataclass re-export from `reasons/__init__.py`), so there is no hook point where an import event could be transmitted.

### 4. The distribution name is not `reasons_lib`
`pyproject.toml` declares `name = "ftl-reasons"` (version `0.58.0`). `CHANGELOG.md:110` records that this is what gets published: *"Published to PyPI as `ftl-reasons`."* `README.md:20` instructs users to `pip install ftl-reasons`. So any PyPI download stats you could look up would be keyed off **`ftl-reasons`**, not `reasons_lib` — the latter is only an import name and is not a separately distributed wheel.

### 5. No internal consumers to measure
Searching the codebase for `import reasons_lib` / `from reasons_lib` returns **0 matches**. The shim has no internal call sites, so you cannot infer consumption from the repo itself; the only unknown is external users.

## What "telemetry" would require (and what's missing)

To actually answer "how much is `reasons_lib` consumed?", you would need data the repo does not contain:

1. **Download counts** — must come from an external service keyed to the distribution name `ftl-reasons`:
   - `pypistats.org` / `pepy.tech` public APIs
   - Google BigQuery public PyPI dataset (`bigquery-public-data.pypi.file_downloads`, filtered on `project = 'ftl-reasons'`)
   - Warehouse's own `/stats` or JSON API
2. **Import counts** — not observable from the source tree; you would need either (a) an optional import-time beacon, which this package deliberately does not have, or (b) an out-of-band survey / README request.
3. **Which import name users pick** (`reasons` vs `reasons_lib`) — not separable from download stats, because both ship in the same `ftl-reasons` wheel (confirmed by `[tool.setuptools] packages = ["reasons", "reasons_lib"]` in `pyproject.toml`). The only signal is that `reasons_lib/__init__.py` is a 3-line shim, suggesting the maintainers treat it as legacy and want users on `import reasons`.

## Topics to Explore

- [file] `pyproject.toml` — Confirms `dependencies = []` and shows how the `ftl-reasons` distribution maps to the `reasons` + `reasons_lib` import names
- [file] `reasons/__init__.py` — The real import target behind the shim; verify it has no side effects that could be a tracking hook
- [general] `pypistats-ftl-reasons` — Query pypistats.org or BigQuery for download counts of `ftl-reasons`; there is no in-repo way to measure this
- [general] `reasons_lib-deprecation-path` — The shim's docstring says "use `import reasons` instead"; check the CHANGELOG for a planned removal
- [file] `CHANGELOG.md` — Confirm publication history and whether `reasons_lib` was ever more than a re-export shim

## Beliefs

- `reasons-lib-is-not-on-pypi` — `reasons_lib` is an import-only shim; the published distribution is `ftl-reasons` (pyproject.toml `name`, CHANGELOG.md:110)
- `reasons-lib-has-no-telemetry-dependencies` — `dependencies = []` in `pyproject.toml` and zero analytics/telemetry extras are declared
- `reasons-lib-makes-no-network-calls` — The search for requests/httpx/urllib/track/report patterns inside `reasons_lib` returned 0 matches
- `reasons-lib-re-exports-reasons` — `reasons_lib/__init__.py` consists solely of `from reasons import *`, making it a backwards-compat shim
- `reasons-lib-has-no-internal-consumers` — A repo-wide search for `import reasons_lib` / `from reasons_lib` returned 0 matches
- `ftl-reasons-has-zero-runtime-dependencies` — `pyproject.toml` sets `dependencies = []`; all extras are optional and none are telemetry-related
