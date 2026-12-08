---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Query deps.dev and libraries.io for the *distribution* name `ftl-reasons`, since `reasons_lib` will return nothing at the registry layer.

# Querying deps.dev / libraries.io for `ftl-reasons`, not `reasons_lib`

## The core distinction: distribution name vs. import name

In Python, the name you `pip install` (the **distribution** name, declared in `pyproject.toml` / `setup.cfg` / `setup.py`) is not necessarily the name you `import`. deps.dev and libraries.io both index packages by their **distribution** name on PyPI, not by the importable module name. So:

- **Distribution name** → `ftl-reasons` (the PyPI package name)
- **Import names** → `reasons` (canonical) and `reasons_lib` (compatibility shim)

Querying `reasons_lib` against deps.dev or libraries.io therefore returns nothing, because `reasons_lib` was never published as a distribution — it is only an internal alias module.

## Evidence from the observations

1. **`reasons_lib` is only a shim, not a distribution.**
   - `reasons_lib/network.py` is **3 lines** long and starts with `"""Backwards-compatibility shim — use ``from reasons.network`` instead."""` then does `from reasons.network import *`.
   - The real implementation lives in `reasons/network.py` (1002 lines) — see `read_reasons_network_module`.
   - Therefore `reasons_lib` is a historical import alias (likely from when the project was named differently), never a publishable package.

2. **The git remote points at `ftl-reasons`, not `reasons-lib`.**
   - `.git/config:7` contains `url = git@github.com:benthomasson/ftl-reasons.git`.
   - The `find_ftl_reasons_references` scan reports 149 matches for `ftl-reasons` (the first 27 shown live under `.git/`). GitHub repo names on PyPI releases almost always match the distribution name, so `ftl-reasons` is the distribution identifier that PyPI (and therefore deps.dev / libraries.io) will have indexed.

3. **`reasons_lib` never appears in any registry-lookup context.**
   - `find_reasons_lib_registry_references` reports **0 matches** — nothing in the code treats `reasons_lib` as a package name.

4. **The word "registry" in this repo means something unrelated.**
   - All 9 matches from `find_registry_lookup_code` refer to **`beliefs.md` registries** — i.e., an in-app logical claim registry (`reasons/import_beliefs.py:209-211`, `reasons/api.py:1966`, `reasons/cli.py:3786`, `reasons/pg.py:2423-2424`).
   - None of these touch PyPI, deps.dev, or libraries.io. This is important context: when you introduce a deps.dev/libraries.io client, do **not** reuse any existing "registry" helper — those operate on `beliefs.md`.

5. **No deps.dev / libraries.io integration exists yet.**
   - `find_deps_dev_usage` → 0 matches.
   - `find_libraries_io_usage` → 0 matches.
   - So the correct query target today is not wired into the codebase; you're adding it. Whatever you write must fall back to `ftl-reasons` as the package identifier.

## Practical implication

When you query deps.dev at `https://api.deps.dev/v3/systems/pypi/packages/ftl-reasons` (and libraries.io at `https://libraries.io/api/pypi/ftl-reasons`) you will get the actual dependency graph, release history, and advisories. Querying `reasons_lib` or `reasons` at either endpoint returns a 404 / empty payload because neither has been published under those names.

## What's missing to confirm 100%

The observations do **not** include `pyproject.toml`, `setup.cfg`, or `setup.py`, so the distribution name `ftl-reasons` is inferred from the GitHub remote (`.git/config:7`), not asserted by the packaging manifest. Before relying on `ftl-reasons` in a live client, verify:

- `[project].name = "ftl-reasons"` (or `name = ftl-reasons` under `[metadata]`) in the packaging manifest.
- That a PyPI release exists and is the one whose deps.dev page you want to consume.

If the manifest is missing or names the package differently, adjust the query strings accordingly.

## Topics to Explore

- [file] `reasons_lib/network.py` — The 3-line shim; confirms `reasons_lib` is not a real package name
- [file] `reasons/network.py` — The canonical 1002-line implementation the shim delegates to
- [file] `pyproject.toml` — Verify the declared distribution name (`ftl-reasons`) and version before wiring the registry client
- [general] `distribution-vs-import-name` — The Python packaging convention that makes the `ftl-reasons` vs. `reasons_lib` distinction necessary
- [general] `beliefs-md-registry` — Why `grep registry` in this repo is a red herring; explains `reasons/import_beliefs.py` and `reasons/pg.py` matches

## Beliefs

- `ftl-reasons-is-distribution-name` — The git remote at `.git/config:7` is `git@github.com:benthomasson/ftl-reasons.git`, matching the PyPI-facing distribution name a registry client should query.
- `reasons-lib-is-compat-shim` — `reasons_lib/network.py` contains only a docstring and `from reasons.network import *`, so it is an import alias, not a publishable distribution.
- `reasons-network-is-canonical` — `reasons/network.py` (1002 lines) is the canonical implementation of the dependency network; `reasons_lib` is deprecated in favor of `reasons`.
- `no-existing-deps-dev-client` — `find_deps_dev_usage` and `find_libraries_io_usage` both report 0 matches, so a deps.dev/libraries.io client must be added rather than extended.
- `registry-matches-are-beliefs-md` — All 9 `registry` matches (`reasons/import_beliefs.py`, `reasons/api.py:1966`, `reasons/cli.py:3786`, `reasons/pg.py:2423-2424`, tests) refer to `beliefs.md` import, not PyPI/deps.dev/libraries.io.
