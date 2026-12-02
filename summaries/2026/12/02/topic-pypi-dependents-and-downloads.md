---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: Needed to estimate installed consumer exposure for the `ftl-reasons` distribution.

## Estimating Installed Consumer Exposure for `ftl-reasons`

### Short answer

**The gathered observations do not contain the data needed to estimate installed consumer exposure.** The two searches (`find_distribution_name_references`, `find_consumer_exposure_terms`) return only *repositories-internal* signal — git refs, doc mentions of install commands, and optional-dependency checks — none of which records who has actually installed the package. There is no telemetry, no counter, no install event, and no external registry data in the observations.

If the goal is to produce an actual number, the data must be sourced externally (PyPI stats) or the package must be instrumented (it currently is not).

---

### What the observations *do* establish

1. **The distribution name and current version.**
   `pyproject.toml` declares `name = "ftl-reasons"` (line 6) and `version = "0.59.0"` (line 7). Any exposure estimate must be scoped to this exact distribution string and this version (or version range).

2. **The distribution channel.**
   `README.md` only documents three install paths:
   - `pip install ftl-reasons`
   - `uv tool install ftl-reasons`
   - `uvx ftl-reasons <command>`
   All three resolve through **PyPI**. The `SKILL.md:25` reference to `uv tool install -e ~/git/ftl-reasons` is an editable local install and does not represent external consumer exposure.

3. **Runtime surface (what a "consumer" would be).**
   - `pyproject.toml` line 12: `dependencies = []` — zero runtime dependencies.
   - `pyproject.toml` lines 22–24: two console entry points, `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`.
   - `reasons/__init__.py` exports three dataclasses: `Justification` (line 4), `Node` (line 22), `Nogood` (line 43).
   - `reasons_lib/__init__.py` (lines 1–3) and `reasons_lib/api.py` (lines 1–3) are pure backwards-compatibility shims — meaning **importers may arrive under two package names**, `reasons` and `reasons_lib`. A count of import-only consumers must dedupe across both.

4. **The "consumer" hits in the search are misleading.**
   - `CHANGELOG.md:136` — "…returning dicts for CLI and tool-call consumers" refers to *API callers within* the library, not installed users.
   - `reasons/llm.py:282` — an `ImportError` when optional `api` deps are missing.
   - `tests/test_*.py` (`test_cluster.py:3,19,26`, `test_contradictions.py:382`, `test_derive.py:1028`, `test_api.py:1090`, `test_cli.py:1000`) — tests skip when optional deps are not installed.
   None of these emit or persist an install signal.

5. **The 145 `ftl-reasons` matches are almost entirely git metadata.**
   `.git/config:7` and `~30` lines of `.git/FETCH_HEAD` (lines 1–26 shown) are ref logs pointing at `github.com:benthomasson/ftl-reasons`. They record branch fetches by the maintainer, not consumer installs. This search should be excluded from any exposure calculation.

---

### What is missing to actually estimate exposure

To produce a defensible number you need at least one of:

- **PyPI download statistics** for `ftl-reasons` (e.g., the `pypistats.org` API, or the `file_downloads` table in Google BigQuery's public PyPI dataset). This is the canonical source for "installed consumer exposure" for a package delivered via `pip`/`uv`.
- **A telemetry hook** in the code. There is none. `reasons/api.py:1-16` opens with imports but exposes no counter, no `user-agent` beacon, no `install_id`, and `reasons/__init__.py` (full file) contains only dataclasses. If the maintainer wants first-party telemetry, it must be added — currently the only happens is test-time skips, not runtime metrics.
- **An install-tracking artifact** such as a `reasons stats` command or a `.reasons-telemetry` file. Neither appears in `README.md` or `pyproject.toml`.
- **GitHub clone/fork counts** for the upstream repo, which can corroborate PyPI numbers but is not the same population (source builds vs. binary installs).

Without one of the above, any "installed consumer exposure" figure is anecdotal. Searching the codebase for terms like `installed`/`consumer` cannot substitute for registry data — the observations demonstrate that clearly (10 total hits, all of them code/doc strings).

### Practical recommendation

1. Treat PyPI `file_downloads` for project `ftl-reasons` as the primary metric, sliced by `version == "0.59.0"` from `pyproject.toml:7` and by interpreter `requires-python = ">=3.10"` (`pyproject.toml:11`).
2. Subtract `uv`/`uvx` traffic only if the registry report distinguishes clients (it usually does not — flag that as an assumption).
3. If a first-party number is required, plan a follow-up change to add an opt-in install event; note that the current code has zero instrumentation.

---

## Topics to Explore

- [file] `pyproject.toml` — Source of truth for the distribution name (`ftl-reasons`), version (`0.59.0`), Python floor (`>=3.10`), and entry points (`reasons`, `reasons-mcp`); these bound any exposure query.
- [file] `README.md` — Documents the only supported install paths (`pip`, `uv tool`, `uvx`), confirming PyPI is the sole distribution channel.
- [general] `pypistats-ftl-reasons` — Look up `ftl-reasons` on pypistats.org or the BigQuery `file_downloads` table to get the real download counts absent from these observations.
- [general] `telemetry-instrumentation-gap` — Confirm no install/usage telemetry exists by scanning `reasons/api.py` and `reasons/__init__.py` for counters, beacons, or `install_id` fields; currently there are none.
- [general] `reasons-vs-reasons_lib-consumers` — `reasons_lib/__init__.py:1-3` and `reasons_lib/api.py:1-3` are shims, so importer counts must be deduplicated across the two package names when measuring library (not PyPI) exposure.

## Beliefs

- `ftl-reasons-distribution-has-no-telemetry` — The package emits no install or usage events; `reasons/__init__.py` (all 59 lines) and the first 200 lines of `reasons/api.py` contain only dataclasses and functional API functions, no counters or beacons.
- `ftl-reasons-name-maps-to-pyproject-project-name` — The distribution string `ftl-reasons` in `.git/config:7`, `CHANGELOG.md`, and `README.md` corresponds to `project.name = "ftl-reasons"` in `pyproject.toml:6`.
- `reasons_lib-is-a-shim-for-reasons` — `reasons_lib/__init__.py` and `reasons_lib/api.py` both re-export `reasons`/`reasons.api` via `import *`, so consumer counts must be deduplicated across the two names.
- `ftl-reasons-has-zero-runtime-dependencies` — `pyproject.toml:12` declares `dependencies = []`; all optional capabilities (`cluster`, `pg`, `mcp`, `api`, `llm`, etc.) live under `[project.optional-dependencies]` (lines 14–21).
- `installed-exposure-requires-external-pypi-data` — Because the codebase contains no install tracking, a consumer-exposure number must come from PyPI download statistics rather than any in-repo artifact.
