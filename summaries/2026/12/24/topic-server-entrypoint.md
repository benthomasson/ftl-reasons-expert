---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: The `reasons-mcp` console script / `mcp.run()` call is not present in the observed slice; finding it will confirm the transport and the process wiring that `stdio_client` targets.

# The Missing Server Entry Point: What the Slice Proves, What It Can't, and Why the Greps Are Red Herrings

**Short version:** Half the premise is already resolved by the slice. The `reasons-mcp` console script *declaration* **is** present — `pyproject.toml` line 27 binds it to `reasons.mcp_server:main`. What's genuinely absent is the *body* of that `main()` and its `mcp.run()` call: `reasons/mcp_server.py` is 600 lines and only lines 0–199 were read, ending mid-Tier-2 inside `what_if`. And the pattern searches that "failed to find" `mcp.run` are provably unreliable — two of three returned zero matches for strings visibly present in files from the same batch. The negative results are search-scope artifacts, not evidence.

*(Line numbers below are 0-indexed, matching the observation tool's `start_line` convention.)*

## 1. What the slice already establishes

### The entry point exists (pyproject.toml)

`[project.scripts]` at lines 25–27:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

Two consequences:

- The `reasons-mcp` executable is generated at install time as a thin wrapper that imports `reasons.mcp_server` and calls `main()`. So `main` **must** be importable from that module — if it didn't exist, the script would die with `AttributeError` at launch. It lives in the 400 unread lines.
- Line 18 (`mcp = ["mcp>=1.0"]`) is the optional extra supplying `FastMCP`. Without it, the import guard at `reasons/mcp_server.py` lines 14–20 raises at import time — the spawned child would exit before speaking any MCP, and the client would surface that as a connection error (see §3).

### The server object is built at import time (reasons/mcp_server.py, lines 0–199)

- Line 24: `mcp = FastMCP("reasons")` — the server instance exists the moment the module is imported.
- Lines ~55–199: eight `@mcp.tool()` handlers (`search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, and the start of `what_if`) register themselves **at import time**. No `main`, no `.run(` anywhere in the observed 200 lines.
- Lines 29–50: `_find_db()` / `_get_db()` — DB resolution is lazy and memoized: `REASONS_DB` env → walk up from cwd for `reasons.db` → `api.DEFAULT_DB`.
- Line 0 (docstring): "exposes belief network tools over stdio" — a *stated intent*, not a confirmed mechanism. The mechanism is exactly what we haven't seen.

### The client half is fully observed (reasons/mcp_client.py, all 132 lines)

`McpBridge._session_lifecycle` (lines 62–88) is the entire client-side contract:

```python
parts = shlex.split(self.command)                          # line 63
server_params = StdioServerParameters(
    command=parts[0], args=parts[1:],                      # lines 64–66
)
async with stdio_client(server_params) as (read, write):   # line 68
    async with ClientSession(read, write) as session:      # line 69
        result = await session.initialize()                # line 72
        tools_result = await session.list_tools()          # line 76
```

`stdio_client` **spawns `command` as a child subprocess** and connects its stdin/stdout to the streams `ClientSession` uses. Whatever string `McpBridge` was constructed with gets exec'd, and that process must speak MCP JSON-RPC over stdio. The `reasons-mcp` script is the obvious target.

## 2. Why the zero-match searches prove nothing

| Search | Pattern | Reported | Ground truth in the same batch |
|---|---|---|---|
| `locate_mcp_run_calls` | `\.run\(\|mcp\.run` | 0 | Unverifiable either way — see next two rows |
| `find_stdio_client_usages` | `stdio_client\|StdioServerParameters` | 0 | **Contradicted**: `reasons/mcp_client.py` lines 13–14 import both symbols verbatim |
| `check_cli_mcp_wiring` | `reasons-mcp\|reasons_mcp\|mcp` | 0 | **Contradicted**: `pyproject.toml` line 27 contains `reasons-mcp`; line 18 contains `mcp` |

Two of three searches missed strings plainly visible in files returned by the same observation batch. The search corpus therefore does not include `pyproject.toml`, `reasons/mcp_client.py`, or — almost certainly — `reasons/mcp_server.py`. Treat `locate_mcp_run_calls → 0` as a scope artifact. The reliable instruments are the direct file reads, and they stop 400 lines short of the answer.

## 3. The wiring chain, reconstructed

```
[unobserved caller — mcp_client.py docstring (lines 2–3) points at ask.py]
  └─ McpBridge(command="reasons-mcp …")        # exact string unconfirmed
      └─ connect() (mcp_client.py:47)
          └─ background thread + dedicated asyncio loop (_run_loop, :58)
              └─ _session_lifecycle (:62)
                  ├─ StdioServerParameters(command="reasons-mcp", args=[])   # :64–66
                  └─ stdio_client(...)                                        # :68
                      └─ SPAWNS the `reasons-mcp` console script as a child
                         process; its stdin/stdout become (read, write)
                          └─ setuptools wrapper (from pyproject.toml:27)
                             calls reasons.mcp_server:main()
                              └─ module import has already registered every
                                 @mcp.tool() handler
                              └─ main() → mcp.run(...)      ◄── UNOBSERVED,
                                  presumably in lines ~200–600
                                  └─ FastMCP serves MCP over the child's stdio
              └─ session.initialize() (:72) → list_tools() (:76)
                 → _ready.set() (:87) → bridge returns to the sync caller
```

The client's failure modes make the contract observable without the server tail:

- **Dead child or protocol error**: `initialize()` raises → caught at lines 89–91 (`self._error = e; self._ready.set()`) → re-raised by `connect()` at lines 55–56.
- **Child alive but not speaking stdio** (wrong transport): `_ready` never sets → `TimeoutError` at lines 53–54 (30s).

So the client code *constrains* the answer: for this pair to work at all, `main()` must end in a blocking stdio serve loop. FastMCP's `run()` defaults to the stdio transport, so the expected finding is either bare `mcp.run()` or `mcp.run(transport="stdio")` — confirmation, not surprise.

Teardown is symmetric: `McpBridge.close()` (lines 115–122) sets the `_shutdown` asyncio event thread-safely, unblocking `await self._shutdown.wait()` (line 88); unwinding the two context managers lets `stdio_client`'s exit terminate the child, taking `mcp.run()`'s serve loop down with it.

## 4. What reading lines 200–600 will actually settle

1. **Explicit transport vs. default.** An explicit `transport="stdio"` removes all doubt; a bare `mcp.run()` relies on the FastMCP default.
2. **Startup side effects and stdout hygiene.** Whether `main()` eagerly resolves the DB (fail-fast) or leaves it lazy in `_get_db()`. Critically, anything printed to **stdout** before/around `mcp.run()` corrupts the JSON-RPC stream the client parses — correct output must go to stderr.
3. **What else is registered.** 400 unread lines plausibly hold Tier 3 tools and possibly `@mcp.resource`/`@mcp.prompt` handlers. The client only ever calls `list_tools()` (line 76), so resources/prompts would be *invisible* to `McpBridge` even if present.
4. **A `__main__` guard** — whether `python -m reasons.mcp_server` is a supported launch path for dev without installing.

## 5. Two gaps the server tail won't close

- **The bridge's caller is unobserved.** Nothing shows where `McpBridge(command)` is constructed or what command string is passed. The process `stdio_client` targets is ultimately *that string* — `reasons-mcp` is an inference from packaging, not an observation.
- **Environment propagation is unverified.** `StdioServerParameters` at lines 64–66 is built with only `command`/`args` — no `env`, no `cwd`. Whether `REASONS_DB` set in the client's environment reaches the spawned server depends on the installed SDK's default child-environment handling (the SDK builds a filtered default environment rather than forwarding the parent's wholesale, in the versions I know). If it doesn't propagate, `_find_db()` (mcp_server.py lines 29–42) silently falls back to the cwd walk — and cwd *is* inherited. The docstring's Claude Code example (`claude mcp add … -e REASONS_DB=…`, line 8) shows external clients passing env explicitly; `McpBridge` currently does not.

Also: `reasons_lib/mcp_server.py` is a 3-line `import *` shim, but the console script binds to `reasons.mcp_server:main` directly, so the backwards-compat layer plays no role in this wiring.

## Bottom line

The premise needs one correction and still owes one confirmation. Correction: the `reasons-mcp` console script **is** in the slice (`pyproject.toml` line 27), and it guarantees a `main` in `reasons.mcp_server.py`. Confirmation still owed: `main()`'s body and its `mcp.run()` call sit in the unobserved lines 200–600, and the greps can't help because they demonstrably aren't searching these files. The client (`stdio_client` at `reasons/mcp_client.py` line 68) fully determines the contract — subprocess + stdio — so the remaining read is about *how* the server fulfills it, not *whether* it does.

## Topics to Explore

- [function] `reasons/mcp_server.py:main` — The unobserved entry point guaranteed by pyproject.toml line 27; read lines ~200–600 to confirm the `mcp.run()` transport argument, any pre-run DB resolution, and whether startup output is routed to stderr (stdout would corrupt the protocol stream).
- [file] `reasons/cli.py` — Target of the sibling `reasons` console script (pyproject.toml line 26); check whether the CLI has an `mcp` subcommand or server-launch path that duplicates or wraps `reasons-mcp`, since the `check_cli_mcp_wiring` search was inconclusive.
- [general] `mcp-bridge-callers` — Locate where `McpBridge(command)` is instantiated (the mcp_client.py docstring points at ask.py) to learn the exact command string `stdio_client` spawns and the production connect/close lifecycle.
- [general] `stdio-env-propagation` — Verify how the installed `mcp` SDK (>=1.0, unpinned upper bound) builds the child environment when `StdioServerParameters.env` is None; this determines whether `REASONS_DB` reaches the server or whether `_find_db`'s cwd walk governs DB discovery.
- [general] `mcp-integration-tests` — Search `tests/` (pyproject.toml sets `testpaths = ["tests"]`) for tests that launch the server end-to-end; they would encode the expected transport, command, and handshake behavior independently of the unread tail.

## Beliefs

- `reasons-mcp-maps-to-mcp-server-main` — The `reasons-mcp` console script (pyproject.toml line 27) invokes `reasons.mcp_server:main`, so `main` must be defined in the unobserved tail of the 600-line `reasons/mcp_server.py`; the observed first 200 lines contain no `main`.
- `search-corpus-excludes-observed-files` — The pattern searches returned zero matches for strings visibly present in the same batch (`stdio_client` at `reasons/mcp_client.py` line 14; `reasons-mcp` at `pyproject.toml` line 27), so the zero-match for `mcp.run` is a search-scope artifact, not evidence of absence.
- `stdio-client-spawns-command-as-subprocess` — `McpBridge._session_lifecycle` (`reasons/mcp_client.py` lines 62–68) builds `StdioServerParameters` from the shlex-split command and enters `stdio_client`, which execs that command as a child process and carries MCP traffic over its stdin/stdout.
- `tool-registration-precedes-mcp-run` — Every `@mcp.tool()` handler in `reasons/mcp_server.py` registers at import time (lines ~55–199), so the tool registry is complete before `main()` runs and the client's `list_tools()` snapshot (line 76) is fixed at server startup.
- `bridge-omits-env-in-server-params` — `StdioServerParameters` is constructed with only `command` and `args` (`reasons/mcp_client.py` lines 64–66); `REASONS_DB` reaches the spawned server only if the installed MCP SDK's default child environment includes it.
