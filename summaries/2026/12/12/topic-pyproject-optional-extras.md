---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Check how `psycopg`, `mcp`, and langchain are declared as extras — not covered by the observations, but it constrains which convention is viable.

## Extras declaration convention

`pyproject.toml` declares all optional integrations under `[project.optional-dependencies]` at line 14. Core dependencies are empty at line 11, so `psycopg`, `mcp`, and LangChain are optional-only.

| Dependency | Extra(s) | Evidence | What it implies |
|---|---|---|---|
| `psycopg` | `pg`, `test-pg` | Line 16: `pg = ["psycopg[binary]>=3.1"]`; line 17: `test-pg = ["psycopg[binary]>=3.1", ...]` | The extra is named by capability (`pg`), not by library name. `psycopg[binary]` is a dependency with its own extra selector. |
| `mcp` | `mcp` | Line 19: `mcp = ["mcp>=1.0"]`; line 28 declares `reasons-mcp = "reasons.mcp_server:main"` | Here the extra name happens to equal the package name, but that is not the general convention. The console script is declared unconditionally even though `mcp` is optional. |
| LangChain | `api`, `vertex`, `llm` | Line 20: `api = ["langchain-anthropic>=0.3"]`; line 21: `vertex = ["langchain-google-vertexai>=2.0"]`; line 24: `llm = ["langchain-anthropic>=0.3", "langchain-google-vertexai>=2.0", "langfuse>=2.0"]` | There is no `langchain` extra. LangChain is split by provider/capability, with `llm` as an aggregate bundle. |

The viable convention is therefore **feature/capability-based extras**, not one-extra-per-imported-library:

- `pip install .[pg]` is valid; `pip install .[psycopg]` is not supported by this file.
- `pip install .[mcp]` is valid.
- `pip install .[langchain]` is not supported; use `.[api]`, `.[vertex]`, or `.[llm]`.
- Aggregate extras are written as flat dependency lists. For example, `llm` at line 24 repeats the provider packages instead of referencing `api` or `vertex`.

The observations do **not** show the actual import sites for `psycopg`, `mcp`, or LangChain. `reasons/pg.py` shows only stdlib imports, `reasons/mcp_server.py` shows only `json`, `os`, and `reasons.api`, and `reasons/llm.py` shows only stdlib imports. So if those optional packages are used there, they are not imported at top level in the observed import lists. The only documented extras usage found is `pip install -e ".[test]"` in `CONTRIBUTING.md` line 13.

## Topics to Explore

- [file] `pyproject.toml` — Full extras map and entry-point declarations; lines 14–28 define the packaging convention.
- [file] `reasons/pg.py` — Check for lazy/dynamic `psycopg` imports because the observed import list contains only stdlib imports.
- [file] `reasons/mcp_server.py` — Confirm how the optional `mcp` package is loaded by the `reasons-mcp` entry point.
- [file] `reasons/llm.py` — Check whether LangChain provider packages are imported dynamically or through another module.
- [general] `extras-documentation` — Only `.[test]` is documented in `CONTRIBUTING.md`; README/install docs should be checked for `[pg]`, `[mcp]`, and `[llm]`.

## Beliefs

- `psycopg-is-declared-under-pg-extra` — `psycopg[binary]>=3.1` is declared in the `pg` extra at `pyproject.toml` line 16 and repeated in `test-pg` at line 17.
- `mcp-is-declared-under-mcp-extra` — `mcp>=1.0` is declared in the `mcp` extra at `pyproject.toml` line 19.
- `langchain-is-not-a-single-extra` — LangChain dependencies are split across `api` line 20, `vertex` line 21, and aggregate `llm` line 24; there is no `langchain` extra.
- `extras-use-capability-names-not-package-names` — `psycopg` maps to `pg`, and LangChain packages map to `api`/`vertex`/`llm`, showing feature-oriented extra naming.
- `core-dependencies-are-empty` — `dependencies = []` at `pyproject.toml` line 11 means all observed optional integrations are excluded from the base install.
