---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Check the actual Claude/Claude Code MCP config files or `claude mcp list` output to identify the server exposing `read`, `find_usages`, and regex search.

## Verdict up front

The observations **cannot name the server** — neither `claude mcp list` output nor any user-level Claude config was captured. But they do settle the question by elimination: **the server exposing `read`, `find_usages`, and regex search is neither configured in nor implemented by this repository.** It must be registered outside the repo (user or project-local scope in `~/.claude.json`), and it is *not* the repo's own MCP server, `reasons.mcp_server`, which is a different thing entirely.

## What the observations rule out

**1. No project-scope MCP client config exists in the repo.**
- `.claude/` contains exactly three entries, all under `skills/reasons/SKILL.md` — no `settings.json`, no `settings.local.json`, no server registration.
- A repo-wide grep for `mcpServers|mcp_servers|mcp\.json|claude mcp` returns **0 matches**. The pattern was well-chosen for *client* config (camelCase JSON key, snake_case key, config filename, CLI invocation), and it wouldn't false-positive on server module names like `mcp_server` (singular), so the zero is meaningful: no tracked file wires up an MCP client, and no doc contains a `claude mcp add ...` invocation.
- Caveat: the root listing shows 11 entries but omits `.claude/`, which demonstrably exists — so the listing tool filters dotfiles, and a root-level `.mcp.json` is **unverified, not disproven**.

**2. `find_usages` is implemented nowhere in this codebase.**
The grep for `find_usages` returns **0 matches**. MCP servers register tool names as string literals; if the repo's own server exposed `find_usages`, that string would appear somewhere in `reasons/` or `reasons_lib/`. It doesn't. This eliminates the repo's server *even before reading it*.

**3. The repo ships its own MCP server — but it's the belief-tracking one.**
`reasons_lib/mcp_server.py` is a 3-line shim: line 1 is the docstring ("Backwards-compatibility shim — use `from reasons.mcp_server` instead"), line 2 is `from reasons.mcp_server import *`. The real implementation is `reasons/mcp_server.py`, and its domain is obvious from `CLAUDE.md` (99 lines, Commands section) and `README.md`'s command table: add/retract/assert/status/explain/nogood over a SQLite-backed belief network. Nothing in that surface resembles a generic code-search API.

**4. The docs are silent — and slightly stale — on MCP.**
CLAUDE.md's project-structure listing for `reasons/` doesn't even mention `mcp_server.py`, despite the shim proving it exists. README.md (lines 1–200 read of 244) has no MCP setup section; note the unread tail (lines ~200–244) could mention MCP generically, since the grep patterns used wouldn't match a heading like "## MCP setup".

## Where the config must live

Claude Code registers MCP servers in three scopes:

| Scope | Location | Checked by observations? |
|---|---|---|
| Project | `.mcp.json` at repo root | Partially (dotfile-filtered listing) |
| Local | `~/.claude.json` → `projects["<abs-path>"].mcpServers` | ❌ |
| User | `~/.claude.json` → top-level `mcpServers` | ❌ |

Two corroborating signals point at an external server:

- `find_usages` is not a Claude Code built-in (built-ins are `Read`, `Grep`, `Glob`, etc.), so it must come from MCP — and the observations' own payload shapes (`total_lines`/`start_line`/`lines_returned` on the `read_*` calls; `pattern`/`matches`/`total_count` on the `grep_*` calls; README capped at 200 of 244 lines, suggesting a paged read tool) look like output from exactly such a code-intelligence server already connected to the session that gathered them.
- The trio `read` + `find_usages` + regex search is an LSP-style API that doesn't match well-known open-source servers' naming (e.g., Serena exposes `find_referencing_symbols`), suggesting a custom or org-internal server — plausible given the `ftl-reasons` package hints at an internal toolchain. If it and `reasons.mcp_server` are both registered, `claude mcp list` will show **two distinct servers** — don't conflate them.

## What's missing to close the question

1. `claude mcp list` output, plus `claude mcp get <name>` per server (shows launch command and env).
2. `~/.claude.json` — top-level `mcpServers` (user scope) and `projects["<abs path to this repo>"].mcpServers` (local scope).
3. `ls -la` at repo root to settle the `.mcp.json` question.
4. Contents of `reasons/mcp_server.py` — to enumerate the repo server's actual tools and kill the conflation risk.
5. `.claude/skills/reasons/SKILL.md` — the only Claude artifact in-repo, unread; skills often name the servers/tools the agent is expected to use.
6. `pyproject.toml` — likely declares `mcp`/`fastmcp` deps and an entry point for the repo's server.
7. In an interactive session, `/mcp` lists connected servers and their tools — the most direct answer to "which server exposes `find_usages`".

```bash
claude mcp list
claude mcp get <name-from-list>
ls -la .mcp.json 2>/dev/null
jq '.mcpServers' ~/.claude.json
jq --arg p "$PWD" '.projects[$p].mcpServers' ~/.claude.json
```

## Topics to Explore

- [file] `reasons/mcp_server.py` — The real server behind the `reasons_lib` shim (its line-2 import target); reading it enumerates the repo server's registered tools and definitively separates it from the code-search server.
- [file] `.claude/skills/reasons/SKILL.md` — The only Claude-related artifact in the repo; skill docs often prescribe which MCP servers/tools the agent should use, so it may name the code-search server the workflow assumes.
- [file] `pyproject.toml` — Look for `mcp`/`fastmcp` dependencies and console-script entry points; these reveal how the repo's own server is launched and what a `claude mcp add` command for it would look like.
- [general] `user-scope-mcp-config` — Inspect `~/.claude.json` (top-level `mcpServers` and `projects[...]`) and run `claude mcp list` — the config layer these repo-level observations never touched, and the only remaining place the code-search server can be registered.
- [file] `README.md` — Lines ~200–244 are unread; the grep patterns used wouldn't match a generic "MCP" section, so setup docs for wiring the repo server into Claude could be hiding in the tail.

## Beliefs

- `repo-contains-no-mcp-client-config` — No tracked file configures an MCP client: `.claude/` holds only `skills/reasons/SKILL.md`, and the repo-wide grep for `mcpServers|mcp_servers|mcp\.json|claude mcp` returns 0 matches.
- `find-usages-absent-from-repo` — The string `find_usages` appears nowhere in the codebase (0 grep matches), so no server implemented in this repo — including `reasons.mcp_server` — exposes that tool.
- `reasons-lib-mcp-server-is-a-shim` — `reasons_lib/mcp_server.py` is a 3-line backwards-compat shim whose line 2 (`from reasons.mcp_server import *`) re-exports the real server from `reasons/mcp_server.py`.
- `claude-md-omits-reasons-mcp-server` — CLAUDE.md's project-structure listing omits `mcp_server.py` from `reasons/` even though the module exists, so the repo's own MCP server is undocumented there.
- `code-search-server-config-resides-outside-repo` — With no in-repo client config and `find_usages` absent from the codebase, the server exposing `read`/`find_usages`/regex search is registered in Claude Code's user or local scope (`~/.claude.json`), confirmable via `claude mcp list`.
