---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Run `claude --help` and `gemini --help` (or inspect release notes) to confirm whether the underlying binaries expose tool/MCP flags at all; the repo observations alone cannot answer this.

# Explaining the Instruction

The instruction is a caveat about the limits of static code inspection. It says: **you cannot determine the full flag surface of the `claude` and `gemini` CLIs by reading this repo — you must consult the binaries themselves (`--help`) or their release notes.** The repo only reveals the narrow slice of flags this codebase chooses to pass. Whether the underlying binaries expose tool/MCP flags at all (and which ones) is a question about the external tools, not about `reasons`.

## What the repo observations *do* show

The code pins the exact argv for each subprocess call:

- `reasons/llm.py:50-51` defines `MODEL_COMMANDS`:
  ```python
  "claude": ["claude", "-p", "--output-format", "json"],
  "gemini": ["gemini", "--skip-trust", "-o", "json", "-p", ""],
  ```
- `reasons/llm.py:183-189` (`resolve_model_cmd`) extends those for submodels, e.g. `["claude", "-p", "--model", submodel, "--output-format", "json"]` and `["gemini", "--skip-trust", "-m", submodel, "-o", "json", "-p", ""]`.
- `reasons/llm.py:275` (`invoke_model`) dispatches to these commands, checks `shutil.which(binary)`, and pipes the prompt via the subprocess.
- `tests/test_llm.py:29-39` asserts these argv lists literally, so the invocation surface is *locked* to exactly these flags.

None of the observed invocations pass `--mcp-config`, `--allowedTools`, `--tools`, or any equivalent. The `find_mcp_flag_or_config_usage` search returns 0 matches — confirming no MCP/tool flags are being handed to the binaries at call sites.

## What the observations *cannot* answer

1. **Whether `claude -p` even accepts tool/MCP flags.** The `-p` (print) mode may have a different flag set than interactive mode. The code only exercises print mode; the repo can't tell you if a `--allowedTools` / `--mcp-config` flag exists there.
2. **Whether `gemini -p` / `-o json` mode accepts tool/MCP flags.** Same issue — the repo pins only `--skip-trust`, `-m`, `-o json`, `-p ""`.
3. **What the `claude mcp add` subcommand (see below) implies about runtime tool exposure.** This is the one indirect signal, but it’s ambiguous.

### The one indirect signal in the repo

`reasons/mcp_server.py:8-9` shows usage comments:
```
claude mcp add reasons -- reasons-mcp
claude mcp add reasons -e REASONS_DB=/path/to/reasons.db -- reasons-mcp
```
This tells us the **`claude` CLI has an `mcp` management subcommand** for registering servers. But that is:
- a **configuration/registration** action (persisted to the CLI's own config), and
- distinct from the non-interactive `claude -p …` path that `reasons/llm.py` uses for inference.

So it proves the CLI is MCP-aware *somewhere*, but says nothing about whether `-p` invocation accepts per-call tool/MCP flags. The instruction is precisely telling you not to over-read this signal.

Separately, `reasons/mcp_client.py:1-15` is an MCP **client bridge written in Python against the `mcp>=1.0` SDK** — it speaks stdio MCP directly and is unrelated to any `claude`/`gemini` tool flags. It reinforces that the codebase has MCP support without using the binaries' MCP surface.

## How to actually answer the question

The instruction prescribes the correct method:

1. Run `claude --help` and `gemini --help` (and `claude -p --help` / `gemini -p --help` if the top-level help hides subcommand flags).
2. Grep each binary's release notes / changelog for terms like `--allowedTools`, `--mcp-config`, `--mcp-server`, `tools`, `MCP`.
3. Only then can you state whether `reasons` could adopt tool/MCP flags for these binaries, and whether `MODEL_COMMANDS` / `resolve_model_cmd` would need to change to add them.

Without step 1–2, any claim like “`reasons` can pass `--mcp-config` to `claude`” is speculation. The repo observation is a **necessary but not sufficient** input: it establishes what flags are *currently* sent, not what flags are *available*.

## Why this matters

If a maintainer wants tool-calling or MCP parity across `claude`, `gemini`, and `api:`/`vertex:` models, the integration point would be `reasons/llm.py` — `MODEL_COMMANDS` and `resolve_model_cmd` are the single choke points. But designing that change requires knowing the target binaries' actual flag contracts. That fact is external, which is why the observation set flags it as an open question rather than a conclusion.

## Topics to Explore

- [function] `reasons/llm.py:resolve_model_cmd` — Single source of truth for the argv sent to `claude`/`gemini`; any tool/MCP flag must be threaded through here (and through `MODEL_COMMANDS` at lines 50-51).
- [file] `reasons/mcp_client.py` — Independent Python MCP client bridge; contrasts a SDK-driven path with a potential binary-flag path.
- [file] `tests/test_llm.py` — Pins the exact argv for both binaries and submodels; will need updating if new flags are added, and currently prevents silent drift.
- [general] `claude-cli-flag-surface` — Run `claude --help`, `claude -p --help`, and check the Anthropic release notes to enumerate tool/MCP flags for print mode.
- [general] `gemini-cli-flag-surface` — Run `gemini --help` and check the Gemini CLI release notes to enumerate tool/MCP flags for `-p`/`-o json` mode.

## Beliefs

- `grep-for-mcp-flags-is-empty` — Searching the repo for `mcp` flag/config usage returns 0 matches, so no MCP/tool flags are currently passed to the `claude` or `gemini` binaries at invocation time.
- `claude-invocation-argv-is-locked` — `resolve_model_cmd("claude")` returns exactly `["claude", "-p", "--output-format", "json"]`, and `tests/test_llm.py` asserts this literal.
- `gemini-invocation-argv-is-locked` — `resolve_model_cmd("gemini")` returns exactly `["gemini", "--skip-trust", "-o", "json", "-p", ""]`, with submodels adding `-m <model>`.
- `mcp-registration-uses-claude-subcommand` — `reasons/mcp_server.py` documents MCP server registration via `claude mcp add`, which is a management subcommand, not a per-invocation tool flag for `claude -p`.
- `mcp-client-bypasses-binaries` — `reasons/mcp_client.py` talks MCP over stdio using the Python `mcp` SDK, independently of the `claude`/`gemini` binaries, so its existence does not imply the binaries expose MCP flags.
