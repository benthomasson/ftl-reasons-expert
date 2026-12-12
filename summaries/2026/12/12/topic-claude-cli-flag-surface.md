---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Run `claude --help`, `claude -p --help`, and check the Anthropic release notes to enumerate tool/MCP flags for print mode.

## Explanation

### Short answer

The observations **do not contain the outputs of `claude --help`, `claude -p --help`, or the Anthropic release notes**, so they are insufficient to actually *enumerate* tool/MCP flags for print mode. What the observations *do* contain is the only evidence we have about how this codebase currently drives `claude` in print mode — and that evidence is thin: it uses only `-p`, `--output-format json`, and `--model`.

### What the task actually asks for

Concretely, "enumerate tool/MCP flags for print mode" means producing a list like:

- Does `claude -p` accept `--allowedTools` / `--disallowedTools`?
- Does it accept `--mcp-config` (JSON or file path)?
- Does it accept `--permission-mode`?
- Does it accept `--append-system-prompt` / `--system-prompt`?
- Which of those are print-mode-only vs. also in interactiv?

None of that was captured. The searches in the observations were structured to *look* for those flags (`allowedTools|disallowedTools|permission-mode|mcp-config|append-system-prompt`), and the results were telling:

- `search_markdown_for_claude_cli_flags` (pattern includes `--mcp|mcp-config|allowedTools|disallowedTools|permission-mode|append-system-prompt`) → **0 matches**.
- `search_all_files_for_print_mode` (pattern `print mode|print-mode|--print\b|claude -p\b`) → **0 matches**.
- `search_python_for_claude_cli_invocations` returned 190 matches, but they are almost all `import subprocess` / `subprocess.TimeoutExpired`, plus **two** actual flag-bearing invocations.

### The only real `claude` invocation evidence in this repo

Two spots matter:

**`reasons/llm.py:50`** — the base command spec:
```python
"claude": ["claude", "-p", "--output-format", "json"],
```

**`reasons/llm.py:185`** — the submodel variant, still adding only one flag:
```python
return ["claude", "-p", "--model", submodel, "--output-format", "json"]
```

That's it. The repo uses `-p` (short form only — never `--print`, which is why the `--print\b` search returned 0), plus `--output-format` and `--model`. No tool or MCP flags are passed to `claude` anywhere.

Execution context is confirmed in `reasons/llm.py`:
- `reasons/llm.py:302` — `subprocess.run(...)` is where the command is actually executed.
- `reasons/llm.py:243` — `raise subprocess.TimeoutExpired(model, timeout)` shows the default 300s timeout pattern, also referenced in `reasons/ask.py:454`, `reasons/ask.py:507`, `reasons/ask.py:555`, and `tests/test_ask.py:198/219/236`.

### Important trap: the repo's `--mcp` flag is **not** a `claude` flag

`reasons/cli.py:4017-4018` defines:
```python
p.add_argument("--mcp", action="append", default=None,
               help="MCP server command as data source (repeatable, e.g. --mcp snowflake-mcp)")
```

This is the **`reasons ask`** CLI's own flag for attaching an MCP server as a *data source*. It is implemented by `reasons/mcp_client.py` (`McpBridge`, using the `mcp` SDK's `stdio_client`), and the tool-call dispatch loop lives in `reasons/ask.py` with tests at `tests/test_ask_mcp.py`. **It does not forward any `--mcp-config` or `--allowedTools` to the `claude` binary** — `ask.py` just calls `invoke_model(...)` from `reasons/llm.py` with the bare invocation above, and interprets tool calls from the model's text output itself (see `tests/test_ask_mcp.py::TestAskWithMcpDispatch`).

So if someone tried to answer this task by reading this repo, they could easily confuse `reasons ask --mcp` with a Claude CLI flag. It isn't one.

### Why the observations are insufficient

The task is an *environment-discovery* task. The evidence gathered here is all *inside the repo*, and it only proves:

1. The codebase invokes `claude -p --output-format json [--model X]`.
2. The codebase has no references to `--allowedTools`, `--disallowedTools`, `--permission-mode`, `--mcp-config`, or `--append-system-prompt`.
3. The `--mcp` flag in this repo is unrelated to `claude`.

To complete the task you need **three additional observations**:

1. Captured stdout of `claude --help` (top-level flags).
2. Captured stdout of `claude -p --help` or `claude --print --help` (print-mode flags).
3. The Anthropic release-notes page (or `CHANGELOG` for the `claude` CLI), which is where print-mode-only tool/MCP flags are likely documented.

None of these appear in the gathered observations — `CHANGELOG.md` here is the *reasons* project's changelog (`# Changelog` entries `0.18.0` … `0.1.0`), not Anthropic's.

### Suggested next observation requests

- `subprocess.run(["claude", "--help"], capture_output=True, text=True).stdout`
- `subprocess.run(["claude", "-p", "--help"], capture_output=True, text=True).stdout`
- Fetch `https://docs.anthropic.com/en/docs/claude-code/...` release notes / CLI reference.

## Topics to Explore

- [file] `reasons/llm.py` — Contains the only `claude -p` command specifications (lines 50, 185) and the `subprocess.run` execution path (line 302); this is where new flags would need to be threaded through.
- [function] `reasons/llm.py:invoke_model` — The public entry point that `ask.py`/`derive.py` call; changing the flag set for print mode would most likely happen here.
- [file] `reasons/mcp_client.py` — The `McpBridge` used by `reasons ask --mcp`; important to distinguish from any `claude --mcp-config` flag.
- [general] `claude-cli-help-output` — You still need to capture `claude --help` and `claude -p --help` stdout to answer the task.
- [general] `anthropic-release-notes` — Fetch the release notes/CLI reference to enumerate print-mode tool/MCP flags (e.g. `--allowedTools`, `--mcp-config`, `--permission-mode`).

## Beliefs

- `claude-print-invocation-uses-p-and-output-format-json` — `reasons/llm.py:50` constructs the base `claude` command as `["claude", "-p", "--output-format", "json"]`, using only `-p` (never `--print`) and `--output-format`.
- `claude-print-invocation-adds-model-flag` — `reasons/llm.py:185` extends the command with `--model <submodel>` for the submodel variant, still passing only `-p`, `--model`, and `--output-format`.
- `reasons-mcp-flag-is-independent-of-claude` — The `--mcp` flag at `reasons/cli.py:4017-4018` is the `reasons ask` command's own data-source flag, handled by `reasons/mcp_client.py:McpBridge`, and is never forwarded to the `claude` subprocess.
- `repo-has-no-claude-tool-or-mcp-flags` — Searches for `--allowedTools`, `--disallowedTools`, `--permission-mode`, `--mcp-config`, and `--append-system-prompt` across the repo return zero non-subprocess matches; the codebase does not use any of these flags.
- `claude-subprocess-default-timeout-is-300s` — `reasons/llm.py:243` raises `subprocess.TimeoutExpired(model, timeout)` and `tests/test_ask.py:198` uses `subprocess.TimeoutExpired("claude", 300)`, establishing 300s as the default Claude invocation timeout.
