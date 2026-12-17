---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Query `deps.dev` / BigQuery for `ftl-reasons` dependents to see who actually consumes the distribution that ships `reasons_lib`.

# Querying deps.dev / BigQuery for `ftl-reasons` Dependents

## What we're actually looking for

The goal is to identify **which projects consume the `ftl-reasons` distribution**, which is the single PyPI package that ships both the `reasons` package and the `reasons_lib` backwards-compat shim.

From the observations:

- `pyproject.toml:6` — `name = "ftl-reasons"`
- `pyproject.toml:7` — `version = "0.59.0"`
- `pyproject.toml:31` — `packages = ["reasons", "reasons_lib"]`
- `reasons_lib/__init__.py:1` — `from reasons import *` (the entire shim)
- `CLAUDE.md:35` — `reasons_lib/` — backwards-compat shim

Because `reasons_lib` is *inside* the `ftl-reasons` distribution, any project that imports `reasons_lib` **must** declare `ftl-reasons` in its dependency manifest. deps.dev and BigQuery index those manifests — so a manifest-level query is the right first hop. But they cannot tell you whether the consumer imports `reasons` or `reasons_lib`; that requires source-level inspection (see caveat 1).

## How the query works

### deps.dev REST API (single-package, ad-hoc)

```bash
# 1. Confirm the package is indexed
curl -s https://api.deps.dev/v3alpha/systems/PYPI/packages/ftl-reasons | jq

# 2. Version metadata
curl -s https://api.deps.dev/v3alpha/systems/PYPI/packages/ftl-reasons/versions/0.59.0 | jq

# 3. Direct dependents of 0.59.0 (version-scoped)
curl -s https://api.deps.dev/v3alpha/systems/PYPI/packages/ftl-reasons/versions/0.59.0:dependents | jq
```

The `:dependents` endpoint returns *versions pinned exactly to 0.59.0*. Most consumers pin ranges (e.g. `>=0.50,<1`), so use BigQuery to catch those.

### BigQuery (fleet-wide, range-aware)

The public dataset is `bigquery-public-data.deps_dev_v1`. The `Dependencies` table has one row per (package, version) → (dependency, requirement).

```sql
-- Who declares ftl-reasons, at any version, and with what requirement?
SELECT DISTINCT
  d.Name           AS dependent_name,
  d.Version        AS dependent_version,
  d.Dependency.Requirement AS pinned_requirement
FROM `bigquery-public-data.deps_dev_v1.Dependencies` AS d
WHERE d.System = 'PYPI'
  AND d.Dependency.Name = 'ftl-reasons'
ORDER BY dependent_name;
```

Then resolve dependent packages to their upstream repos:

```sql
SELECT
  p.Name        AS dependent_name,
  p.Version     AS dependent_version,
  p.ProjectName AS dependent_repo
FROM `bigquery-public-data.deps_dev_v1.PackageVersionToProject` AS p
WHERE p.System = 'PYPI'
  AND (p.Name, p.Version) IN (
    SELECT (d.Name, d.Version)
    FROM `bigquery-public-data.deps_dev_v1.Dependencies` AS d
    WHERE d.System = 'PYPI'
      AND d.Dependency.Name = 'ftl-reasons'
  );
```

If you want to answer "who can *actually* reach 0.59.0", also filter on the parsed requirement version string — BigQuery stores the raw spec (`>=0.50,<1`) in `Dependency.Requirement`, not the resolved version, so semver-range parsing must happen client-side or in a UDF.

## Caveats that matter for this question

1. **deps.dev sees manifests, not imports.** Neither the API nor BigQuery can tell you whether a dependent imports `reasons_lib` or `reasons`. Both resolve to the same distribution (`ftl-reasons`). To answer "who imports `reasons_lib` specifically", you must do GitHub/code search (e.g. `"from reasons_lib import"`, `"import reasons_lib"`) or run import-graph analysis on candidate repos — the observations contain no such tooling.

2. **Coverage gap.** Only packages with public manifests and/or indexed upstream repos appear. Private/internal consumers, or projects that vendor the code (given zero runtime dependencies at `pyproject.toml:12`, vendoring is feasible), will be invisible.

3. **Version scoping.** `:dependents` on deps.dev is exact-version; BigQuery is set-of-requirements. Neither is "who has 0.59.0 installed today" — that is an installer-time resolution question deps.dev doesn't record.

4. **The shim is orphaned by design.** `reasons_lib/__init__.py:1` re-exports from `reasons`; it carries no independent metadata. So the distribution name (`ftl-reasons`) is the *only* queryable handle — nothing else in the manifest points at `reasons_lib`.

## What the observations don't provide

- **No existing query scripts/tooling** in the repo. The `deps.dev|BigQuery|dependents` grep matches (`.claude/skills/reasons/SKILL.md`, `reasons/compact.py`, `reasons/derive.py`, etc.) are all about **TMS "dependents"** — reverse-index edges in the belief network — not package consumers. Do not confuse the two.
- **No release history** beyond `0.59.0`, so we can't tell when `reasons_lib` was introduced or removed relative to any particular consumer.
- **No evidence the package is published to PyPI** — `pyproject.toml` defines the build, but publishing is a CI/release concern not shown here.
- **No PyPI JSON stats / download data**, which would be the complementary signal to deps.dev for "who actually installs it".

## Topics to Explore

- [general] `reasons-lib-shim-history` — When and why `reasons_lib` was introduced as an alias, so you can scope dependents to versions that actually needed the shim
- [file] `reasons/__init__.py` — The `__all__` / public API surface that `reasons_lib` re-exports; defines what a consumer can even import
- [general] `pypi-release-process` — Whether/where `ftl-reasons` is published; deps.dev indexing depends on it
- [file] `CHANGELOG.md` — Only in-repo record of the Python API layer (`CHANGELOG.md:136`); may hint at the shim's origin
- [general] `import-vs-declaration-analysis` — Techniques (GitHub code search, import-graph scanners) to upgrade a manifest-level answer to an actual `reasons_lib` importer list

## Beliefs

- `ftl-reasons-is-pypi-distribution — `pyproject.toml:6` names the distribution `ftl-reasons`, and `pyproject.toml:31` declares it ships both `reasons` and `reasons_lib`.
- `reasons-lib-replaces-reasons-import-path` — `reasons_lib/__init__.py:1` is exactly `from reasons import *`, making `reasons_lib` an import-path alias, not a separate library.
- `reasons-lib-requires-ftl-reasons` — Because both packages ship from the same distribution, any project importing `reasons_lib` must declare `ftl-reasons` in its manifest.
- `deps-dev-tracks-manifests-not-imports` — deps.dev and `deps_dev_v1.Dependencies` record declared package-version requirements, so they cannot distinguish `reasons_lib` importers from `reasons` importers.
- `ftl-reasons-has-zero-runtime-deps` — `pyproject.toml:12` sets `dependencies = []`, so `ftl-reasons` consumers are all *direct* dependents and none arrive transitively through it.
