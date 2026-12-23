---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Whether to adopt `--help`/`--version` probing, structured output, or a drift-warning as the project-wide pattern for CLI fragility (currently there is *no* version checking anywhere in the searched scope).

# CLI Fragility Patterns: Which One (If Any) This Codebase Needs

## Recommendation up front

| Candidate pattern | Verdict | One-line reason |
|---|---|---|
| `--help`/`--version` probing | **Reject as a project-wide pattern** | Zero subprocess call sites exist — there is nothing to probe |
| Structured output (`--json`) | **Adopt, narrowly — on the *producer* side** | `reasons/api.py` already returns dicts; `--json` is a pass-through, and the tool's primary non-human consumers are LLM agents |
| Drift-warning | **Defer, with one cheap exception in `McpBridge`** | Nothing in-core version-pins an external tool; the MCP handshake already returns version info the bridge throws away |

The question's premise — "no version checking anywhere" — is accurate, but the *reason* matters: version-checking patterns solve a problem this codebase structurally doesn't have. The fragility risk runs in the **opposite direction** from what these three patterns assume.

## Why the premise is mostly moot: nothing here consumes external CLIs

The grep for `subprocess\.|os\.system|shutil\.which|Popen|check_output` returned **zero matches**. Probing and drift-warnings are *consumer-side* defenses — they protect code that shells out to a CLI and parses its text output. There is no such code, so there's no attach point for the pattern.

This is structural, not an oversight:

- `pyproject.toml:11` declares `dependencies = []` — the core package has **zero runtime dependencies**. Heavyweight integrations (`mcp`, `llm`, `pg`, `cluster`) are all optional extras (`pyproject.toml:13–23`). There is no third-party toolchain whose versions could drift against the core.
- The one external-process boundary in the codebase is `McpBridge` in `reasons/mcp_client.py`, and it's mediated by the MCP SDK. `_session_lifecycle` (mcp_client.py:62–91) spawns the server via `StdioServerParameters(command=parts[0], args=parts[1:])` (lines 63–66) and immediately runs a **structured handshake**: `session.initialize()` (line 72) plus `session.list_tools()` capturing `name`, `description`, and `inputSchema` (lines 76–84). That handshake *is* the protocol-level replacement for `--version` and `--help` probing — versioned protocol negotiation and machine-readable capability discovery, for free. Re-implementing either at the text level would be strictly worse.
- The codebase already has its own answer to environment fragility: the `try/except ImportError` guard with `_require_mcp()` (mcp_client.py:12–25) — capability-checked at import, explicit error at use. That's the existing pattern; probing would duplicate it badly.

## Where structured output actually earns its place: the producer side

`reasons` is the *consumed* tool. Its consumers are humans and LLM agents — and agents are a first-class design constraint: CLAUDE.md records that the tool was renamed `rms` → `reasons` because the shorter name cost **5pp in an LLM ablation**. The project already ships an agent channel (`reasons-mcp = "reasons.mcp_server:main"`, pyproject.toml:27), but CLAUDE.md documents direct `uv run reasons ...` usage too, so both channels are live.

The agent-facing fragility surface is the human-formatted `print()` output. The CLI's own docstring (reasons/cli.py:2–3) says it: *"Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output."* Every handler shown confirms it — `cmd_add` (line 41) calls `api.add_node(...)`, gets a dict, prints one formatted line. So:

1. **Structured data already exists one layer down.** A `--json` flag is `json.dumps(result)` per command, not a redesign. The zero matches for `--json` confirm no such mode exists today.
2. **The error contract is already machine-checkable**: handlers catch domain exceptions, print to stderr, `sys.exit(1)` (`cmd_init` at lines 28–31, `cmd_add` at 65–67, `cmd_add_justification` at 87–89). `--json` on success paths would complete the machine contract.
3. **There's back-compat precedent**: `reasons_lib/cli.py` is a deliberate 3-line shim re-exporting `reasons.cli` — the team already treats interfaces as contracts. Extending that discipline to CLI *output* is consistent.

## The one drift-guard worth adding

Nothing version-pins an external tool, so the zero matches for `drift|fragil|brittle` are expected. (Ironically, drift detection is an accepted *domain* concept here — `check_stale.py` and `merkle.py` implement exactly that for belief data — it just hasn't been applied to interfaces.)

The exception is `McpBridge`, where a guard is nearly free:

- `session.initialize()` (mcp_client.py:72) returns a result the bridge only partially inspects — it keeps `instructions` (lines 73–74) and **discards the server identity/version** the initialize result carries. Capturing it would cost two lines and would catch the real drift scenario here: spawning a stale `reasons-mcp` resolved from PATH (the command comes from `shlex.split(self.command)` at line 63, with no `shutil.which` resolution anywhere — zero grep matches) when a different version is installed in the venv.
- `_call_tool_async` (lines 105–113) silently degrades non-text content via `str(content)` (line 112). A warning on unexpected content types is the same philosophy applied to output parsing.

Both are local hardenings of `McpBridge` — not a project-wide pattern.

## One contradiction the observations can't resolve

reasons/cli.py:12 imports `from importlib.metadata import version as _pkg_version` (presumably to read the `ftl-reasons` distribution name from pyproject.toml:5–6) — yet the grep found **no `--version` anywhere**. Note that `--help` returning zero matches is expected (argparse injects it), but a `--version` action would require the literal string in source. So either the CLI exposes its version under a different spelling (`-V`, a `version` subcommand) in the ~4,348 unseen lines of the 4,468-line file, or the import is dead code. This matters: "no version checking exists" is the premise of the whole question, and it may be subtly false — the project may already *expose* its own version while lacking only probing of others.

## What's missing before this is settled

- **reasons/cli.py lines 120–4468.** Parser construction and `main()` live in the unseen 97% — that's where any version action or output-mode flag would be defined.
- **reasons/api.py.** The "returns dicts" claim rests on the docstring; the return shape of every command is the precondition for the `--json` recommendation.
- **reasons/mcp_server.py.** If it wraps `api` directly, agents on the MCP path already get structured results, lowering `--json`'s urgency.
- **ask.py.** Referenced in mcp_client.py's docstring (line 3) as the dispatcher over `McpBridge.call_tool`, but never read. `call_tool` returns a newline-joined string (lines 105–113); if `ask.py` parses that text, *that* is the genuine text-parsing fragility site — and the answer to this question changes.
- **Grep scope.** "Searched scope" is unspecified; confirm `mcp_server.py` and any scripts were included before concluding "no version checking anywhere."

**Forward-looking rule if a subprocess consumer is ever added:** default to `--json` plus a pinned version check, never help-scraping — and prefer an MCP adapter, since the structured handshake already exists here.

---

## Topics to Explore

- [file] `reasons/cli.py` — The unseen lines 120–4468: parser construction, `main()`, and whether the `_pkg_version` import at line 12 backs a `-V`/`version` flag or is dead code
- [file] `reasons/api.py` — Verify every command returns a plain dict; this determines whether `--json` is a per-command one-liner or a redesign
- [function] `reasons/mcp_client.py:_call_tool_async` — The only output-parsing code in the repo; assess the silent `str(content)` fallback (line 112) and whether tool-schema drift should warn at call time
- [file] `ask.py` — Referenced at mcp_client.py:3 as the consumer of `McpBridge.call_tool`'s joined-string output; if it parses that text, it's the real fragility surface
- [file] `reasons/mcp_server.py` — The producer side of the MCP path; if it wraps `api` directly, agents already get structured results independent of CLI formatting

## Beliefs

- `searched-scope-has-no-subprocess-callsites` — No file in the searched scope matches `subprocess`, `os.system`, `shutil.which`, `Popen`, or `check_output`, so no code invokes or parses external CLI text output.
- `core-declares-zero-runtime-dependencies` — pyproject.toml:11 sets `dependencies = []`, so the core CLI has no third-party toolchain to version-pin or drift against; heavy integrations are optional extras only.
- `cli-commands-format-api-dicts` — Every `cmd_*` handler in reasons/cli.py calls a `reasons.api` function that returns a dict and only formats it for the terminal, so a `--json` output mode is a pass-through, not a redesign.
- `mcp-bridge-implements-structured-handshake` — McpBridge replaces `--version`/`--help` probing with the MCP protocol: an initialize handshake (mcp_client.py:72) plus `list_tools` schema capture (lines 76–84) at connect time.
- `cli-imports-version-metadata-despite-no-version-flag` — reasons/cli.py:12 imports `importlib.metadata.version` although no `--version` string occurs in the searched scope, so the version is either exposed under a different spelling in the unseen ~97% of the file or the import is unused.
