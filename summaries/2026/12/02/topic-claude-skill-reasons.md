---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Topic: See `.claude/skills/reasons/SKILL.md` for how the reasons MCP tools are meant to be invoked from an agent session.

# How the `reasons` MCP tools are meant to be invoked from an agent session

## The short answer (with an important caveat)

**`.claude/skills/reasons/SKILL.md` does *not* describe MCP invocation.** It is a Bash/CLI skill file. Its frontmatter grants only shell and file tools:

```yaml
allowed-tools: Bash(reasons *), Bash(cd * && uv run reasons *), Bash(uvx *reasons*), Read, Grep, Glob
```

There is no MCP namespace, no `mcp__reasons__*` tool names, and no `mcp add` instructions anywhere in the 269-line file. The grep observation confirms this — `grep_mcp_docs` for `mcp|MCP` in `SKILL.md` returned **0 matches**.

So the honest interpretation of the task is: **the skill describes an agent-driven invocation protocol for a `reasons` surface, but the surface it teaches is the CLI, while a separate MCP server exists in `reasons/mcp_server.py` that is *not* covered by the skill.** Everything below separates what SKILL.md actually says from what the MCP layer actually does.

---

## What SKILL.md actually specifies

### 1. Invocation strategy: three-tier CLI fallback

SKILL.md's "How to Run" section tells the agent to try, in order:

1. `reasons $ARGUMENTS` — when installed via `uv tool install -e ~/git/ftl-reasons`
2. `cd ~/git/ftl-reasons && uv run reasons $ARGUMENTS` — when running from the source checkout
3. `uvx --from ftl-reasons reasons $ARGUMENTS` — the fallback

Every example in the file (`reasons add ... --sl a,b`, `reasons retract ...`, `reasons challenge ...`, `reasons nogood a b`) is written against that CLI, and the skill assumes the agent can execute it through the `Bash(...)` permissions declared in the frontmatter. There is no code path in the skill where the agent emits a structured tool call — it shells out and reads stdout.

### 2. Positional-argument convention

The skill declares `argument-hint: "[init|add|retract|assert|challenge|defend|convert-to-premise|summarize|nogood|trace|status|show|explain|search|list|hash-sources|check-stale|compact|propagate|import-beliefs|import-json|export|export-markdown|log] [args...]"`, and the body fills in `$ARGUMENTS` for every recommended command. This is the skill's *actual* "tool interface": a single CLI entry point with a subcommand + args string.

### 3. Return-as-conversation semantics

The skill closes with an "After Any Command" section that defines the agent's expected follow-up behaviour:

- after `retract`, "report what cascaded and suggest running `status`"
- after `challenge`, "report what went OUT and the blast radius"
- after `defend`, "report what was restored"
- after `nogood`, "report what premise was backtracked to and what cascaded"

That is the closest thing in SKILL.md to an "agent invocation contract": one CLI call in, a human-readable summary out, plus a recommended next CLI call.

---

## What the MCP layer actually provides (not described by SKILL.md)

The MCP server lives in `reasons/mcp_server.py` and is installed by the `reasons-mcp` entry point in `pyproject.toml`:

```toml
[project.scripts]
reasons = "reasons.cli:main"
reasons-mcp = "reasons.mcp_server:main"
```

The `mcp` optional dependency (`pyproject.toml`, `[project.optional-dependencies]`) gates it: `mcp = ["mcp>=1.0"]`, matching the import guard in `mcp_server.py` that raises `ImportError("... Install with: pip install 'ftl-reasons[mcp]'")`.

### Server shape

`mcp_server.py` builds a single `FastMCP("reasons")` instance (`mcp = FastMCP("reasons")`, near line 24 of the returned slice) and decorates each operation with `@mcp.tool()`. The documented launch commands, per the file's module docstring, are:

```
claude mcp add reasons -- reasons-mcp
claude mcp add reasons -e REASONS_DB=/path/to/reasons.db -- reasons-mcp
```

An agent session that uses MCP therefore talks to tools by **name**, not by shelling out — e.g. `search(...)`, `show(node_id)`, `retract(node_id, reason)`, `assert_belief(node_id)`, `what_if(node_id, action="supersede", text=...)`. These are ordinary `FastMCP` tool calls; there is no `$ARGUMENTS` substitution.

### DB resolution is deliberately shared with the CLI

`_find_db()` (in `mcp_server.py`, just above the first `@mcp.tool()`) replicates the CLI's discovery:

1. `REASONS_DB` env var wins outright.
2. Otherwise walk **up** from `os.getcwd()` until a `reasons.db` is found — the docstring says "matching CLI behavior".
3. Otherwise fall back to `api.DEFAULT_DB`.

`_get_db()` caches the result in the module-global `_db`, which is exactly what `tests/test_mcp_server.py` reaches into (`mcp_server._db = db_path`) to point every tool at a tmp DB. This is why the same agent session can be run from a repo subdirectory and still hit the same registry the CLI would.

### Return payloads

The MCP tools are n**ot** all symmetric:

- Most (`show`, `explain`, `list_beliefs`, `add`, `retract`, `assert_belief`, `what_if`, `add_justification`, `nogood`, `trace`, `propose_*`, `list_proposals`, `show_proposal`, `accept_proposal`) return `json.dumps(..., indent=2)` — a JSON string.
- `search` delegates straight to `api.search(...)` and returns whatever format the caller asked for (`"markdown"`, `"json"`, `"minimal"`, `"names-only"`).
- `compact` returns raw priority-ordered text for context injection.
- Error cases on the primary operations short-circuit to `json.dumps({"error": "..."})` rather than raising — for example `show("nonexistent")` returns `{"error": "Node 'nonexistent' not found"}`, as asserted in `tests/test_mcp_server.py::TestShowTool::test_show_missing_returns_error`. That is the MCP-layer analogue of the skill's "report what happened" instruction.

---

## Where the skill and the MCP server diverge

This is the part that will bite a colleague, so it's worth being blunt:

| Skill (CLI) | MCP tool (`mcp_server.py`) | Notes |
|---|---|---|
| `reasons show` | `show(node_id)` | same semantics |
| `reasons explain` | `explain(node_id)` | same semantics |
| `reasons list` | `list_beliefs(...)` | **renamed**; MCP adds `namespace` filter |
| `reasons add` | `add(node_id, text, sl, unless, label)` | MCP drops `--source`/`--source_url` on `add` (they appear on `propose_add` instead) |
| `reasons retract` | `retract(node_id, reason="")` | same |
| `reasons assert` | `assert_belief(node_id)` | **renamed** (bare `assert` is a Python keyword) |
| `reasons search` | `search(query, ...)` | same |
| `reasons compact` | `compact(budget, include_out, output_format)` | same |
| `reasons trace` | `trace(node_id)` | same |
| `reasons nogood` | `nogood(node_ids: list[str])` | MCP takes a list, CLI takes variadic args |
| — | `what_if(node_id, action, text, new_id)` | **MCP-only**: dry-run retract/assert/supersede |
| — | `add_justification(...)` | **MCP-only**: attach a second justification without editing DB |
| `reasons challenge`, `defend` | *(absent)* | dialectical ops are CLI-only in the observed slice |
| `reasons convert-to-premise` | *(absent)* | CLI-only |
| `reasons status`, `hash-sources`, `check-stale`, `propagate`, `log`, `import-beliefs`, `import-json`, `export`, `export-markdown` | *(absent from the visible 500 lines; some appear in tests as `status()`, `export_markdown()`, `list_gated()`, `topics()`)* | the tail of `mcp_server.py` (600 lines total, 500 observed) clearly has more tools — see `tests/test_mcp_server.py::TestStatusTool`, `TestListGatedTool`, `TestExportMarkdownTool`, `TestTopicsTool` |
| — | `propose_retract`, `propose_supersede`, `propose_add`, `propose_nogood`, `propose_update`, `list_proposals`, `show_proposal`, `accept_proposal` (+ `reject_proposal`/`withdraw_proposal` exercised in tests) | **entirely MCP-only** — the skill has no proposal workflow at all |

Two consequences worth flagging to the reader:

1. **A skill-primed agent and an MCP-primed agent are different agents.** If you hand an agent SKILL.md, it will `Bash(reasons * ...)` and will never discover `what_if`, `propose_*`, or `accept_proposal` — those are invisible from the skill's perspective. Conversely, an agent wired via `claude mcp add reasons -- reasons-mcp` gets the MCP tool list but not the `challenge`/`defend`/`import-beliefs` operations described in the skill.
2. **The rename from `assert` → `assert_belief` is not cosmetic.** Any prompt or script that tries to call a tool literally named `assert` on the MCP server will not find it.

---

## How an MCP agent session is actually meant to call the tools

Combining the pieces, there are two supported paths.

### Path A — direct MCP client

Register the server once (per `mcp_server.py`'s module docstring):

```
claude mcp add reasons -- reasons-mcp
# or, pinning the DB:
claude mcp add reasons -e REASONS_DB=/path/to/reasons.db -- reasons-mcp
```

The session then calls tools by the names registered by `@mcp.tool()` in `mcp_server.py` and reads the JSON string back. The DB is auto-discovered by `_find_db()` from the cwd, so the same rule as the skill's `reasons` CLI applies: run from inside (or below) the directory containing `reasons.db`.

### Path B — via `reasons ask` + `McpBridge`

`reasons/mcp_client.py` exists specifically so the CLI's own `ask` subcommand can dispatch tool calls to *any* stdio MCP server, including `reasons-mcp` itself. `McpBridge` (`mcp_client.py:class McpBridge`):

- spawns the server with `StdioServerParameters(command=..., args=shlex.split(self.command))` (`_session_lifecycle`),
- runs a persistent asyncio loop on a daemon thread so the session survives across multiple `call_tool` invocations,
- exposes `list_tools()`, `get_instructions()`, and a synchronous `call_tool(name, arguments)` that returns the concatenated text content of the MCP response.

`tests/test_ask_mcp.py` shows the contract the agent loop expects: `_build_tools_section([bridge])` renders each tool's `input_schema` into a prompt, `extract_tool_call` parses the agent's `{"tool": ..., ...}` JSON, and `ask()` dispatches to `bridge.call_tool(name, args)` (see `TestAskWithMcpDispatch::test_mcp_tool_dispatched`). MCP tool errors are captured into the tool history rather than re-raised (`test_mcp_tool_error_handled`), and the iteration budget bumps from the default to 5 when any MCP server is attached (`test_max_iterations_bumped_with_mcp`).

That is the closest the repo comes to a written "agent invocation contract" for the MCP layer — and it lives in tests, not in SKILL.md.

---

## What SKILL.md contributes that *does* carry over

Even though the invocation mechanism differs, three things in SKILL.md remain the right mental model and should be applied verbatim to MCP tool calls:

1. **Cascade-first, don't hand-retract.** "Do not manually retract dependents — the cascade handles it." Applies identically to `retract(...)` and to `accept_proposal(...)` on a `retract` proposal.
2. **The `Reasons vs beliefs` rule of thumb.** If beliefs depend on other beliefs → `reasons`; if they depend only on external sources → `beliefs`. This is the reason the MCP server exposes justification-based adds (`sl`, `unless`) rather than the flat `beliefs` registry operations.
3. **Concise reporting after mutations.** The "After Any Command" guidance (report cascades, report blast radius, keep responses short because "the tool output speaks for itself") is how the agent should treat MCP JSON responses too — paraphrase the `changed`/`went_in`/`total_affected` fields rather than dumping raw JSON into chat.

---

## What is missing from the observations

- **The last ~100 lines of `reasons/mcp_server.py`** (600 total, 500 returned). Tests reference `mcp_server.status`, `list_gated`, `export_markdown`, `topics`, `reject_proposal`, `withdraw_proposal` — the remaining tools and the `main()` entry point should be read to complete the tool inventory.
- **`.claude/skills/reasons/` siblings** — is there another skill file (or a `README`) that documents MCP usage? The grep only covered SKILL.md.
- **`reasons/ask.py`** — only exercised through `tests/test_ask_mcp.py`; the prompt template and the `max_iterations` bump are visible only as test expectations.
- **`reasons/cli.py`** — `grep mcp|MCP` in the CLI returned 0 matches, so the CLI apparently has **no** `--mcp` flag and no `serve` subcommand in the observed state; that means `reasons-mcp` is invoked standalone, not through `reasons mcp`. Worth confirming, since it would mean Path A is the only direct entry point.

---

## Topics to Explore

- [file] `reasons/mcp_server.py` — Read the tail (lines 501–600) to complete the tool inventory: `status`, `list_gated`, `export_markdown`, `topics`, `reject_proposal`, `withdraw_proposal`, and the `main()` entry point that `reasons-mcp` points at.
- [function] `reasons/mcp_client.py:McpBridge._session_lifecycle` — How the stdio transport is spawned, how `initialize()`/`list_tools()` results are cached, and why a persistent event loop thread is required for repeated `call_tool` calls.
- [file] `reasons/ask.py` — The prompt template, `_build_tools_section`, `extract_tool_call`, and the `max_iterations` bump from default to 5 when any MCP server is attached (only observable today via `tests/test_ask_mcp.py`).
- [general] `skill-vs-mcp-surface-drift` — The skill documents `challenge`, `defend`, `convert-to-premise`, `import-beliefs`, `check-stale`, `propagate`; the MCP server does not. Worth deciding whether the skill should gain an MCP section or the server should grow those tools.
- [file] `.claude/skills/reasons/SKILL.md` — Re-read the frontmatter `allowed-tools` line and the "How to Run" section to confirm that the skill is unambiguously a Bash skill, and compare against `pyproject.toml`'s `reasons` / `reasons-mcp` entry points.

## Beliefs

- `reasons-skill-md-invokes-cli-not-mcp` — `.claude/skills/reasons/SKILL.md`'s `allowed-tools` grants only `Bash(reasons *)`, `Bash(cd * && uv run reasons *)`, `Bash(uvx *reasons*)`, `Read`, `Grep`, `Glob`, and the file contains zero occurrences of "mcp"/"MCP".
- `reasons-mcp-requires-mcp-extra` — `reasons/mcp_server.py` raises `ImportError` at import time unless the `mcp` package is installed; `pyproject.toml` declares it as the `mcp = ["mcp>=1.0"]` optional dependency alongside the `reasons-mcp = "reasons.mcp_server:main"` script entry.
- `mcp-server-db-discovery-matches-cli` — `_find_db()` checks `REASONS_DB` first, then walks upward from `os.getcwd()` for `reasons.db`, then falls back to `api.DEFAULT_DB`; the result is memoized in the module global `_db`.
- `mcp-tool-assert-renamed-to-assert-belief` — The CLI subcommand `reasons assert` is exposed over MCP as `assert_belief(node_id)` because bare `assert` is a reserved Python keyword; similarly CLI `list` maps to `list_beliefs`.
- `mcp-tool-errors-return-json-not-raise` — Primary MCP operations (`show`, `explain`, `retract`, `assert_belief`, `trace`, `what_if`, `propose_*`) catch `KeyError`/`ValueError` and return `json.dumps({"error": ...})` rather than letting the exception propagate, as exercised by `tests/test_mcp_server.py`.
- `mcp-exposes-proposal-workflow-absent-from-skill` — The MCP server exposes `propose_retract`, `propose_supersede`, `propose_add`, `propose_nogood`, `propose_update`, `list_proposals`, `show_proposal`, `accept_proposal` (plus reject/withdraw in tests); SKILL.md documents none of them.
- `mcp-bridge-enables-ask-tool-dispatch` — `reasons/mcp_client.py:McpBridge` wraps the async MCP SDK in a background event loop thread so `reasons.ask.ask()` can synchronously dispatch `{"tool": ..., ...}` calls to any stdio MCP server, verified by `tests/test_ask_mcp.py::TestAskWithMcpDispatch::test_mcp_tool_dispatched`.
