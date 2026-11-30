---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Search all API/MCP responses for `count`, `stored_count`, and `skipped` to see whether this rename is an isolated exception or a broader pattern.

## Findings

**Short answer:** the `count` → `stored_count` rename is an **isolated MCP-layer exception**, not a broader API-wide pattern. `stored_count` appears only in the MCP `propose_update` wrapper and its tests. By contrast, plain `count` is a common API response field, and `skipped` is a separate established field used across API, import, and PostgreSQL modules.

### `stored_count` is isolated to the MCP `propose_update` output

There are only three observed `stored_count` mentions in the entire codebase:

- `reasons/mcp_server.py:308`  
  `output["stored_count"] = store_result["count"]`
- `tests/test_mcp_server.py:332`  
  `assert result["stored_count"] == 1`
- `tests/test_mcp_server.py:353`  
  `assert "stored_count" not in result`

The production assignment is inside the MCP `propose_update` tool wrapper. It translates the API result key `count` from `api.store_llm_proposals(...)` into a more specific MCP response key, `stored_count`. There is no evidence of `stored_count` in `reasons/api.py`, `reasons/pg.py`, the import modules, or `reasons/mcp_client.py`.

So if the question is “was `count` globally renamed to `stored_count`?”, the answer is **no**. It was renamed only at this one MCP response boundary.

### `count` remains a broad API/MCP convention

Plain `count` appears throughout the API module and is consumed unchanged in MCP tests.

Examples of API response contracts using `count`:

- `reasons/api.py:2835` and `reasons/api.py:2853` — hashed nodes return `{"hashed": ..., "count": len(results)}`
- `reasons/api.py:2866` and `reasons/api.py:2882` — pinned nodes return `{"pinned": ..., "count": len(results)}`
- `reasons/api.py:2892` and `reasons/api.py:2908` — updated nodes return a `count`
- `reasons/api.py:3486` and `reasons/api.py:3596` — `list_nodes` returns `{"nodes": ..., "count": total}`
- `reasons/api.py:3617` and `reasons/api.py:3629` — topic responses include per-topic `count`
- `reasons/api.py:4121-4122` — graph-direction logic reads `in_nodes["count"]` and `out_nodes["count"]`

MCP tests also show that `count` remains expected outside `propose_update`:

- `tests/test_mcp_server.py:310` — `assert infra["count"] == 1`
- `tests/test_mcp_server.py:313` — `assert all_props["count"] == 2`
- `tests/test_mcp_server.py:335` — `assert props["count"] == 1`
- `tests/test_mcp_server.py:468` and `:473` — several other `result["count"]` assertions

The MCP server mostly delegates to API functions and serializes their results directly. For example, `list_beliefs` returns `api.list_nodes(...)` unchanged, and `status` returns `api.get_status(...)` unchanged. That means the broader MCP surface still preserves `count` for most tools.

### `skipped` is broad, but separate from the rename

`skipped` is not part of a `count` → `stored_count` rename. It has multiple established meanings across the codebase:

**As a list of skipped items in migration/classification responses:**

- `reasons/api.py:1632` — docstring: `{"migrated": [...], "skipped": [...], "errors": [...]}`
- `reasons/api.py:1721` — returns `{"migrated": migrated, "skipped": skipped, "errors": errors}`
- `reasons/api.py:1744` — docstring: `{"classified": [...], "skipped": [...], "errors": [...]}`
- `reasons/api.py:1789` — returns `{"classified": classified, "skipped": skipped, "errors": errors}`

**As an integer count, but under `claims_skipped` in import responses:**

- `reasons/import_agent.py:329` — `"claims_skipped": skipped`
- `reasons/import_beliefs.py:297` — `"claims_skipped": skipped`
- `reasons/pg.py:2527` and `reasons/pg.py:2656` — `"claims_skipped": skipped`
- `reasons/api.py:1968` and `reasons/api.py:2013` — docstrings document `claims_skipped`

**As an internal validation result in derivation logic:**

- `reasons/derive.py:623` — `"""Validate proposals against the network. Returns (valid, skipped)."""`
- `reasons/derive.py:625`, `:630`, `:633`, `:636`, `:641`, `:644` — builds and returns the `skipped` list

**As an MCP pass-through field:**

- `reasons/mcp_server.py:307` — `output["skipped"] = store_result["skipped"]`

So `skipped` is widespread, but it is not evidence of a rename from `count`. It is a separate convention: sometimes a list of skipped records, sometimes an internal list, and sometimes an integer surfaced as `claims_skipped`.

### What this means

- The `stored_count` key is a **local MCP response-label choice**, not a global API normalization.
- Plain `count` is still the dominant generic cardinality field in API responses.
- `skipped` is a long-standing broader pattern with different shapes and names depending on the endpoint.
- `reasons/mcp_client.py` does not inspect or rename these fields; it joins text content from MCP responses. The field naming happens in the MCP server/API layer.

### Caveat on completeness

The `stored_count` search appears complete: `total_count: 3` with three matches. That strongly supports the “isolated exception” conclusion.

The broader `count` and `skipped` searches are likely truncated in the provided observations: `count_fields_in_api_modules.total_count` is `81`, but only a subset of matches is shown, and `all_skipped_mentions.total_count` is `95` with only a partial list displayed. A fully exhaustive contract audit should inspect every `return {...}` in `reasons/api.py`, `reasons/pg.py`, and the import modules. But the observed evidence is already enough to reject the idea that `count` → `stored_count` is a codebase-wide rename.

## Topics to Explore

- [file] `reasons/api.py` — Inspect all `return {...}` response contracts, especially beyond the first 600 lines, to enumerate every `count`, `skipped`, and `claims_skipped` field.
- [function] `reasons/api.py:store_llm_proposals` — Trace where `count` and `skipped` originate before the MCP layer maps `count` to `stored_count`.
- [file] `reasons/mcp_server.py` — Review all MCP tool wrappers to confirm which API response keys are passed through unchanged versus renamed.
- [file] `reasons/pg.py` — Compare PostgreSQL response shapes with SQLite/API shapes, especially `claims_skipped` and any `count` fields.
- [file] `tests/test_mcp_server.py` — Use the MCP contract tests to identify which response keys are intentionally locked in, including `stored_count` and plain `count`.

## Beliefs

- `stored-count-only-in-mcp-propose-update` — The only production use of `stored_count` is `reasons/mcp_server.py:308`, mapping `store_result["count"]` into the MCP `propose_update` response.
- `count-remains-common-api-response-field` — API responses such as hashed, pinned, updated, list_nodes, and topics continue to expose a `count` key.
- `mcp-server-preserves-count-for-general-tools` — Non-proposal MCP tools generally return API results unchanged, and tests assert plain `count` fields at `tests/test_mcp_server.py:310`, `:313`, `:335`, and elsewhere.
- `skipped-is-broadly-used-not-renamed` — `skipped` and `claims_skipped` appear across API, import, derive, MCP, and PostgreSQL modules with multiple established semantics.
- `mcp-client-does-not-parse-response-keys` — `reasons/mcp_client.py` concatenates MCP content text and does not inspect or rename `count`, `stored_count`, or `skipped`.
