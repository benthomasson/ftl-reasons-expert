---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Search the whole repo for `ImportError`, dynamic imports, and optional dependency handling that may raise or transform import failures.

## What the search shows

The repo is intentionally structured so the core package has **no required runtime dependencies**: `pyproject.toml` has `dependencies = []` and puts feature dependencies under `[project.optional-dependencies]` (`pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`, etc.).

Optional dependency handling falls into three main patterns:

| Pattern | Files | Behavior |
|---|---|---|
| **Lazy guarded import + `_require_*()` at use site** | `reasons/pg.py`, `reasons/mcp_client.py`, `reasons/llm.py` | Module import succeeds; missing optional package is recorded as `None`/`False`; a later feature use raises a new `ImportError` with an install hint. |
| **Import-time enriched `ImportError`** | `reasons/mcp_server.py` | Missing dependency is caught and immediately re-raised as a new `ImportError`, so importing the module fails. |
| **Soft degradation / no error** | `reasons/llm.py` Langfuse path | Missing Langfuse disables tracing and returns `None` rather than raising. |

### Lazy optional imports

`reasons/pg.py` wraps `psycopg` / `psycopg.rows.dict_row` in `try/except ImportError` at line 18 and sets `psycopg = None`. The failure is deferred until `_require_psycopg()` is called, which raises an enriched `ImportError` at line 92 telling the user to install `psycopg[binary]>=3.1`. `PgApi.__init__` calls `_require_psycopg()`, so importing `reasons.pg` can work without `psycopg`, while constructing `PgApi` fails clearly.

`reasons/mcp_client.py` does the same for `mcp`: lines 17–18 catch `ImportError` and set `_mcp_available = False`; `_require_mcp()` raises a new `ImportError` at line 23 with `pip install 'mcp>=1.0'`. `McpBridge.__init__` calls `_require_mcp()`, so the client bridge is lazy.

`reasons/llm.py` has four guarded optional imports:
- `langchain_anthropic` at line 23
- `langchain_google_vertexai.model_garden.ChatAnthropicVertex` at line 30
- `langfuse.langchain.CallbackHandler` at line 37
- `openai` at line 44

Each catch sets a corresponding `_HAS_*` flag and leaves the imported symbol as `None`. Provider-specific use then raises a fresh `ImportError`:
- `api:` models raise at `reasons/llm.py:208` with `ftl-reasons[api]`
- `vertex:` models raise at `reasons/llm.py:215` with `ftl-reasons[vertex]`
- OpenAI models raise at `reasons/llm.py:252` with `ftl-reasons[openai]`

The docstring at `reasons/llm.py:282` explicitly documents `ImportError` for missing API dependencies.

### Import-time failure

`reasons/mcp_server.py` is different: line 17 catches `ImportError`, but line 18 immediately raises a new `ImportError`, with the install hint at line 20 (`ftl-reasons[mcp]`). This means importing `reasons.mcp_server` without `mcp` fails immediately, unlike `reasons.mcp_client`, which can be imported without `mcp`.

`reasons/cluster.py` appears to use a similar guarded/enriched pattern: line 17 catches `ImportError`, line 28 raises `ImportError`, and line 30 gives `pip install 'ftl-reasons[cluster]'`. The full body was not included in the observations, so the exact symbol using the guard is not visible.

### Soft optional dependency: Langfuse

Langfuse is treated more softly than the LLM provider SDKs. `reasons/llm.py` records `_HAS_LANGFUSE`, and `_get_langfuse_handler()` returns `None` when Langfuse is unavailable or when `LANGFUSE_PUBLIC_KEY` is missing. It does **not** raise. So missing Langfuse silently disables tracing instead of breaking LLM calls.

### Dynamic imports and `importlib`

The observed `importlib` uses are metadata lookups, not dynamic loading:
- `reasons/metadata.py:17` — `from importlib.metadata import version`
- `reasons/cli.py:13` — `from importlib.metadata import version as _pkg_version`

The only `__import__` matches are in `tests/test_pg_dispatch.py:43`, `:59`, and `:85`, used as `__import__("os").environ` inside test comprehensions. Those are not optional dependency loading mechanisms.

No production `importlib.import_module`, `importlib.util.find_spec`, or `__import__` matches appear in the observed results.

### Tests lock in the messages

The test suite treats missing optional dependencies as expected behavior:
- `tests/test_cluster.py:14` catches `ImportError` for skipping; `tests/test_cluster.py:28` asserts an `ImportError` matching `ftl-reasons\[cluster\]`.
- `tests/test_llm.py:238` asserts `ImportError` matching `langchain-anthropic`.
- `tests/test_llm.py:243` asserts `ImportError` matching `langchain-google-vertexai`.
- `tests/test_api.py:1140`, `tests/test_cli.py:997`, `tests/test_contradictions.py:377`, and `tests/test_derive.py:1023` also use `ImportError` to skip cluster-dependent tests, with reasons referencing missing `sentence-transformers` / `scikit-learn`.

That makes the install-hint text part of the tested contract.

### Error-semantics risk

Most guards catch `ImportError`, not just `ModuleNotFoundError`. Since `ModuleNotFoundError` is a subclass of `ImportError`, this correctly catches missing packages. But it also catches an optional package that **is installed but raises `ImportError` internally during import**. In that case the later error says “install this extra,” which may mask a broken installation. The lazy `_require_*` functions in `reasons/pg.py` and `reasons/mcp_client.py` also create new exceptions after the original import failure was swallowed, so the original import traceback is not preserved in the shown snippets.

## Gaps in the observations

The observations are sufficient to classify the main patterns, but not to fully explain:
- The full body of `reasons/cluster.py`, so the exact guarded import and use site are not visible.
- The full body of `reasons/mcp_server.py`, so whether the immediate re-raise uses `from e` is not visible.
- The catch at `reasons/cli.py:1891`, so the exact CLI fallback/transformation of `ImportError` is unknown.

## Topics to Explore

- [file] `reasons/cluster.py` — Inspect the full try/except and raise path behind lines 17–30 and confirm whether it uses lazy use-site failure or import-time failure.
- [file] `reasons/mcp_server.py` — Verify the import-time `ImportError` re-raise and how the `reasons-mcp` entry point behaves without the `mcp` extra.
- [general] `cli-import-error-fallback` — Trace `reasons/cli.py:1891` to see whether it prints install guidance, degrades gracefully, or re-raises.
- [function] `reasons/llm.py:_invoke_api` — Confirm provider-specific `ImportError` messages and the lazy `_HAS_LANGCHAIN_*` flags.
- [file] `tests/test_llm.py` — Read the `ImportError` assertions to understand the tested install-message contract.

## Beliefs

- `pyproject-declares-optional-extras-not-runtime-dependencies` — `pyproject.toml` sets `dependencies = []` and declares feature dependencies only under `[project.optional-dependencies]`.
- `llm-provider-imports-defer-to-runtime-import-errors` — `reasons/llm.py` catches provider SDK import failures at lines 23/30/44 and raises enriched `ImportError`s at lines 208/215/252 when those providers are used.
- `pg-and-mcp-client-use-lazy-require-guards` — `reasons/pg.py` and `reasons/mcp_client.py` allow module import without optional packages and raise `ImportError` from `_require_psycopg()` / `_require_mcp()` on use.
- `mcp-server-converts-missing-mcp-to-import-time-import-error` — `reasons/mcp_server.py` catches `ImportError` at line 17 and immediately raises a new `ImportError` at line 18 with an install hint.
- `langfuse-is-a-soft-optional-dependency` — `reasons/llm.py` disables Langfuse tracing via `_HAS_LANGFUSE` / `_get_langfuse_handler()` instead of raising when Langfuse is unavailable.
