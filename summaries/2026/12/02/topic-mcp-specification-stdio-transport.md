---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: The official MCP spec section on stdio framing, useful to cross-check the SDK against the standard.

## The MCP stdio framing spec — and what this codebase actually shows

### Short answer: the framing layer isn't in this repo

The behavior you want to cross-check against the MCP spec is **not implemented in this codebase**. It lives inside the `mcp` Python SDK (declared in `pyproject.toml` line 20 as `mcp = ["mcp>=1.0"]`). This repo is a thin user of that SDK:

| Concern | Where it lives | Evidence |
|---|---|---|
| Spawning the subprocess + wiring stdin/stdout | SDK: `mcp.client.stdio.stdio_client` | `reasons/mcp_client.py:15` (import), `:69` (call site) |
| JSON-RPC session / message framing | SDK: `ClientSession`, `FastMCP` | `reasons/mcp_client.py:14`, `reasons/mcp_server.py:14` |
| Server-side stdio transport | SDK: `mcp.server.fastmcp.FastMCP` | `reasons/mcp_server.py:14` |

The grep for framing keywords (`Content-Length|content-length|framing|newline|jsonrpc|JSON-RPC`) returned **exactly one** hit — `reasons/compact.py:66`:

```python
_char_count = sum(len(l) for l in lines) + len(lines) - 1  # +newlines
```

That is line-counting for a token-budget summary, **not** protocol framing. So the codebase contains zero hand-written framing logic to audit.

---

### What the MCP stdio spec actually says (for cross-checking)

For reference, the "Transports → stdio" section of the MCP spec defines framing as follows (paraphrasing the spec text; versions 2024-11-05 through 2025-06-18 are consistent here):

1. **JSON-RPC 2.0 messages**, one per line, **UTF-8 encoded**.
2. **Delimited by `\n`** — messages **MUST NOT contain embedded newlines**. This is newline-delimited JSON (NDJSON), **not** LSP-style `Content-Length:` header framing.
3. **Server stdout is reserved for protocol messages only.** Any non-MCP write to stdout corrupts the stream. Diagnostic logging goes to **stderr**.
4. **Client writes to server stdin**; the client must not read stdout for anything other than complete lines of JSON-RPC.

The critical implication for this repo: **there is no `Content-Length` framing in MCP stdio**. The single framing-related grep hit confirms the codebase never implements one — correct, but only because the SDK does it. If you were hand-rolling a server, you'd need to be sure you emit exactly one JSON object per `\n` and never log to stdout.

---

### Where the code could violate the spec (indirectly)

Because `FastMCP` handles framing, potential spec violations show up as **stray output** rather than framing bugs. Two spots are worth eyeballing:

- **`reasons/mcp_server.py`** — `FastMCP("reasons")` runs the transport. Any `print(...)` in a tool handler (or in `api.*`) would corrupt stdout. The tool bodies (`search`, `show`, `explain`, …) all return strings and rely on the SDK to serialize them; nothing visible in the provided lines writes to stdout directly — but the truncation at line 400 means tools past `propose_add` weren't shown. That's a gap.
- **`reasons/mcp_client.py:69`** — `async with stdio_client(server_params) as (read, write)` — the `(read, write)` tuple is what `ClientSession` consumes. If the subprocess responds slowly, the SDK still frames correctly; but the 30s readiness timeout at `mcp_client.py:81` and the 60s per-call timeout at `mcp_client.py:125` are the only failure modes this repo exposes, and neither is a framing concern.

---

### What's missing from the observations

To actually cross-check against the spec you would need to inspect:

- The installed `mcp` package source — specifically `mcp/client/stdio/__init__.py` (`stdio_client`) and `mcp/shared/session.py` (`BaseSession._receive_loop`) — which is where the newline-splitting / JSON parsing lives.
- The rest of `reasons/mcp_server.py` (lines ~400–600) to check that no tool handler prints to stdout.
- Whether `FastMCP` in the pinned `mcp>=1.0` version ever used header framing (it did not — but the major-version bump worth confirming against the changelog).

None of that is in the current observation set, so **the claim "this code conforms to the MCP stdio spec" cannot be verified from the code alone** — only "this code delegates framing to the SDK."

## Topics to Explore

- [file] `reasons/mcp_server.py` — The second half (lines 400–600) was truncated; verify no tool handler calls `print()` or otherwise writes to stdout, which would corrupt the newline-delimited JSON stream.
- [function] `reasons/mcp_client.py:McpBridge._session_lifecycle` — The only place `stdio_client` is invoked; confirm `StdioServerParameters` env/cwd handling matches what your installed `mcp` version expects.
- [repo] `modelcontextprotocol/python-sdk` — The upstream source of `stdio_client` and `ClientSession`; the actual framing implementation lives in `mcp/shared/session.py` and `mcp/client/stdio/`.
- [general] `mcp-stdio-transport-spec` — Read the "Transports → stdio" section of the official spec (newline-delimited JSON-RPC 2.0, stdout reserved, stderr for logs) to diff against the SDK.
- [file] `reasons/compact.py` — The only file that matches a "newline" grep; confirm it genuinely has nothing to do with MCP framing (it appears to be text compaction only).

## Beliefs

- `mcp-framing-delegated-to-sdk` — MCP stdio framing (newline-delimited JSON-RPC 2.0) is entirely handled by the `mcp` SDK; this repo contains no hand-written framing code (only `reasons/compact.py:66` matches "newline" and it is unrelated).
- `mcp-client-requires-stdio-client` — `McpBridge._session_lifecycle` at `reasons/mcp_client.py:69` requires the async context manager returned by `mcp.client.stdio.stdio_client`, which yields the `(read, write)` stream pair consumed by `ClientSession`.
- `mcp-server-uses-fastmcp` — `reasons/mcp_server.py:14` imports `mcp.server.fastmcp.FastMCP`, meaning the server-side transport and framing are supplied by the SDK rather than implemented locally.
- `mcp-dependency-is-optional` — `pyproject.toml` line 20 declares `mcp = ["mcp>=1.0"]` as an optional extra; `reasons/mcp_client.py:11-16` gates imports behind a try/except and `_require_mcp()` raises an actionable `ImportError`.
- `mcp-stdio-does-not-use-content-length` — The grep for `Content-Length`/`content-length` found no protocol-framing matches, consistent with the MCP stdio spec which uses newline delimiting rather than LSP-style header framing.
