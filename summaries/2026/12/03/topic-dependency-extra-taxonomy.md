---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Map every extra in `pyproject.toml` (`pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`) to the module that consumes it, so the helper's `extra` argument stays exhaustive.

## Mapping extras to consuming modules

The actual `extra` helper implementation is **not present** in the observations. The search `find_extra_argument_helper` returned only false positives like `extract_tool_call` and tests named `*extra*`. So the safest mapping is derived from the optional imports and install-hint errors in the consumer modules.

| `pyproject.toml` extra | Dependency | Verified consumer | Evidence |
|---|---|---|---|
| `pg` | `psycopg[binary]>=3.1` | `reasons/pg.py` | Imports `psycopg` / `psycopg.rows.dict_row` at `reasons/pg.py:15-19`; `_require_psycopg()` gates `PgApi` construction. |
| `cluster` | `sentence-transformers`, `scikit-learn` | `reasons/cluster.py` | Imports `SentenceTransformer`, `numpy`, and `sklearn.cluster.KMeans` at `reasons/cluster.py:13-16`; `_require_cluster_deps()` raises install guidance. |
| `mcp` | `mcp>=1.0` | `reasons/mcp_client.py`; likely also `reasons/mcp_server.py` via the `reasons-mcp` script | `reasons/mcp_client.py:13-14` imports `ClientSession`, `StdioServerParameters`, and `stdio_client`; `_require_mcp()` gates `McpBridge`. `pyproject.toml` declares `reasons-mcp = "reasons.mcp_server:main"`. |
| `api` | `langchain-anthropic>=0.3` | `reasons/llm.py` | `reasons/llm.py:21-25` imports `ChatAnthropic`; `_invoke_api` handles `api:<model>` at `reasons/llm.py:206-212`, with error text `pip install 'ftl-reasons[api]'`. |
| `vertex` | `langchain-google-vertexai>=2.0` | `reasons/llm.py` | `reasons/llm.py:28-32` imports `ChatAnthropicVertex`; `_invoke_api` handles `vertex:<model>` at `reasons/llm.py:213-229`, with error text `pip install 'ftl-reasons[vertex]'`. |
| `langfuse` | `langfuse>=2.0` | `reasons/llm.py` | `reasons/llm.py:35-39` imports `LangfuseCallbackHandler`; `_get_langfuse_handler()` is at `reasons/llm.py:157-167`; callback is attached in `_invoke_api` at `reasons/llm.py:233-236`. |
| `openai` | `openai>=1.0` | `reasons/llm.py` | `reasons/llm.py:42-46` imports `openai as _openai_mod`; `_invoke_openai` starts at `reasons/llm.py:249`; `resolve_model_cmd` rejects `openai:` at `reasons/llm.py:192-193`. |
| `llm` | `langchain-anthropic`, `langchain-google-vertexai`, `langfuse` | `reasons/llm.py` | This is a composite extra for the `api`, `vertex`, and `langfuse` imports in `reasons/llm.py`. It is not a separate runtime import. |

Important distinction: the `api` extra maps to `reasons/llm.py`, **not** to a module named `reasons/api.py`. The extra name is just the packaging key; the dependency is consumed by the `api:<model>` provider path in `reasons/llm.py`.

## Suggested helper mapping

If the helper needs a literal `extra -> module` map, an exhaustive runtime mapping for the requested keys is:

```python
EXTRA_TO_MODULES = {
    "pg": ("reasons.pg",),
    "cluster": ("reasons.cluster",),
    "mcp": ("reasons.mcp_client", "reasons.mcp_server"),
    "api": ("reasons.llm",),
    "vertex": ("reasons.llm",),
    "langfuse": ("reasons.llm",),
    "openai": ("reasons.llm",),
    "llm": ("reasons.llm",),  # composite: api + vertex + langfuse
}
```

Caveat: `reasons/mcp_server.py` was not inspected in the observations. It is likely a consumer because `pyproject.toml` points the `reasons-mcp` script at `reasons.mcp_server:main`, but the verified import site is `reasons/mcp_client.py`.

Also, `pyproject.toml` contains `test` and `test-pg` extras. They are test-only. If the helper is exhaustive over **every** optional dependency key, not just runtime feature extras, it should handle those separately. `test-pg` still implies the `pg` runtime consumer.

## What is missing from the observations

- The actual helper implementation with the `extra` argument.
- The contents of `reasons/mcp_server.py`, which is likely an MCP consumer due to the `reasons-mcp` script entry point.
- Full `reasons/llm.py` beyond line 250, though the optional import sites and `_invoke_openai` start are visible.
- Any module named `reasons/api.py` that might exist; the observed `api` extra consumer is `reasons/llm.py`.

## Topics to Explore

- [function] `reasons/llm.py:_invoke_api` — Confirms how `api:` and `vertex:` route to optional LangChain adapters and attach Langfuse callbacks.
- [function] `reasons/llm.py:_invoke_openai` — Shows how the `openai` extra is actually invoked via the OpenAI Responses API.
- [file] `reasons/mcp_server.py` — The `reasons-mcp` script points here; verify whether it also imports `mcp` directly.
- [general] `optional-dependency-error-messages` — Check that every ImportError names the correct install extra: `pg`, `cluster`, `mcp`, `api`, `vertex`, `openai`.
- [general] `extra-helper-implementation` — Locate the real helper that validates or maps `extra` values; the observations only contain false-positive search matches.

## Beliefs

- `llm-extra-is-composite-of-api-vertex-langfuse` — The `llm` optional dependency bundles `langchain-anthropic`, `langchain-google-vertexai`, and `langfuse`, all consumed by `reasons/llm.py`.
- `api-extra-maps-to-llm-py` — The `api` extra installs `langchain-anthropic`, which is imported as `ChatAnthropic` in `reasons/llm.py`, not by a verified `reasons/api.py` module.
- `pg-extra-is-consumed-by-pg-py` — `reasons/pg.py` imports `psycopg` and guards PostgreSQL support with `_require_psycopg()`.
- `mcp-extra-is-consumed-by-mcp-client` — `reasons/mcp_client.py` imports the `mcp` SDK and gates `McpBridge` behind `_require_mcp()`.
- `openai-extra-is-separate-from-llm-composite` — The `openai` extra installs `openai>=1.0`, imported in `reasons/llm.py`, but the `llm` extra does not include `openai`.
