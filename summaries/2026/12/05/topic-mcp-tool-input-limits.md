---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Whether MCP tools like `nogood` and `propose_nogood` in `reasons/mcp_server.py` cap their incoming `node_ids` length before hitting persistence.

## Explanation

**At the MCP layer, no.** Both `nogood` and `propose_nogood` in `reasons/mcp_server.py` are thin wrappers that pass the incoming `node_ids` list directly into the API layer without any visible length cap, truncation, slicing, or maximum-size validation.

Specifically:

- `nogood` is defined at `reasons/mcp_server.py:223`:
  ```python
  def nogood(node_ids: list[str]) -> str:
  ```
  It calls:
  ```python
  api.add_nogood(node_ids, db_path=_get_db())
  ```
  There is no `len(node_ids)` check, no `node_ids[:N]`, and no `MAX_*` guard before the API call.

- `propose_nogood` is defined at `reasons/mcp_server.py:420`:
  ```python
  def propose_nogood(node_ids: list[str], reason: str = "", ...)
  ```
  It calls:
  ```python
  api.propose_nogood(
      node_ids, reason=reason, basis=basis,
      evidence=evidence, proposer=proposer,
      tags=tags, db_path=_get_db(),
  )
  ```
  Again, the `node_ids` list is forwarded unchanged.

The observation search for capping patterns in `reasons/mcp_server.py` also returned no matches:
- `find_node_id_capping_in_mcp_server` → `total_count: 0`
- `locate_nogood_tools_in_mcp_server` → no matches, though the content clearly contains the functions, so that particular regex/search result is unreliable.

So the answer for the MCP server itself is clear: **the MCP tools do not cap `node_ids` before calling into the API/persistence path.**

However, the observations do **not** include the implementation body of:
- `reasons/api.py:propose_nogood` at line `5880`
- `api.add_nogood`

Therefore we cannot determine from the provided observations whether a lower API or storage layer performs a cap. The zero-result searches for `nogood`/`node_ids` in `reasons/api.py`, storage, and PG should not be treated as proof of absence, especially because `propose_nogood` is known to exist at `reasons/api.py:5880` while the API search returned no matches.

## Topics to Explore

- [file] `reasons/api.py` — Contains `propose_nogood` at line 5880 and likely `add_nogood`; inspect for validation, truncation, or size limits before persistence.
- [function] `reasons/api.py:propose_nogood` — Verify whether incoming `node_ids` are validated, deduplicated, truncated, or rejected based on length.
- [function] `reasons/api.py:add_nogood` — Needed to confirm whether the `nogood` MCP tool delegates into any lower-level cap.
- [general] `nogood-persistence-path` — Trace the full call chain from MCP wrapper → API → storage/PG to find any lower-layer `node_ids` constraints.
- [file] `reasons/mcp_server.py` — Review whether other MCP tools perform input validation or capping consistently.

## Beliefs

- `mcp-nogood-passes-node-ids-directly-to-api` — The `nogood` MCP tool forwards `node_ids` directly to `api.add_nogood` without an MCP-layer length check.
- `mcp-propose-nogood-passes-node-ids-directly-to-api` — The `propose_nogood` MCP tool forwards `node_ids` directly to `api.propose_nogood` without an MCP-layer length check.
- `mcp-server-has-no-node-ids-capping-pattern` — A search for `node_ids` length caps, slicing, or max/limit logic in `reasons/mcp_server.py` returned no matches.
- `api-propose-nogood-exists-at-line-5880` — `propose_nogood` is defined in `reasons/api.py` at line 5880.
- `mcp-nogood-validation-is-delegated-to-api` — The MCP wrappers contain no explicit minimum or maximum `node_ids` validation; any such validation must occur in the API or persistence layer.
