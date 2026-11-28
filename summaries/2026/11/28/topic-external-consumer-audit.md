---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: How to search package registries or downstream repos for `from reasons import dataclass`, `from reasons import field`, or `from reasons_lib import *` outside this repository.

## How to search for these imports outside the repository

The key distinction is **distribution name vs. import name**:

- The PyPI distribution is **`ftl-reasons`** — `pyproject.toml:5`, and `CHANGELOG.md:110` confirms it was published to PyPI as `ftl-reasons`.
- The importable packages are **`reasons`** and **`reasons_lib`** — `pyproject.toml:31`.
- `reasons/__init__.py:2` does `from dataclasses import dataclass, field`, so `from reasons import dataclass` and `from reasons import field` resolve today because those names leak out of the package namespace. The observed file has no `__all__`, so they are also picked up by `from reasons import *`.
- `reasons_lib/__init__.py:2` is exactly `from reasons import *`, so `from reasons_lib import *` re-exports the `reasons` namespace. `CLAUDE.md:35` describes `reasons_lib/` as a backwards-compat shim.
- The only in-repo match for the target import search is `reasons_lib/__init__.py:2`. The observations do **not** include any downstream or registry search results.

### 1. Search package registries for the distribution

Do not search PyPI for `reasons_lib` as if it were a distribution. Search for `ftl-reasons`.

```bash
# Inspect PyPI metadata
curl -s https://pypi.org/pypi/ftl-reasons/json \
  | jq '.info | {name, version, requires_dist, project_urls}'
```

Useful registry / dependency sites:

- `https://pypi.org/project/ftl-reasons/`
- `https://libraries.io/pypi/ftl-reasons`
- `https://deps.dev/pypi/ftl-reasons`

Then search downstream manifests for the distribution name:

```bash
rg -n 'ftl-reasons' \
  --glob 'requirements*.txt' \
  --glob 'pyproject.toml' \
  --glob 'poetry.lock' \
  --glob 'Pipfile*' \
  --glob 'uv.lock'
```

To inspect the published package itself, download and grep its sdist/wheel:

```bash
python -m pip download --no-deps ftl-reasons==0.58.0 -d /tmp/ftl-reasons
# extract the wheel/sdist, then:
rg -n 'from\s+(reasons|reasons_lib)\s+import\s+(\*|dataclass|field)' /tmp/ftl-reasons
```

PyPI metadata is useful for finding the distribution, releases, project links, and optional extras, but PyPI does **not** provide full-text source-code search across packages. You generally need to download the package or use an external code search engine.

### 2. Search downstream repositories with code search

Search for the literal import strings, but use regex to avoid missing variants like `from reasons import dataclass, field`.

GitHub code search / grep.app / Sourcegraph queries:

```text
"from reasons import dataclass"
"from reasons import field"
"from reasons_lib import *"
"reasons_lib"
"ftl-reasons"
```

More robust Sourcegraph-style regex:

```text
context:global lang:python patterntype:regexp from\s+reasons\s+import\s+.*\b(dataclass|field)\b
context:global lang:python patterntype:regexp from\s+reasons_lib\s+import\s+\*
```

For a local clone of many downstream repos:

```bash
rg -n -g '*.py' \
  -e 'from\s+reasons\s+import\s+.*\b(dataclass|field)\b' \
  -e 'from\s+reasons_lib\s+import\s+\*' \
  /path/to/downstream-repos
```

### 3. Disambiguate false positives

`from reasons import dataclass` is a risky search term by itself because `reasons` is a generic module name and could refer to:

- a local `reasons.py`;
- another PyPI package;
- vendored code;
- this package.

Use `reasons_lib` as a higher-signal marker because it is a specific compatibility shim (`CLAUDE.md:35`, `CHANGELOG.md:136`). For `from reasons import ...`, confirm the repository actually depends on `ftl-reasons`, or inspect the resolved package source.

### 4. Recommended search order

1. Search `ftl-reasons` in dependency manifests.
2. Search `reasons_lib` in Python code.
3. Search exact `from reasons_lib import *`.
4. Search `from reasons import dataclass` / `field` with regex.
5. Confirm any hit by checking the repo’s dependency on `ftl-reasons`.

The observations are insufficient to tell you whether such downstream usage actually exists. They only establish that the re-exports are currently possible and that the only in-repo match is the `reasons_lib/__init__.py:2` shim.

## Topics to Explore

- [file] `pyproject.toml` — Defines the distribution name `ftl-reasons` and the two importable packages `reasons` and `reasons_lib`.
- [file] `reasons/__init__.py` — Shows the accidental top-level exposure of `dataclass` and `field` from `dataclasses`.
- [file] `reasons_lib/__init__.py` — Contains the `from reasons import *` backwards-compatibility shim.
- [general] `package-registry-reverse-dependency-search` — How Libraries.io, deps.dev, and manifest searches can identify downstream consumers of `ftl-reasons`.
- [general] `public-code-search-query-design` — How to use GitHub code search, Sourcegraph, and grep.app with regexes that catch import variants without excessive false positives.

## Beliefs

- `ftl-reasons-distribution-provides-reasons-and-reasons-lib` — `pyproject.toml:5` names the distribution `ftl-reasons`, and `pyproject.toml:31` declares packages `["reasons", "reasons_lib"]`.
- `reasons-exposes-dataclass-and-field` — `reasons/__init__.py:2` imports `dataclass` and `field` at module scope; the observed file has no `__all__`.
- `reasons-lib-is-a-star-reexport-shim` — `reasons_lib/__init__.py:2` contains `from reasons import *  # noqa: F401,F403`, and `CLAUDE.md:35` calls it a backwards-compat shim.
- `ftl-reasons-has-no-required-runtime-dependencies` — `pyproject.toml:11` sets `dependencies = []`; all third-party packages are optional extras.
- `in-repo-search-found-no-direct-dataclass-or-field-import-from-reasons` — The reported target-import search matched only `reasons_lib/__init__.py:2`, not direct `from reasons import dataclass` or `from reasons import field` usage.
