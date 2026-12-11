---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Read the "Transports → stdio" section of the official spec (newline-delimited JSON-RPC 2.0, stdout reserved, stderr for logs) to diff against the SDK.

# Spec: Transports → stdio, diffed against the SDK

## Caveat up front

The observations contain **no copy of the spec text** and **no vendored `mcp` SDK source** — `pyproject.toml` only declares `mcp = ["mcp>=1.0"]` as an optional extra, and nothing under `reasons/` implements JSON-RPC framing. So a *line-level* diff against the SDK is not possible from this data. What *is* possible, and what matters here, is an **architectural** diff: what the spec requires, what the SDK owns, and where this repo's own code could violate it.

---

## 1. What the stdio transport requires

The MCP stdio transport section says roughly:

| Requirement | Detail |
|---|---|
| Process model | Client spawns the server as a subprocess and talks over its `stdin`/`stdout`. |
| Framing | One JSON-RPC 2.0 message **per line**, terminated by `\n`. Messages **must not contain embedded newlines**. UTF-8. |
| `stdout` | **Reserved exclusively** for protocol messages. The server must write nothing else there — no banners, no `print()`, no warnings. |
| `stdin` | Same rule in reverse: only valid MCP messages. |
| `stderr` | The **only** sanctioned log channel. Servers may write freely; clients may capture, forward, or drop it. |
| No LSP headers | Unlike LSP there is no `Content-Length:` header — pure NDJSON. |

The two practical failure modes this creates are (a) stray `print()` corrupting the frame stream and (b) a dependency logging to stdout on import.

---

## 2. What the SDK actually does for this repo

**Server side — `reasons/mcp_server.py`**

- Line 1's docstring already commits to the contract: *"exposes belief network tools over stdio."*
- The transport is not hand-rolled. `FastMCP("reasons")` is constructed at module level, tools are registered via `@mcp.tool()`, and `main()` at the tail of the file does `mcp.run()` after seeding the global `_db` via `_find_db()`. `run()` with no `transport=` argument defaults to stdio in the SDK — the SDK owns process wiring, the readline loop, and `json.dumps` of every response.
- **Critically, every tool returns a `str`.** Several of them are pretty-printed multi-line JSON, e.g. `return json.dumps(api.show_node(...), indent=2)` (`reasons/mcp_server.py:82`, `:95`, `:124`, `:140`, `:154`, `:167`, `:198`, `:217`). This looks like a newline-framing violation but is not: those newlines live *inside a JSON string value*, so the SDK escapes them as `\n` escapes in the wire frame. The rule the spec forbids is a **raw** newline in the frame, and returning multi-line text content is exactly the case the escaping rule exists to permit. Worth stating explicitly because it's the first thing a reviewer will flag.

**Client side — `reasons/mcp_client.py`**

- `from mcp.client.stdio import stdio_client` (line 15) and `async with stdio_client(server_params) as (read, write):` (line 69) — the client also delegates framing entirely to the SDK, so both directions are produced by the same implementation. That's the strongest consistency guarantee available: you cannot get a client/server framing mismatch unless the SDK itself is broken.
- `StdioServerParameters` is built with only `command=parts[0], args=parts[1:]` (~lines 66–68). Nothing else is configured.
- `_call_tool_async` joins MCP **content** parts with `"\n"` — that is MCP result-content concatenation, a level above JSON-RPC framing. Do not confuse the two.

---

## 3. The diff

| Spec rule | Repo/SDK status | Evidence |
|---|---|---|
| NDJSON framing | ✅ delegated to SDK on both ends | `mcp_client.py:15,69`; `mcp.run()` in `mcp_server.py` |
| No `Content-Length` headers | ✅ N/A — SDK does NDJSON | same |
| `stdout` reserved, no other writes | ⚠️ **unverified** — no code in `mcp_server.py` prints, but nothing prevents an imported module from doing so | see §4 |
| `stderr` for logs | ✅ server writes no logs at all; client-side logs go to stderr | `reasons/ask.py:537` `print(f"  MCP tool: ...", file=sys.stderr)` and the ~15 other `file=sys.stderr` sites in `ask.py`, `contradictions.py`, `propose_update.py`, `repair.py` |
| Client closes stdin on exit | ✅ by construction — `close()` sets `_shutdown`, unwinds `stdio_client`'s context manager, which closes the child's stdin | `mcp_client.py` `_session_lifecycle` / `close` |
| UTF-8 | ✅ SDK default (not overridden) | `StdioServerParameters` has no `encoding=` |

**Verdict: compliant by delegation, but compliance is untested and enforced only by convention.**

---

## 4. Where the risk actually lives

1. **No stdout-purity test exists.** `tests/test_mcp_server.py` (641 lines) exercises the tool functions **in-process** — it imports `reasons.mcp_server` and calls `mcp_server.search(...)`, `mcp_server.show(...)` directly, with a `db` fixture setting `mcp_server._db`. It never spawns `reasons-mcp` as a subprocess, never reads a line from a pipe, never asserts that line parses as JSON-RPC. A stray `print()` in `reasons.api` or any transitive import would pass every existing test and break every real client.
2. **`_find_db()` runs before `mcp.run()`.** `main()` calls `_find_db()` eagerly, which touches `os.getcwd()` and `os.path.exists`. Any future logging added there must go to stderr.
3. **The client inherits child stderr.** `StdioServerParameters` is constructed with no `errlog=`, so the SDK's default applies and the child's stderr flows into the parent's stderr — interleaving with `ask.py`'s own `print(..., file=sys.stderr)` progress chatter (`ask.py:407-559`). Spec-legal (stderr is the logs channel), but it makes logs hard to attribute.
4. **`reasons/llm.py:7` is a red herring.** *"CLI-based models pipe prompts to stdin and read responses from stdout"* and `output = result.stdout` (`llm.py:312`) are a **subprocess call to an LLM CLI**, entirely unrelated to the MCP transport. Similarly `reasons/ask.py:122` `obj = json.loads(line)` is line-oriented parsing of something else. Don't count these as transport code.
5. **Transport is not selectable.** `main()` takes no argv, so the server is stdio-only; adding SSE/streamable-HTTP later requires threading a transport argument through `main()`.

---

## 5. What's missing to finish the diff

- The pinned SDK version (only `mcp>=1.0` — the floor, not a lock) and the SDK's `mcp/client/stdio/__init__.py` + server stdio session source.
- The exact spec revision being targeted.
- Any `errlog`/`terminate_on_close` intent — currently all defaults.

## Topics to Explore

- [file] `reasons/mcp_client.py` — The only place `StdioServerParameters` is constructed; check whether `env`, `cwd`, `encoding`, or `errlog` should be pinned rather than defaulted
- [function] `reasons/mcp_server.py:main` — Where `_find_db()` runs before `mcp.run()`; the single place to thread a transport argument or install a stdout guard
- [file] `tests/test_mcp_server.py` — 641 lines of in-process tool tests with zero subprocess/stdio coverage; the natural home for a stdout-purity integration test
- [general] `stdout-purity-test` — Spawn `reasons-mcp`, send one `initialize` line, assert every returned line parses as JSON-RPC and nothing else appears on stdout
- [diff] `mcp-sdk-defaults-vs-spec` — Compare SDK defaults (`env` sanitization, `errlog`, `terminate_on_close`) against the transports spec to find silent divergences

## Beliefs

- `stdio-framing-delegated-to-sdk` — No JSON-RPC framing, newline delimiting, or readline loop is implemented anywhere in `reasons/`; both `stdio_client` (`mcp_client.py:69`) and `FastMCP.run()` delegate it to the `mcp` SDK.
- `mcp-tool-results-contain-escaped-newlines-not-raw-frames` — Tool functions return pretty-printed JSON strings (e.g. `mcp_server.py:82`, `:124`) whose embedded newlines the SDK escapes inside the JSON string, so they do not violate the one-message-per-line rule.
- `mcp-server-lacks-stdout-purity-test` — `tests/test_mcp_server.py` calls tool functions in-process and never spawns the server over a pipe, so any stray stdout write would go undetected by the suite.
- `mcp-bridge-omits-stderr-log-configuration` — `StdioServerParameters` in `mcp_client.py` is built with only `command` and `args`, so child stderr and process environment use SDK defaults.
- `mcp-dependency-is-an-optional-extra` — The `mcp` package is declared as the `mcp` optional extra in `pyproject.toml`, and both `mcp_server.py` and `mcp_client.py` guard the import with a fallback error recommending `pip install 'ftl-reasons[mcp]'`.
