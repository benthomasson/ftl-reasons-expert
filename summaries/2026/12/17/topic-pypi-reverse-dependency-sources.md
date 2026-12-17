---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: How to actually answer "who depends on ftl-reasons" via deps.dev, libraries.io, or the BigQuery PyPI dataset.

# How to answer "who depends on `ftl-reasons`"

## TL;DR

The observations you have are all about **the `ftl-reasons` repo itself** — they do **not** contain any reverse‑dependency data. To answer "who depends on `ftl-reasons`" you have to hit three external sources, in this order, because they answer three slightly different questions:

| Source | Answers | Coverage |
|---|---|---|
| deps.dev | "is anyone tracking this at all, and how many dependents?" | summary counts, best for npm/Go, weaker for PyPI |
| libraries.io `/dependents` | "which named PyPI projects declare `ftl-reasons`?" | metadata-declared dependents |
| BigQuery `pypi.distribution\_metadata` | "which uploaded wheels/sdists ever contain `ftl-reasons` in `Requires-Dist`?" | every uploaded artifact, deduped |

None of them capture **`uvx ftl-reasons`** or **`uv tool install ftl-reasons`** users, and the `pyproject.toml` says this is exactly how a lot of adoption will happen.

## Step 0 — Pin down the package identity first

Don't guess the name. From `pyproject.toml` (lines 1‑9):

```toml
[project]
name = "ftl-reasons"
version = "0.59.0"
requires-python = ">=3.10"
dependencies = []
```

And in `CHANGELOG.md:110`:

> `- Published to PyPI as `ftl-reasons``

So the query key for all three sources is **`ftl-reasons`** (system `pypi`), not `reasons`, `reasons_lib`, or `rms`. The `[project.scripts]` block in the same file exposes both `reasons` (`reasons.cli:main`) and `reasons-mcp` (`reasons.mcp_server:main`), and `[tool.setuptools] packages = ["reasons", "reasons_lib"]` — this matters later for source‑level searches, but not for the reverse‑dep query.

Also note `dependencies = []`. This means `ftl-reasons` is not a dependency of anything else **and is itself dependency‑free**; when you look at deps.dev you will see an empty forward dep graph. That is a sanity check that you are on the right package page — anything that shows a big dependency tree means you're looking at a different package.

## Step 1 — deps.dev: quick "is this on the radar?"

Open the package page:

```
https://deps.dev/pypi/ftl-reasons
```

Equivalent API call:

```
GET https://api.deps.dev/v3/systems/pypi/packages/ftl-reasons
```

That returns the version list. The **Dependents** tab on the package page is the only place deps.dev shows reverse edges. Two important caveats for this query:

- deps.dev's dependents index is strongest for npm and Go. For PyPI it is much thinner and, in practice, surfaces **counts more often than an enumerable list**. Treat it as "does anyone in the ecosystem know about this?", not "here is the definitive list".
- The public `v3` API (`GetDependencies`, `GetVersion`, `GetPackage`) is a **forward** API — it answers "what does `ftl-reasons` depend on?", not "what depends on `ftl-reasons`?". There is no symmetric public "list me the dependents" endpoint you can `curl` for PyPI.

So use deps.dev as a **pre‑flight** (is the package indexed, how many versions, how many dependents at a glance) and move to libraries.io / BigQuery for the actual names.

## Step 2 — libraries.io: get the named list

libraries.io is the fastest path to concrete `pypi` project names. Its `/dependents` endpoint is exactly the query you want:

```
GET https://libraries.io/api/pypi/ftl-reasons/dependents?api_key=<KEY>&per_page=100&page=1
```

- Get a free key from https://libraries.io/account.
- Response is paginated. Iterate `page` until `length < per_page`.
- Each entry's `name` / `platform` / `latest_stable_release_number` gives you the consumer.
- Also look at `GET https://libraries.io/api/pypi/ftl-reasons` — `dependent_repos_count` and `dependents_count` are cheap sanity numbers.

**Why this catches what deps.dev misses:** libraries.io ingests PyPI metadata at package‑release time, so any wheel/sdist whose `Requires-Dist` contains `ftl-reasons` (including optional extras like `ftl-reasons[mcp]` — see the `[project.optional-dependencies]` block in `pyproject.toml`) will show up here.

**What it still misses:** source-only consumers. Nothing in `pyproject.toml` stops someone from `pip install git+https://github.com/benthomasson/ftl-reasons` (the git remote in `.git/config:7`). Those installs never touch PyPI, so libraries.io never sees them.

## Step 3 — BigQuery: ground truth from PyPI metadata

The public table is:

```
bigquery-public-data.pypi.distribution_metadata
```

Schema you care about: `name STRING`, `version STRING`, `requires_dist ARRAY<STRING>`, `requires_python STRING`. `requires_dist` is a repeated field whose elements look like `numpy (>=1.20)` or `ftl-reasons[mcp] (>=0.59.0)`.

The query:

```sql
SELECT DISTINCT name
FROM `bigquery-public-data.pypi.distribution_metadata`
WHERE EXISTS (
  SELECT 1
  FROM UNNEST(requires_dist) AS r
  WHERE REGEXP_CONTAINS(LOWER(r), r'^\s*ftl-reasons(\[[^]]*\])?\s*([<>=!~;( ]|$)')
)
ORDER BY name;
```

Notes:

- `UNNEST` + `EXISTS` is the correct shape — `requires_dist` is an array, so a `WHERE requires_dist LIKE …` will not compile.
- The regex must anchor and allow the extras form `ftl-reasons[...]` because of the `[project.optional-dependencies]` block in `pyproject.toml`.
- `DISTINCT name` is essential: PyPI metadata is **per version**, so a single consumer with 50 releases yields 50 rows.
- Do **not** use `bigquery-public-data.pypi.file_downloads` for this. It records downloads, not the requiring project's metadata; it cannot tell you who depends on `ftl-reasons`, only how many people downloaded it.
- The table is periodically refreshed but is a snapshot — check `MAX(timestamp)` in your run before treating a "0 rows" answer as proof nobody depends on it.
- 1 TB/month free tier is far more than this query needs.

BigQuery will agree with libraries.io on the "declared a dependency on `ftl-reasons`" set. If they disagree, the difference is almost always an artifact that was uploaded between libraries.io's last crawl and the BigQuery snapshot.

## Step 4 — GitHub code search for the users no registry can see

This is the step people skip, and for `ftl-reasons` it is where most real users are. The `pyproject.toml` `[project.scripts]` block, plus `README.md`'s install section (`pip install ftl-reasons`, `uv tool install ftl-reasons`, `uvx ftl-reasons <command>`), tells you the tool is designed to be consumed as a CLI. A project that only runs `uvx ftl-reasons init` never declares a `Requires-Dist` entry, so libraries.io and BigQuery will both return nothing — yet that project absolutely depends on `ftl-reasons`.

Search GitHub for, at minimum:

- `"uvx ftl-reasons"` (in `language:yaml`, `language:toml`, `language:markdown`)
- `"uv tool install ftl-reasons"`
- `"pip install ftl-reasons"`
- `"ftl-reasons"` in `Dockerfile` / `Justfile` / `.github/workflows/*`
- `"from reasons import"` and `"import reasons_lib"` — if a downstream source file imports `reasons_lib`, it is pinned to `[tool.setuptools] packages = ["reasons", "reasons_lib"]`, and `CLAUDE.md` calls `reasons_lib` a **backwards‑compat shim**. That means the code you find in the wild is either new (uses `reasons`) or old (uses `reasons_lib`); the two together give you a better picture of the codebase's dependency footprint than the registry lists do.
- The rename history: `.git/packed-refs:100` shows `refs/remotes/origin/rename-reasons-lib-to-reasons`, and `CLAUDE.md:5` says the tool was "previously called `rms`". Old downstream codebases may still reference `rms`. Search that too and note it in your report.

## Putting the answer together

A credible answer to "who depends on `ftl-reasons`" therefore has three tiers:

1. **Package‑level dependents** — the union of libraries.io `/dependents` and the BigQuery query. Small, precise, verifiable.
2. **Container/tool users** — GitHub hits for `uvx ftl-reasons` / `pip install ftl-reasons` / `FTL_REASONS_*` env keys. Bigger, less formal, still real.
3. **Import‑level consumers** — GitHub hits for `import reasons` and `import reasons_lib`, **minus** copies of the `ftl-reasons` repo itself. Distinguishes people consuming the library API from people running the CLI (see `reasons/api.py` for the "Functional Python API" that `CLAUDE.md:19` says is "for CLI + LangGraph" — LangGraph consumption is a real signal, since `pyproject.toml` pins `langchain-anthropic` / `langchain-google-vertexai` in `[project.optional-dependencies]` `llm`).

Report "0 dependents" only after all three are zero — and after noting explicitly that `uvx`/`uv tool install` usage is not observable from any of these sources.

## What's missing from the observations (and why you still need it)

- No libraries.io API key, no GCP project ID, no BigQuery dataset audit. You must supply those.
- No deployment/build logs, so the actual call volume of the deps.dev Dependents tab for PyPI is not established here — verify against the live page before quoting a count.
- No evidence of a `reasons` alias on PyPI. `[project.name] = "ftl-reasons"` is authoritative per `pyproject.toml`, but if a maintainer ever publishes `reasons` or `rms` separately, those would be additional reverse‑dep keys. Confirm from `CHANGELOG.md` around line 110 and the PyPI project page.
- No access to GitHub's code‑search API in these observations; you'll need a token for the `uvx`/`import` searches in Step 4.

## Topics to Explore

- [file] `pyproject.toml` — The authoritative spec for the package name, version, entry points, and extras that all three reverse‑dep queries key off.
- [general] `libraries-io-pypi-dependents-endpoint` — Response shape and pagination behavior of `GET /api/pypi/{name}/dependents`, including how it handles extras like `ftl-reasons[mcp]`.
- [general] `bigquery-pypi-requires-dist` — The `UNNEST(requires_dist)` pattern and the extras‑aware regex needed to avoid missing `ftl-reasons[...]` consumers.
- [file] `CHANGELOG.md` — Line 110 establishes PyPI publication; the surrounding rename history explains why `rms` and `reasons_lib` must be part of the search terms.
- [general] `github-code-search-for-cli-adoption` — Techniques for finding `uvx`/`pip install`/`import reasons_lib` users that no package registry records.

## Beliefs

- `ftl-reasons-publishes-on-pypi` — `pyproject.toml` declares `name = "ftl-reasons"`, and `CHANGELOG.md:110` records "Published to PyPI as `ftl-reasons`", making `ftl-reasons` the correct key for deps.dev, libraries.io, and BigQuery.
- `ftl-reasons-has-zero-runtime-dependencies` — `pyproject.toml` sets `dependencies = []`; all third‑party imports are behind extras (`test`, `pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`), so its forward‑dep graph in deps.dev will be empty.
- `ftl-reasons-ships-two-console-scripts` — `[project.scripts]` in `pyproject.toml` exposes `reasons = "reasons.cli:main"` and `reasons-mcp = "reasons.mcp_server:main"`, so a large share of users install it as a tool rather than as a library.
- `ftl-reasons-exposes-reasons-and-reasons_lib` — `[tool.setuptools].packages = ["reasons", "reasons_lib"]` and `CLAUDE.md` describe `reasons_lib` as a backwards‑compat shim, so source‑level dependent searches must cover both import names.
- `pypi-reverse-dep-apis-miss-cli-installs` — libraries.io and BigQuery `pypi.distribution_metadata` only capture projects that declare `ftl-reasons` in `Requires-Dist`; `uvx ftl-reasons` and `uv tool install ftl-reasons` usages documented in `README.md` are invisible to both.
