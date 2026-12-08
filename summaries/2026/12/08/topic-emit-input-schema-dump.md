---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Run `mcp.list_tools()` and snapshot each `inputSchema`; this is the only way to know what an LLM client literally receives, and it would expose the missing `enum`/`minimum` constraints.

## Explanation

**What the instruction is asking you to do**

Start the `reasons` MCP server (or use `McpBridge` to connect to it), call `session.list_tools()`, and dump each tool's `inputSchema` JSON as-is. That dump is the *wire contract* an LLM client actually receives — not the Python signatures, not the docstrings.

**Why this is "the only way" — the schema is inferred, and inference is lossy**

In `reasons/mcp_server.py`, every tool is registered with the FastMCP decorator (`@mcp.tool()` on `search`, `show`, `explain`, `list_beliefs`, `what_if`, `compact`, `list_proposals`, etc.). FastMCP synthesizes each `inputSchema` from the decorated Python function's type hints, defaults, and docstring. Compare intent to annotations:

- `search(query: str, output_format: str = "markdown", depth: int = 1, ...)` — the docstring documents `output_format ∈ {markdown, json, minimal, names-only}` and `depth` as hops, but the signature is `str` / `int`. FastMCP emits `{"type": "string"}` / `{"type": "integer"}` — not an `enum` and not a `minimum`.
- Same pattern in `list_beliefs(status: str = "")` where the docstring says `"IN" | "OUT"` and in `list_beliefs(output_format: str = "json")` where the docstring says `"json" | "names-only"`.
- `what_if(action: str = "retract")` — docstring says `retract | assert | supersede`; schema gets bare `type: string`.
- `list_proposals(proposal_status: str = "pending", ...)` — documented statuses are not encoded as `enum`.
- `compact(budget: int = 500, ...)` — no `minimum: 1` unless explicitly annotated.
- `nogood(node_ids: list[str])` and `propose_nogood(node_ids: list[str], ...)` — documented as needing ``at least 2`` but typed as plain `list[str]`, so no `minItems: 2` appears in schema.

The `find_schema_constraints` grep corroborates this: the pattern `minimum|enum` across the whole repo returned 44 matches, and **every one is a false positive of `enumerate(...)`**. Nothing in the codebase uses `Literal[...]`, `enum=...`, `Field(..., ge=...)`, or similar. FastMCP does not parse docstring prose into `enum`/`minimum`, so those constraints literally cannot appear in the emitted schema.

**Where the schema actually crosses the wire**

`reasons/mcp_client.py:76–84` shows it concretely — inside `_session_lifecycle`, after `session.initialize()`:

```python
tools_result = await session.list_tools()
self._tools = [
    {
        "name": t.name,
        "description": t.description or "",
        "input_schema": t.inputSchema,   # mcp_client.py:82
    }
    for t in tools_result.tools
]
```

`McpBridge.list_tools()` (`mcp_client.py:~86`) simply returns that list. So the snapshot recipe is:

```python
with McpBridge("reasons-mcp") as bridge:
    for tool in bridge.list_tools():
        print(tool["name"])
        print(json.dumps(tool["input_schema"], indent=2))
```

That output is byte-for-byte what any MCP-aware LLM client sees when deciding which tool to call and how to structure its arguments — nothing else in the Python code bypasses this.

**What the snapshot would expose**

- Missing `enum` on: `search.output_format`, `list_beliefs.status`, `list_beliefs.output_format`, `what_if.action`, `list_proposals.proposal_status` (and likely `propose_nogood.basis`, `propose_update.model`).
- Missing `minimum` on: `search.depth`, `search.limit`, `search.offset`, `list_beliefs.limit`, `list_beliefs.offset`, `compact.budget`, `propose_update.sample`.
- Missing `minItems: 2` on: `nogood.node_ids`, `propose_nogood.node_ids`.

Some of these are still caught *at runtime* (e.g. `what_if` returns `{"error": "text is required for what_if supersede"}`; `propose_nogood` errors on a single node, per `tests/test_mcp_server.py`), but that's a full round trip after the LLM has already produced a malformed call. The schema never tells the client the rule up front.

**Why the exercise matters**

Docstrings and Python hints are a description of *intent*; `inputSchema` is the *contract*. Because FastMCP is an inference layer, any belief like "the LLM knows `action` must be one of retract/assert/supersede" is only true if the emitted JSON actually says `"enum": [...]`. Running `list_tools()` closes that loop, and on this codebase it reveals the schema is thinner than the docstrings promise.

**Caveats — what the observations don't fully pin down**

- `reasons/mcp_server.py` was read as lines 1–500 of 600. The trailing tools (`status`, `list_gated`, `export_markdown`, `topics`, `reject_proposal`, `withdraw_proposal`, visible from `tests/test_mcp_server.py`) were not directly inspected; the repo-wide `enum|minimum` grep still applies to them and found nothing, so the conclusion likely holds, but that part is inference.
- We don't have an actual `inputSchema` snapshot in hand. The prediction that `output_format` becomes `{"type": "string"}` (rather than something else) relies on FastMCP's pydantic-derived schema generation — exactly the reason the instruction says to *run* it rather than reason about it.
- `mcp` is only an optional extra in `pyproject.toml` (`mcp = ["mcp>=1.0"]`), so the snapshot step requires `pip install 'ftl-reasons[mcp]'`.

## Topics to Explore

- [function] `reasons/mcp_client.py:McpBridge.list_tools` — Returns the cached tool list with `input_schema` captured after `session.list_tools()`; use this to dump the actual schemas.
- [function] `reasons/mcp_server.py:search` — Representative FastMCP tool; shows how `str`/`int` defaults feed auto-generated schemas without `enum`/`minimum`.
- [file] `reasons/mcp_server.py` — Read past line 500 to confirm the trailing tools (`status`, `list_gated`, `reject_proposal`, `withdraw_proposal`, `topics`) also lack explicit constraints.
- [general] `fastmcp-schema-generation` — Understand exactly how FastMCP maps type hints and docstrings to JSON Schema; this governs what lands in `inputSchema`.
- [function] `reasons/mcp_client.py:_session_lifecycle` — The lifecycle where `list_tools()` is called and `initialize()` captures instructions; useful for adding a schema-snapshot diagnostic.

## Beliefs

- `list-tools-is-wire-contract` — The only path by which an LLM client observes tool parameter constraints is the `list_tools()` response, whose `inputSchema` is captured at `reasons/mcp_client.py:82`.
- `input-schema-is-auto-generated` — Each tool's `inputSchema` is derived by FastMCP from the decorated Python function signature and docstring in `reasons/mcp_server.py`, not authored by hand.
- `docstring-constraints-not-in-schema` — No `Literal[...]`, `enum=`, or `minimum`-style annotation exists anywhere in the repo; the `minimum|enum` grep's 44 matches are all `enumerate(...)` false positives, so the emitted schemas cannot contain those constraints.
- `node-ids-lacks-min-items` — `nogood.node_ids` and `propose_nogood.node_ids` are typed as plain `list[str]` with no `minItems: 2`, despite docstrings requiring at least 2 nodes.
- `mcp-is-optional-dependency` — The MCP server and client require the optional extra `mcp>=1.0` declared in `pyproject.toml`, so running `list_tools()` needs `pip install 'ftl-reasons[mcp]'`.
