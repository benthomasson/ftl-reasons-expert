---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Why FastMCP tools use `""`/`0` defaults instead of `None` — it's a JSON-schema/LLM-client ergonomics decision worth verifying.

# Why the FastMCP tools default to `""`/`0` instead of `None`

## The short version

`reasons/mcp_server.py` is a translation layer, and its tool signatures are written for the *JSON/LLM side* of the boundary, not the Python side. The underlying `reasons.api` layer wants `None` to mean "unset / no filter / no limit" — but the MCP tool signatures deliberately never say `str | None = None`. Instead they declare `status: str = ""` and `limit: int = 0`, then pay a one-line translation cost at the call boundary (`status or None`, `limit or None`). That asymmetry — the callee demands `None`, the signature refuses to provide it — is the tell that the signature choice is deliberate, and it's almost certainly about what FastMCP does with those defaults when it generates the tool's JSON schema.

Important caveat up front: **the repo contains no written rationale**. `find_schema_rationale_comments` and `search_docs_for_mcp_rationale` both returned zero matches. So the "why" below is inference from the code's shape plus how FastMCP mechanically behaves. It is genuinely "worth verifying," and I'll say how at the end.

## The two-layer contract, as the code shows it

Every `@mcp.tool()` function wraps an `api` function. The defaults fall into two classes, and the `or None` idiom is the marker distinguishing them:

- **Semantic defaults** — passed straight through: `output_format: str = "markdown"`, `depth: int = 1`, `include_out: bool = False`, `offset: int = 0` (line 71), `sl: str = ""` in `add` (the api itself treats empty `sl` as "premise," per the docstring).
- **Unset sentinels** — converted to `None` at the api boundary:
  - `search`: `limit=limit or None` (line 71)
  - `list_beliefs`: `status or None`, `namespace or None`, `limit or None` (lines 115–118)
  - `what_if_supersede`: `new_id=new_id or None` (line 194)
  - `propose_update`: `belief_ids or None`, `namespace or None`, `sample or None` (lines 288–292)
  - proposal listing: `proposal_status or None`, `target_id or None`, `proposer or None`, `tag or None` (lines 460–463)

If the authors were merely mirroring the api's conventions, `list_beliefs` would be `status: str | None = None` passed through directly. They didn't. The api gets `None`; the LLM gets `""`.

## What FastMCP does with a default

The server imports `FastMCP` from the external `mcp` package (line 15: `from mcp.server.fastmcp import FastMCP`, guarded by an ImportError suggesting `pip install 'ftl-reasons[mcp]'`). FastMCP derives each tool's `inputSchema` from the Python signature via pydantic v2, and defaults/annotations map directly into JSON Schema:

`status: str = ""` produces a single-typed property:

```json
"status": {"type": "string", "default": "", "description": "Filter by truth value — \"IN\", \"OUT\", or empty for all"}
```

`status: str | None = None` produces a union with a null default:

```json
"status": {"anyOf": [{"type": "string"}, {"type": "null"}], "default": null, "description": "..."}
```

(You can't even write the tempting middle option `status: str = None` — pydantic v2 rejects implicit-Optional defaults — so the real choice is between a single-type property with a literal default and an `anyOf` union with `default: null`.)

## Why the single-type shape is friendlier to LLM clients

1. **Schema compactness.** Every tool's schema lands in the model's context window. Single-typed properties with literal defaults are fewer tokens and less ambiguous than `anyOf` unions, which some MCP clients also render or validate poorly.
2. **No nulls to reason about.** With `""`/`0`, the model either omits the parameter (FastMCP applies the default server-side) or supplies an in-domain value. It never has to distinguish "omit" from "explicitly send null" — a distinction models handle inconsistently.
3. **Prefill-safe defaults.** Some clients copy schema defaults into the arguments object before sending. Copying `"default": ""` or `"default": 0` always validates against `"type": "string"`/`"integer"`. A mismatched `null` prefill is a classic MCP integration failure mode.
4. **The sentinel is teachable in-band.** FastMCP lifts docstrings into the tool description, and the docstrings encode the convention explicitly: `search` says "limit: Maximum number of matched results (0 for no limit)"; `list_beliefs` says "or empty for all." "0 means no limit" is a concrete rule the model can follow; "null means no limit" relies on omission semantics the schema never states.
5. **Fail-fast at the protocol boundary.** Because "unset" arrives as a falsy in-domain value, a misbehaving client sending an explicit `null` fails pydantic validation immediately with a clear error, instead of propagating `None` into string-typed api code.

The `x or None` idiom is safe here precisely because none of these parameters has a *meaningful* falsy value — `limit=0` meaning "no limit" and omitting it mean the same thing.

## The evidence is circumstantial — and the codebase itself deviates

The strongest counter-evidence to a clean "schema ergonomics policy": list-typed parameters **do** use `None`. `propose_update(belief_ids: list[str] | None = None, ...)` at line 268, and `tags: list[str] | None = None` on the proposal tools at lines 320, 350, 385, 423. Plausible reasons: `= []` is a mutable-default smell, and an empty list can be semantically distinct from "no filter." Tellingly, `propose_update` still normalizes with `belief_ids or None` (line 288), so `[]` collapses to `None` anyway — the api convention holds regardless of signature style. So this reads as per-type pragmatism, not a documented rule.

Two observation artifacts also deserve flagging: `locate_mcp_tool_definitions` and `find_sentinel_defaults_in_mcp_server` returned **zero matches** despite `FastMCP`, `@mcp.tool()`, and `= ""` being plainly visible in the file read. Those searches were almost certainly scoped to `reasons_lib/` — which is a 3-line backwards-compat shim (`from reasons.mcp_server import *`) containing none of the implementation — or the escaped patterns didn't match literally. Treat those 0-count results as search-scope artifacts, not evidence of absence. Also, only the first 150 of 600 lines of `reasons/mcp_server.py` were observed; the tools at lines 194, 268, and 320–463 are known only through the `None` grep.

## What would settle it

1. **Dump the actual schemas.** `reasons/mcp_client.py`'s `McpBridge` already surfaces `input_schema` from `session.list_tools()` (~line 90), so `McpBridge("reasons-mcp").list_tools()` shows whether `status` is single-typed and `belief_ids` is an `anyOf` — one command verifies the entire mechanical claim.
2. **Git history.** `git log -p -- reasons/mcp_server.py` looking for the commit that introduced the `or None` conversions; the commit message may state the actual motivation (vs. "cargo-culted from a FastMCP example").
3. **Pinned versions.** The `mcp` extra's pin in `pyproject.toml` determines the exact schema generation behavior, which has changed across pydantic v2 releases.

## Topics to Explore

- [function] `reasons/mcp_server.py:list_beliefs` — Cleanest example of the sentinel-to-`None` translation (lines 115–118) plus a second output-format switch; compare against `api.list_nodes` to see the full two-layer contract.
- [function] `reasons/mcp_server.py:propose_update` — The exception that tests the rule: a list-typed `None` default (line 268) sitting alongside scalar sentinels, with `or None` normalization still applied (lines 288–292).
- [file] `reasons/mcp_client.py` — The client side of the boundary; `McpBridge.list_tools()` exposes raw `inputSchema`, making it the one-command verification path for the schema claims above.
- [diff] `reasons/mcp_server.py` — Git history and blame for the commits introducing the `or None` boundary conversions; commit messages are the likeliest place to find the actual rationale.
- [general] `fastmcp-schema-generation` — How `mcp.server.fastmcp` turns Python signatures into JSON Schema via pydantic v2, and how `anyOf`-vs-single-type and null-default handling vary across `mcp`/`pydantic` versions.

## Beliefs

- `mcp-scalar-unset-defaults-are-falsy-sentinels` — In `reasons/mcp_server.py`, every scalar "unset" parameter (`status`, `namespace`, `limit`, `new_id`, `sample`, `proposer`, `tag`, etc.) defaults to `""` or `0`, never `None`; only list-typed parameters (`belief_ids`, `tags`) default to `None`.
- `mcp-sentinels-map-to-api-none` — Every MCP tool in `reasons/mcp_server.py` converts its falsy sentinels to `None` before calling `reasons.api`, via the `x or None` idiom at lines 71, 115–118, 194, 288–292, and 460–463.
- `mcp-server-depends-on-mcp-package` — The MCP server instantiates `FastMCP` from the external `mcp` package (imported at line 15, installable via the `ftl-reasons[mcp]` extra), so tool-schema generation behavior is determined by the pinned `mcp`/`pydantic` versions, not by this repo's code.
- `mcp-bridge-enables-schema-inspection` — `McpBridge.list_tools()` in `reasons/mcp_client.py` returns each tool's `inputSchema` under an `input_schema` key, providing a direct way to inspect the JSON schema that the `""`/`0` defaults actually generate.
- `reasons-lib-shim-reexports-mcp-server` — `reasons_lib/mcp_server.py` is a 3-line backwards-compatibility shim that only re-exports `reasons.mcp_server`; it contains no tool definitions, which likely explains why pattern searches scoped to it returned zero matches.
