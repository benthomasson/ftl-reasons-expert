---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: How Libraries.io, deps.dev, and manifest searches can identify downstream consumers of `ftl-reasons`.

## How Libraries.io, deps.dev, and manifest searches can identify downstream consumers of `ftl-reasons`

Short version: these three mechanisms do not look at this repository at all — they look at **package registries** (PyPI) and **consumer repositories**. What this repo contributes is the *identity* of the package. Everything else depends on whether `ftl-reasons` is actually published and whether downstream projects declare it.

### 1. The identity this repo exposes (the lookup key)

The only input these tools need from this repo is the distribution name and where to find it:

- `pyproject.toml` line 6: `name = "ftl-reasons"` — the distribution name that PyPI, Libraries.io, and deps.dev index.
- `pyproject.toml` line 7: `version = "0.59.0"` — the release that consumers pin.
- `README.md` (`## Install` section): `pip install ftl-reasons`, `uv tool install ftl-reasons`, `uvx ftl-reasons <command>` — confirms the intended public consumption channel.
- `pyproject.toml` line 31: `packages = ["reasons", "reasons_lib"]` — the *import* name differs from the *distribution* name. Manifest search must target `ftl-reasons` in dependency declarations, not `reasons`.

### 2. Libraries.io

Libraries.io builds its index by scanning **package-manager registries** (PyPI, npm, Maven, etc.) and then **public consumer manifests** to construct a dependency graph. Its "Dependent Packages" endpoint answers "who declares `ftl-reasons` as a dependency?"

For `ftl-reasons` this implies:
- The package must be published to PyPI (README install instructions suggest this is intended, but the repo contains no publish workflow — see §5).
- Consumers must list `ftl-reasons` in a manifest that Libraries.io crawls (e.g. `requirements.txt`, `pyproject.toml`, `setup.cfg`, `Pipfile`, `poetry.lock`).
- The repo itself shows **zero** references to Libraries.io (`libraries_io_references.total_count = 0`), so there is no in-repo configuration, badge, or integration — discovery is entirely external and registry-driven.

### 3. deps.dev

deps.dev aggregates the same underlying data (registry metadata + manifests) into a cross-ecosystem dependency graph and exposes a "dependents" view per package version. For a PyPI package it would answer the same question — which published versions of other PyPI packages depend on `ftl-reasons`.

Same preconditions as Libraries.io:
- Published on PyPI,
- Consumers publish manifests to PyPI,
- No references in this repo (`deps_dev_references.total_count = 0`), so it is purely an external query surface.

One thing to note: `pyproject.toml` line 12 is `dependencies = []`. `ftl-reasons` is a **leaf** in the dependency graph — it has no transitive dependents through its own deps. Any consumer discovered via deps.dev or Libraries.io arrived by declaring `ftl-reasons` directly.

### 4. Manifest search (GitHub code search / grep across public repos)

This is the hand-rolled, registry-independent method: search public files for the literal string `ftl-reasons` in dependency manifests, e.g.:

- `requirements.txt`, `constraints.txt`
- `pyproject.toml` (`[project] dependencies`, `[tool.poetry.dependencies]`)
- `setup.py`, `setup.cfg`
- `Pipfile`, `environment.yml`
- `uv.lock`, `poetry.lock`, `pdm.lock`
- `Dockerfile` lines containing `pip install ftl-reasons`
- CI YAML lines containing `uvx ftl-reasons` or `pip install ftl-reasons`

Two caveats visible in the observations:

- The repo's own `manifest_search_terms` scan returned `total_count = 0` — this repo contains no manifest that consumes other packages, so it cannot be found by manifest search as a *consumer* (it can only be found if someone else's manifest names `ftl-reasons`).
- The 148 `ftl-reasons` string matches in `ftl_reasons_references.matches` are all **self-references** from `.git/config`, `.git/FETCH_HEAD`, and `.git/logs/...` — e.g. `url = git@github.com:benthomasson/ftl-reasons.git` (`.git/config:7`) and many `FETCH_HEAD` lines. These are git remotes/branches of the same project, not downstream consumers.
- The single `downstream|consumer` match at `reasons/report_gated.py:24` ("…its downstream impact (number of …)") refers to dependents in the *belief graph*, not package consumers — a false positive for this search pattern.

### 5. What is missing to actually answer "who consumes `ftl-reasons`?"

The observations are **insufficient** to enumerate real downstream consumers:

- No evidence of PyPI publication: `github_workflow_publish_refs.total_count = 0` and no `.github/workflows/*` files appear. Without a published release, Libraries.io and deps.dev have no entry to index.
- No lockfiles, no CI config, no consumer references anywhere in the repo.
- No reverse-dependency snapshot (e.g. PyPI JSON API `/pypi/ftl-reasons/json` dependents, deps.dev `dependents` response, or a Libraries.io API result) is included.
- Private consumers, vendored copies, and `uvx ftl-reasons` invocations that never appear in a manifest will never be found by any of these three mechanisms.

So the correct reading of the observations is: the repo declares the *name* `ftl-reasons` (a valid lookup key for all three tools), but nothing in this repo proves the package is published or that any consumer exists.

## Topics to Explore

- [file] `pyproject.toml` — Confirms the distribution name (`ftl-reasons`), version (`0.59.0`), and empty runtime `dependencies`; these determine what registry lookups and reverse-dep queries will return.
- [general] `pypi-publishing-status` — Verify whether `ftl-reasons` is actually on PyPI; both Libraries.io and deps.dev cannot return consumers without a published release.
- [general] `reverse-dependency-query` — Query deps.dev's dependents endpoint and Libraries.io's dependent-packages API for `ftl-reasons` to see what they return today.
- [general] `manifest-grep-patterns` — Build the exact search patterns (`ftl-reasons` in `requirements.txt`, `uv.lock`, `poetry.lock`, `Dockerfile`, CI YAML) used to find consumers outside the registry graph.
- [file] `reasons/report_gated.py` — Line 24's "downstream impact" wording is belief-graph jargon, not package consumption; worth reading to avoid false-positive matches.

## Beliefs

- `distribution-name-is-ftl-reasons` — `pyproject.toml` line 6 declares the distribution name `ftl-reasons`, which is the key used by PyPI, Libraries.io, and deps.dev lookups.
- `import-package-name-differs-from-distribution-name` — `pyproject.toml` line 31 ships modules named `reasons` and `reasons_lib`, so manifest searches for downstream consumers must grep for `ftl-reasons`, not `reasons`.
- `ftl-reasons-has-no-runtime-dependencies` — `pyproject.toml` line 12 sets `dependencies = []`, making `ftl-reasons` a leaf in dependency graphs with no transitive dependents.
- `repo-contains-no-dependency-manifest` — The `manifest_search_terms` scan returned zero matches, so this repo does not declare itself as a consumer of any package.
- `ftl-reasons-references-in-repo-are-self-references` — All 148 `ftl-reasons` string matches originate from `.git/config` and `.git/FETCH_HEAD` pointing at `github.com:benthomasson/ftl-reasons`, not at downstream projects.
- `ftl-reasons-codebase-has-no-registry-integrations` — `libraries_io_references.total_count` and `deps_dev_references.total_count` are both 0, confirming consumer discovery is entirely external to this codebase.
