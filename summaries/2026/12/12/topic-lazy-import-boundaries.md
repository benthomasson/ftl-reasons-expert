---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Find where optional extras are imported (inside functions vs. at module top level) in `reasons/mcp_server.py`, `reasons/pg.py`, and any LLM/vertex modules; only lazily-imported names are blockable.

## Optional-extras import map

The key distinction is **module import time vs. call time**. In the observed code, almost all optional third-party extras are imported at **module top level**, not inside functions. Several are guarded with `try/except` and `_HAS_*` flags, but the actual import attempt still happens when the module is imported.

| File / location | Optional import | Import style | Lazy? | Effect if missing |
|---|---|---|---|---|
| `reasons/mcp_server.py`, lines 13–19 | `from mcp.server.fastmcp import FastMCP` | Top-level `try/except`, but re-raises `ImportError` | No | Importing `reasons.mcp_server` fails entirely |
| `reasons/pg.py`, lines 16–20 | `import psycopg`; `from psycopg.rows import dict_row` | Top-level `try/except`, sets `psycopg = None` | No | Module imports, but `PgApi.__init__` raises via `_require_psycopg()` |
| `reasons/llm.py`, lines 19–24 | `from langchain_anthropic import ChatAnthropic` | Top-level guarded import, `_HAS_LANGCHAIN_ANTHROPIC` flag | No | Module imports; `api:` models raise when invoked |
| `reasons/llm.py`, lines 26–31 | `from langchain_google_vertexai.model_garden import ChatAnthropicVertex` | Top-level guarded import, `_HAS_LANGCHAIN_VERTEX` flag | No | Module imports; `vertex:` models raise when invoked |
| `reasons/llm.py`, lines 33–38 | `from langfuse.langchain import CallbackHandler as LangfuseCallbackHandler` | Top-level guarded import, `_HAS_LANGFUSE` flag | No | Module imports; tracing is disabled unless available and configured |
| `reasons/llm.py`, lines 40–45 | `import openai as _openai_mod` | Top-level guarded import, `_HAS_OPENAI` flag | No | Module imports; `openai:` models raise when invoked |

### `reasons/mcp_server.py`

`FastMCP` is imported at module top level in `reasons/mcp_server.py` lines 13–19:

```python
try:
    from mcp.server.fastmcp import FastMCP
except ImportError:
    raise ImportError(...)
```

Because the `except` **re-raises**, the module is not tolerant of a missing `mcp` extra. `mcp = FastMCP("reasons")` runs at import time around line 23. So if you block `mcp`, you cannot import `reasons.mcp_server` at all.

There are no observed function-local optional imports in the returned 500 lines. `json`, `os`, and `from reasons import api` are either standard library or internal, not optional extras.

### `reasons/pg.py`

`psycopg` is imported at module top level in `reasons/pg.py` lines 16–20:

```python
try:
    import psycopg
    from psycopg.rows import dict_row
except ImportError:
    psycopg = None
```

This is **not lazy import**, but it is a guarded top-level import. Missing `psycopg` does not break module import; instead, `psycopg` becomes `None`. The failure is deferred to `_require_psycopg()` around line 90, which `PgApi.__init__` calls. That function raises an `ImportError` with an install hint.

One subtlety: `dict_row` has no fallback assignment in the `except` block. If `psycopg` is missing and some code path references `dict_row` without first going through `_require_psycopg()`, that name would be unbound. In the observed code, `_require_psycopg()` gates construction.

The observed function-local import in `pg.py` is:

- `PgApi.init_db()` imports `from .metadata import SCHEMA_VERSION` inside the method.

That is lazy, but it is an internal module import, not an optional third-party extra.

Only the first 500 lines of `reasons/pg.py` were returned out of 3,738 total lines, so additional optional imports may exist later in the file.

### `reasons/llm.py` and vertex support

The observed LLM/vertex support lives in `reasons/llm.py`, not in a separate vertex module. The optional dependencies are imported at module top level with guards:

- `ChatAnthropic` from `langchain_anthropic`
- `ChatAnthropicVertex` from `langchain_google_vertexai.model_garden`
- `LangfuseCallbackHandler` from `langfuse.langchain`
- `openai`

Each import sets a corresponding `_HAS_*` flag. The functions that use them check the flags:

- `_invoke_api()` checks `_HAS_LANGCHAIN_ANTHROPIC` for `api:` models.
- `_invoke_api()` checks `_HAS_LANGCHAIN_VERTEX` for `vertex:` models.
- `_invoke_openai()` checks `_HAS_OPENAI`.
- `_get_langfuse_handler()` checks `_HAS_LANGFUSE` and `LANGFUSE_PUBLIC_KEY`.

Importantly, the vertex import is **not inside `_invoke_api()`**. `_invoke_api()` constructs an already-imported `ChatAnthropicVertex` after checking `_HAS_LANGCHAIN_VERTEX`. So the actual import attempt happens at `reasons/llm.py` module import time, guarded by `try/except`.

The only observed function-local imports in `reasons/llm.py` are standard library:

- `import copy` inside `get_cost_summary()`
- `import time` inside `invoke_model()`

Those are lazy imports, but they are not optional extras.

### Blockability implication

“Only lazily-imported names are blockable” means: if an optional dependency is imported **inside a function**, you can block or monkeypatch that import at call time and only that code path fails. If it is imported at **module top level**, blocking it affects module import or requires mutating module globals / reloading the module.

In the observed code:

- `reasons/mcp_server.py` — `FastMCP` is top-level and hard-fails. There is no lazy fallback.
- `reasons/pg.py` — `psycopg` is top-level but guarded. You can simulate absence by setting `psycopg = None` or by reloading with the import blocked; `PgApi` then fails at construction.
- `reasons/llm.py` — `ChatAnthropic`, `ChatAnthropicVertex`, `LangfuseCallbackHandler`, and `openai` are top-level but guarded. You can simulate absence via the existing `_HAS_*` flags or by reloading with the imports blocked; the call-time functions then raise the appropriate `ImportError`.
- No observed optional third-party extra is imported inside a function. The observed lazy imports are standard library or internal.

### Missing / inconsistent observations

- `reasons/mcp_server.py`: only 500 of 600 lines were returned. The last ~100 lines are not observed.
- `reasons/pg.py`: only 500 of 3,738 lines were returned. Later optional imports are unknown.
- The observation `find_vertex_llm_optional_imports` returned zero matches, but `reasons/llm.py` clearly contains `langchain_google_vertexai` and `openai`/`anthropic` imports. That search result appears incomplete or inconsistent with the returned file content. There may be other LLM/vertex modules not represented in the observations.

## Topics to Explore

- [file] `reasons/mcp_server.py` — The remaining ~100 lines may contain additional optional imports or import-time tool registration that depends on `FastMCP`.
- [file] `reasons/pg.py` — The remaining ~3,238 lines may contain additional optional imports or direct uses of `psycopg`/`dict_row` that need availability checks.
- [function] `reasons/llm.py:_invoke_api` — Confirms how `api:` vs `vertex:` model paths gate on top-level `_HAS_LANGCHAIN_*` flags and raise install hints.
- [general] `optional-dependency-testing` — Compare blocking via `sys.modules`, setting `_HAS_*` flags to `False`, and reloading modules; only function-local imports are naturally interceptable per call.
- [general] `vertex-extra-import-locations` — Search the full repo for `langchain_google_vertexai`, `vertex:`, and `ChatAnthropicVertex` because the supplied pattern search result contradicts `reasons/llm.py`.

## Beliefs

- `mcp-server-top-level-import-requires-mcp` — `reasons/mcp_server.py` imports `FastMCP` at module top level and re-raises `ImportError`, so the module cannot be imported without the `mcp` extra.
- `psycopg-missing-is-deferred-to-pgapi-construction` — `reasons/pg.py` catches a missing `psycopg` import at module load and raises only when `_require_psycopg()` is called from `PgApi.__init__`.
- `llm-optional-imports-are-guarded-by-has-flags` — `reasons/llm.py` top-level imports `ChatAnthropic`, `ChatAnthropicVertex`, `LangfuseCallbackHandler`, and `openai` behind `try/except` and records availability in `_HAS_*` booleans.
- `vertex-import-is-not-function-local` — `ChatAnthropicVertex` is imported at module top level from `langchain_google_vertexai.model_garden`, not inside `_invoke_api`.
- `observed-function-local-imports-are-not-optional-extras` — The observed function-local imports are `copy` in `get_cost_summary`, `time` in `invoke_model`, and `SCHEMA_VERSION` in `PgApi.init_db`, none of which are optional third-party extras.
