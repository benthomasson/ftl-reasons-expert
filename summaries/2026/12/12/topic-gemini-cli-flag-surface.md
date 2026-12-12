---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Run `gemini --help` and check the Gemini CLI release notes to enumerate tool/MCP flags for `-p`/`-o json` mode.

## What the Task Asks vs. What the Code Actually Does

The task is to **run `gemini --help` and read the Gemini CLI release notes** to enumerate the tool/MCP flags available when the CLI runs in `-p` / `-o json` (headless, JSON output) mode. The observations, however, contain **no `--help` output and no release notes** — only this repository's source and changelog. So I can't produce the authoritative flag list from these observations; I can only reconstruct the invocation this codebase uses and explain where the tool/MCP surface lives (and doesn't live).

### 1. The exact Gemini invocation in this repo

From `reasons/llm.py:51` (`MODEL_COMMANDS`) and the submodel branch at `reasons/llm.py:188`:

```python
# reasons/llm.py:51
"gemini": ["gemini", "--skip-trust", "-o", "json", "-p", ""],

# reasons/llm.py:188
return ["gemini", "--skip-trust", "-m", submodel, "-o", "json", "-p", ""]
```

The module docstring (`reasons/llm.py:7`) says prompts are **piped to stdin** and output is read from stdout. That's why `-p ""` is passed with an empty argument — the prompt comes from stdin, while `-p` is still required to put the CLI into headless (non-interactive) prompt mode.

So the effective command is:

```
gemini --skip-trust [-m <submodel>] -o json -p ""
   ← prompt piped on stdin
   → JSON on stdout, parsed by _parse_cli_json
```

### 2. Tool/MCP flags: none are passed

`find_mcp_flags` in the observations only matches **application code** (`reasons/ask.py`, `reasons/mcp_client.py`) — never the `gemini` command list itself. Likewise:

- `reasons/llm.py:0–200` (full `read_llm_module`) contains no `--allowed-tools`, `--tools`, `--mcp`, or `tools.allowed` arguments in either `MODEL_COMMANDS["gemini"]` or the `gemini:` submodel branch.
- `find_gemini_in_docs` returned **0 matches**, so there's no documentation here that documents the Gemini CLI's tool/MCP flags.
- `find_gemini_flag_references` (`-p`/`--output-format`/subprocess patterns) also returned **0 matches** — the invocation is built up via list literals, not captured by those patterns.

**Conclusion from the repo alone:** this codebase runs Gemini CLI in headless JSON mode with **tool use/MCP left at the CLI's default behavior** for that mode. There are no explicit allow/deny tool flags being set. Whether tools are on/off by default under `-p` `/` `-o json` is exactly what `gemini --help` and the release notes would tell you — and that data is missing here.

### 3. What `-o json` shape the code expects

`reasons/llm.py:_parse_cli_json` (lines ~110–140) decodes Gemini JSON as:

```python
{
  "response": "<text>",
  "stats": { "models": { "<model>": { "tokens": {"input": N, "candidates": M} } } }
}
```

Note the split behavior: Gemini uses `response`/`stats.models.*.tokens`, while the Claude branch uses `result`/`usage`/`total_cost_usd`. That's a hard contract — if a future Gemini CLI (or a flag like `--allowed-tools`) changes the JSON shape, `data.get("response", output)` silently falls back to raw output. Tests `tests/test_llm.py:371` (`test_gemini_json`) and `:390` (`test_gemini_submodel_json`) pin this schema.

### 4. Tool/MCP support here lives in the *app*, not the *CLI*

This is the key architectural point for a colleague:

- `reasons/mcp_client.py` (`McpBridge`) is a **standalone MCP client** the app uses to talk to MCP servers over stdio — it has its own `list_tools`, `call_tool`, and session lifecycle. It is **not** Gemini CLI's MCP server-attachment flag.
- `reasons/ask.py` (`_build_tools_section` at line 350, `_build_mcp_instructions` at line 373, dispatch at line ~534 via `mcp_tool_map`) renders tool descriptions into the **prompt** and dispatches tool calls **itself**.

So the repo's model is: it either (a) asks the CLI a single-shot text question and dispatches MCP tool calls itself, or (b) uses `-m`/`-o json` for token accounting. The Gemini CLI's own MCP/tool flags (e.g. `--allowed-tools`, `--mcp-server`, or whatever `gemini --help` shows for this release) are simply **not wired up** in `reasons/llm.py`.

### 5. What's missing to answer the original question

To fully enumerate tool/MCP flags for `-p`/`-o json` mode, you'd need one of:

1. The actual `gemini --help` output (paste it), or
2. Gemini CLI release notes / changelog for the installed version, or
3. A pinned version of the `gemini` binary used by `reasons/llm.py` so the flag set is deterministic.

Without those, the defensible answer is: **the repo invokes `gemini -o json -p ""` with no tool/MCP flags; any flag enumeration must come from the binary itself, not from this codebase.**

## Topics to Explore

- [file] `reasons/llm.py` — Where `MODEL_COMMANDS` and the `gemini:` branch define the exact CLI invocation; the single source of truth for what flags are passed (and not passed).
- [function] `reasons/llm.py:_parse_cli_json` — The JSON contract (`response`/`stats.models.*.tokens`) that any Gemini flag change must preserve.
- [function] `reasons/ask.py:_build_tools_section` — Alternative to CLI tool flags: how the app describes tools in-prompt when it also handles dispatch.
- [file] `reasons/mcp_client.py` — The application-level MCP bridge (`McpBridge`), which is orthogonal to Gemini CLI's own MCP flags and worth distinguishing.
- [general] `gemini-cli-help-output` — Capture and pin actual `gemini --help` + release notes for the installed version so the flag surface is documented and versioned.

## Beliefs

- `gemini-invocation-uses-o-json-with-empty-p-prompt` — Both `MODEL_COMMANDS["gemini"]` and the `gemini:<submodel>` branch invoke the CLI as `gemini --skip-trust [-m <model>] -o json -p ""`, with the prompt supplied on stdin.
- `gemini-invocation-omits-tool-and-mcp-flags` — No `--allowed-tools`, `--tools`, or MCP server flags are passed to the Gemini CLI by `reasons/llm.py`; tool/MCP support is handled in `reasons/mcp_client.py` and `reasons/ask.py` instead.
- `_parse_cli_json-expects-response-and-stats` — The Gemini JSON parser reads `data["response"]` and `data["stats"]["models"][*]["tokens"]`, unlike the Claude branch which reads `result`/`usage`/`total_cost_usd`.
- `mcp-client-is-app-level-not-gemini-flag` — `McpBridge` in `reasons/mcp_client.py` connects directly to MCP servers over stdio and dispatches tool calls itself; it is not a wrapper around a Gemini CLI MCP flag.
- `gemini-flag-enumeration-requires-external-help-output` — The repository contains no `gemini --help` output or CLI changelog, so tool/MCP flag enumeration must be sourced from the installed binary or its release notes, not from this codebase.
