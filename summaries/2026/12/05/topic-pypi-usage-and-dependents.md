---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Check package download/dependency data to estimate external blast radius.

## What this check is trying to determine

For **external blast radius**, you want to know: if `ftl-reasons` changes, breaks, or pulls in a compromised dependency, which external users are exposed and to what dependency graph? The repo gives you package identity, declared dependencies, extras, entry points, and install instructions. It does **not** give download counts or a resolved transitive dependency graph.

## Evidence from the repository

### Distribution identity and external reach

- `pyproject.toml:5` declares the package name as `ftl-reasons`.
- `pyproject.toml:6` declares version `0.59.0`.
- `CHANGELOG.md:110` says it was “Published to PyPI as `ftl-reasons`”; `CHANGELOG.md:115` mentions “PyPI packaging with readme and license.”
- `README.md:20` documents `pip install ftl-reasons`.
- `README.md:32` documents `uvx ftl-reasons <command>`.
- `.claude/skills/reasons/SKILL.md:27` documents fallback usage as `uvx --from ftl-reasons reasons $ARGUMENTS`.

So the external blast radius is not just repo-local. It includes PyPI/`pip`/`uvx` consumers, but the observations do not include actual download counts.

### Core runtime dependency surface is intentionally small

- `pyproject.toml:11` declares `dependencies = []`.
- `pyproject.toml:10` declares `requires-python = ">=3.10"`.

That means a **base install** of `ftl-reasons` does not pull third-party runtime packages. The core external blast radius is therefore mostly the package’s own code, plus Python-version compatibility constraints. This is a materially smaller surface than a package with mandatory runtime dependencies.

### Optional extras are where the external dependency blast radius expands

`pyproject.toml:14-23` defines optional dependency groups:

| Extra | External dependency surface |
|---|---|
| `test` | `pytest`, `pytest-cov`, `pyyaml` — dev/test only |
| `pg` | `psycopg[binary]>=3.1` |
| `test-pg` | `psycopg[binary]>=3.1`, `pytest`, `pytest-cov` |
| `cluster` | `sentence-transformers>=2.2`, `scikit-learn>=1.2` — heavy ML dependency tree |
| `mcp` | `mcp>=1.0` |
| `api` | `langchain-anthropic>=0.3` |
| `vertex` | `langchain-google-vertexai>=2.0` |
| `langfuse` | `langfuse>=2.0` |
| `openai` | `openai>=1.0` |
| `llm` | aggregates `langchain-anthropic>=0.3`, `langchain-google-vertexai>=2.0`, `langfuse>=2.0` |

The largest practical external blast-radius extras are `cluster` and `llm`, because they pull in ML and LLM framework stacks. The `pg`, `mcp`, `api`, `vertex`, `langfuse`, and `openai` extras are narrower but still expose external consumers to those third-party packages. All constraints use lower bounds (`>=`), so the actual resolved dependency versions can move over time.

### Entry points and import surface

- `pyproject.toml:26` declares the CLI entry point `reasons = "reasons.cli:main"`.
- `pyproject.toml:27` declares the MCP entry point `reasons-mcp = "reasons.mcp_server:main"`.
- `pyproject.toml:30` packages both `reasons` and `reasons_lib`.

`reasons_lib` appears to be a backwards-compatibility shim:

- `reasons_lib/__init__.py:1` contains `from reasons import *`.
- `reasons_lib/cli.py` has a `from reasons.cli import *` import.

That means external consumers importing `reasons_lib` are still exposed to changes in `reasons`. Any breakage in `reasons` affects both import names.

The observation `grep_imports_in_package_lib` reports `total_count: 0`, but that conflicts with `reasons_lib/__init__.py:1`, which clearly contains an import. Treat that grep result as incomplete or mis-scoped, not as evidence that the package has no imports.

### Build-time dependency

- `pyproject.toml:1` declares `requires = ["setuptools>=68.0"]`.

This is build-time exposure, mainly for source builds or editable installs. A normal wheel install does not necessarily expose the runtime environment to `setuptools`.

## What can and cannot be concluded

You can conclude:

- The package is externally distributed as `ftl-reasons`.
- A base install has no declared third-party runtime dependencies.
- Optional extras create significantly different external dependency blast radii.
- External consumers may use either `reasons` or `reasons_lib`, and both route back to the same core package.
- CLI and MCP consumers are exposed through `reasons.cli:main` and `reasons.mcp_server:main`.

You cannot conclude from these observations alone:

- How many external users/downloads exist.
- Which extras external users actually install.
- The resolved transitive dependency graph for `cluster`, `llm`, `api`, `vertex`, etc.
- Which source modules import which optional dependencies.
- Whether optional imports are lazy or eagerly loaded.
- Whether the release workflow has additional packaging or publishing controls. Only `.github/workflows/tests.yml` is observed, not a publish workflow.

So this is enough for a **qualitative dependency-surface estimate**, but not for a quantified external blast-radius estimate. Actual PyPI download stats, dependency resolution data, GitHub dependents, and a full import graph are missing.

## Topics to Explore

- [file] `pyproject.toml` — Full package metadata and extra/dependency declarations; use it as the source of truth for distribution surface.
- [general] `pypi-download-stats-for-ftl-reasons` — Actual download counts are needed to quantify how many external users are exposed.
- [general] `transitive-dependency-graph` — Resolve extras such as `cluster` and `llm` to see the real transitive blast radius.
- [file] `reasons/cli.py` — CLI entry point implementation; check whether optional dependencies are imported lazily.
- [file] `reasons/mcp_server.py` — MCP entry point implementation; verify how the `mcp` extra is used by external consumers.

## Beliefs

- `ftl-reasons-core-has-no-runtime-dependencies` — `pyproject.toml:11` declares `dependencies = []`, so a base install does not pull third-party runtime packages.
- `ftl-reasons-optional-extras-expand-external-blast-radius` — `pyproject.toml:14-23` adds external dependencies such as `psycopg`, `sentence-transformers`, `scikit-learn`, `mcp`, `langchain-anthropic`, `langchain-google-vertexai`, `langfuse`, and `openai`.
- `reasons-lib-re-exports-reasons` — `reasons_lib/__init__.py:1` and `reasons_lib/cli.py` re-export `reasons` and `reasons.cli`, so both import names share the same blast radius.
- `ftl-reasons-is-published-on-pypi` — `CHANGELOG.md:110` states publication to PyPI as `ftl-reasons`, and `README.md:20` documents `pip install ftl-reasons`.
- `pyproject-build-dependency-is-setuptools-68` — `pyproject.toml:1` requires `setuptools>=68.0` for source builds.
