---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Identify which MCP server supplies `read`, `find_usages`, and scoped regex search; the observed `reasons` server does not.

## Answer

Based on the provided observations, **the MCP server that supplies `read`, `find_usages`, and scoped regex search cannot be identified from this repository snapshot**. The only MCP server actually defined in the observed code is the `reasons` server, and it does **not** expose those tools.

Evidence:

- `.claude/skills` contains only `.claude/skills/reasons/SKILL.md`; there is no other MCP-server skill or config visible.
- `find_usages` has **zero matches** in the observed grep results: `grep_find_usages_mentions.matches = []`, `total_count = 0`.
- `reasons/mcp_server.py:1` describes the only defined MCP server as:  
  > `"""MCP server for ftl-reasons — exposes belief network tools over stdio."""`
- Inside `reasons/mcp_server.py`, the server is created as `mcp = FastMCP("reasons")`, and its tools are belief-network operations: `search`, `show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace`, `compact`, and proposal tools. There is no `read`, no `find_usages`, and no scoped regex-search tool.
- The `search` tool at `reasons/mcp_server.py:58` is not a file/scoped regex search. It calls `api.search(...)` at `reasons/mcp_server.py:70`, i.e. belief-network full-text search.
- `reasons/mcp_client.py:1` describes a generic MCP client bridge for connecting to MCP servers as data-source adapters. `reasons/mcp_client.py:30` describes a synchronous bridge to an MCP server over stdio. This is client plumbing, not a server that supplies those tools.
- `reasons/cli.py:4018` exposes a repeatable `--mcp` option:  
  > `help="MCP server command as data source (repeatable, e.g. --mcp snowflake-mcp)"`  
  and `reasons/cli.py:1553-1573` gathers `mcp_servers` and passes them into `ask`. This shows external MCP servers can be configured at runtime, but the concrete server declaration is not present in the observations.
- `reasons/ask.py:350` and `reasons/ask.py:373` build prompt/tool/instruction sections from connected MCP bridges; again, this is generic integration code, not a concrete server definition.
- `reasons_lib/mcp_server.py:1-2` is only a backwards-compatibility shim re-exporting `reasons.mcp_server`.

So: the observed `reasons` MCP server does not supply `read`, `find_usages`, or scoped regex search. The server that does is **not visible in the provided codebase observations**. To identify it, you would need the actual MCP configuration for the Claude/Claude Code environment, such as `.mcp.json`, `claude_desktop_config.json`, `.claude/settings*.json`, `claude mcp list` output, or the package/command that registers the external MCP server.

## Topics to Explore

- [file] `.claude/skills/reasons/SKILL.md` — May document how the `reasons` skill is intended to be used and whether it references other MCP servers or tools.
- [file] `reasons/mcp_client.py` — Shows how external MCP servers are connected, but not which concrete server is configured.
- [file] `reasons/cli.py` — Contains the `--mcp` option and `mcp_servers` assembly path where an external server command would be supplied.
- [general] `MCP configuration` — Check the actual Claude/Claude Code MCP config files or `claude mcp list` output to identify the server exposing `read`, `find_usages`, and regex search.
- [file] `reasons/mcp_server.py` — Confirms the full observed `reasons` server surface and shows it is a belief-network server, not a code-search server.

## Beliefs

- `reasons-mcp-server-exposes-belief-network-tools` — The only MCP server defined in the observed files is `FastMCP("reasons")` in `reasons/mcp_server.py`, exposing belief-network tools.
- `find-usages-absent-from-observed-code` — Grep for `find_usages` returns zero matches across the observed codebase.
- `reasons-mcp-server-has-no-read-find-usages-scoped-regex-tools` — The observed `reasons` tool list includes `search`, `show`, `explain`, `add`, `retract`, etc., but not `read`, `find_usages`, or scoped regex search.
- `mcp-client-is-generic-bridge` — `reasons/mcp_client.py` is a generic stdio MCP client bridge, not a server definition containing those tools.
- `external-mcp-servers-are-runtime-configurable` — `reasons/cli.py` exposes a repeatable `--mcp` option for external MCP server commands, but no concrete external server is shown in the observations.
