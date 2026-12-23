---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# File: tests/test_ask.py

# `tests/test_ask.py`

## 1. Purpose

This is the test suite for `reasons/ask.py` — the natural-language query interface of the "reasons" belief-network system. The `ask` feature combines three concerns that these tests pin down:

1. **FTS5 search** over the belief DB (a truth-maintenance system with `[IN]`/`[OUT]` belief statuses),
2. **an agentic LLM loop** in which the model (the `claude` CLI, invoked as a subprocess) can call exactly one tool — `search_beliefs` — before answering, and
3. **optional search over an external "sources" DB** of chunked documents, appended to prompts or answered in a separate "dual" pass.

The suite's most important job is pinning **degradation behavior**: what `ask()` returns when the LLM times out, crashes, returns a tool call when none are allowed, or isn't installed at all. It is white-box — it tests private helpers (`_invoke_claude`, `_strip_belief_metadata`, `_search_source_chunks`) and inspects prompts via mocks — and it also covers the CLI surface (`reasons ask --no-synth`).

## 2. Key Components

### Test harness

- **`db_path` fixture** — path to a throwaway SQLite DB under `tmp_path`; every test starts from an empty network.
- **`run_cli(*args, db_path=None)`** — in-process CLI runner. It patches `sys.argv` to `["reasons", "--db", <path>, *args]`, patches `sys.stdout`/`sys.stderr` with `StringIO`, calls `reasons.cli.main()` directly, catches `SystemExit`, and returns `(stdout, stderr, exit_code)`. No subprocess is spawned, so the tests are fast; but any non-`SystemExit` exception escapes the `try` and fails the test (intentional).

### Test classes, grouped by what they contract

- **`TestExtractToolCall`** — `extract_tool_call(text) -> dict | None`. Scans text line-by-line; returns the *first* valid JSON object containing a `"tool"` key (`test_first_tool_call_wins`); skips malformed JSON lines (`test_malformed_json_skipped`); returns `None` for plain text, tool-less JSON, and empty input.
- **`TestBuildAskPrompt` / `TestBuildSimplePrompt`** — prompt-shape contracts. `build_ask_prompt(question, context, tool_history=...)` must contain the question, the context, the `search_beliefs` tool definition and a literal `'"tool"'`; the "Additional search results" section appears *only* when `tool_history` is non-empty. `build_final_prompt` must **exclude** the tool definition. `build_simple_prompt` excludes it too; `natural=True` swaps the "Cite belief IDs in [brackets]" instruction for "plain natural language".
- **`TestAskNoSynth` / `TestCmdAskNoSynth`** — `ask(..., no_synth=True)` bypasses the LLM entirely. Compact output is `[IN] <id> — <text>` lines (note the em-dash assertion in `test_no_synth_defaults_to_compact`); `format="markdown"` changes rendering; empty search yields "No results". `TestCmdAskNoSynth` repeats this through the CLI flags `--no-synth` and `--format markdown`.
- **`TestInvokeClaude`** — `_invoke_claude` raises `FileNotFoundError` matching "claude" when `shutil.which` (patched at `reasons.llm.shutil.which`) returns `None`. This documents that the Claude binary must be on PATH and that `llm.py` locates it via `shutil.which`.
- **`TestAskNoBeliefs`** — the degradation matrix for empty/unmatched networks: LLM refusal text passes through verbatim; `TimeoutExpired`/`RuntimeError` with zero beliefs → exactly `NO_BELIEFS_MSG`; with beliefs found (even ones discovered *via a tool call*) → the raw belief listing. `test_retry_no_results_preserves_initial_beliefs` pins that initial FTS results survive even when a tool-call search returns nothing — the fallback is the union of all gathered results.
- **`TestAskWithMockedLLM`** — the agentic loop, using stateful script mocks (`calls = [0]` closure counters). Pins: direct answer = 1 call; tool-call-then-answer = 2 calls; **the loop tolerates at most 3 tool-call responses, then makes a 4th tool-free final-synthesis call** (`test_final_tool_call_triggers_extra_synthesis` and `test_extra_synthesis_timeout_returns_beliefs` both assert `calls[0] == 4`). Timeout/error mid-loop → raw search results; unknown tool names don't crash the loop.
- **`TestAskSourcesPreserved`** — asserts *inside* the mock that "Source Documents" content survives a tool iteration (sources are re-included in every subsequent prompt) and that `natural=True` keeps `**Status:**`/`**Source:**` out of the prompt.
- **`TestStripBeliefMetadata`** — `_strip_belief_metadata` removes rendered-belief chrome: `### ` headers, `**Status:**`, `**Source:**`, `**Depends on:**`, `**Justification:**`, `**Supported by:**`, `**Supports:**`, `**Depended on by:**`, the whole `**Related nodes:**` block (including its bullets), and `---` separators; collapses blank-line runs; identity for `None` and `""`; plain text passes through unchanged.
- **`TestSearchSourceChunks`** — `_search_source_chunks(query, db, top_k=...)` against a real FTS5 index built by the `sources_db` fixture (schema `chunks(id, text, cluster, filename, section)` plus an external-content virtual table). Output format: `### [N]` numbered entries with filename, and a `> section` blockquote only when `section` is non-NULL. Query hygiene: single-char words and stop words are filtered; no matches or a **nonexistent DB path → `""`, never an exception**.
- **`TestAskNatural`** — `natural=True` strips metadata and the cite instruction in both simple and full modes.
- **`TestAskWithSources`** — `sources_db` injects a "Source Documents" section into the prompt; sources-only answering works when the belief network is empty; no matches anywhere → `NO_BELIEFS_MSG`.
- **`TestAskDual`** — `dual=True` performs exactly 3 LLM calls (TMS/beliefs leg, FTS/sources leg, merged answer); without `sources_db` it raises `ValueError("--dual requires --full-sources")`; it propagates `natural` into each leg.

### Constant

`NO_BELIEFS_MSG` — imported sentinel for the "nothing found" answer. Tests assert both **equality** against it (empty paths: `test_timeout_on_empty_returns_no_beliefs_message`, `test_simple_no_results`) and **inequality** (`!= NO_BELIEFS_MSG` on fallback paths), which makes it a precise discriminator between "no beliefs at all" and "beliefs found, synthesis failed".

## 3. Patterns

- **In-process CLI harness** (`run_cli`) instead of `subprocess.run` — patches argv/stdout/stderr, calls `main()`, and converts `SystemExit.code` to a return value.
- **Patch-where-used mocking**: `patch("reasons.ask.invoke_model", ...)` replaces the name bound in `ask.py`'s namespace; `patch("reasons.llm.shutil.which", ...)` reaches through `llm.py`'s module globals. Consequence: renaming/re-importing these symbols in `reasons/ask.py` or `reasons/llm.py` breaks tests even if runtime behavior is unchanged.
- **Stateful script mocks**: `calls = [0]` (a mutable single-element list) closures return different responses per invocation, simulating a multi-turn agent. The mock signature `def mock_invoke(prompt, model="claude", timeout=300)` doubles as living documentation of `invoke_model`'s call signature.
- **Self-verifying mocks**: `TestAskSourcesPreserved.test_sources_survive_tool_call` and `TestAskDual.test_dual_propagates_natural` assert on the `prompt` argument *inside* the mock with descriptive messages ("Source documents lost after tool call") — inspecting intermediate state that never appears in the return value.
- **Real SQLite/FTS5 fixtures**: the `sources_db` fixtures build genuine FTS5 external-content indexes (`CREATE VIRTUAL TABLE chunks_fts USING fts5(text, content=chunks, content_rowid=id)` followed by the `'rebuild'` command), so FTS5 query semantics are integration-tested rather than mocked.
- **Duplicated fixtures**: four classes each define their own near-identical `sources_db` fixture — a consolidation candidate for `tests/conftest.py`.
- **Exception objects as error payloads**: `subprocess.TimeoutExpired("claude", 300)` is constructed by hand and injected via `side_effect`, revealing that production runs the `claude` CLI with a 300-second default timeout.

## 4. Dependencies

**Imports of this file:**
- `reasons.ask` — the module under test (`ask`, `build_ask_prompt`, `build_final_prompt`, `build_simple_prompt`, `extract_tool_call`, `_invoke_claude`, `_strip_belief_metadata`, `_search_source_chunks`, `NO_BELIEFS_MSG`).
- `reasons.cli.main` — the CLI entry point driven by `run_cli`.
- `pytest`, `sqlite3` (FTS5 fixture construction), `subprocess` (only for `TimeoutExpired`), plus `sys`/`io`/`unittest.mock` for the harness.

**Implicit dependencies:**
- `reasons.llm` — the patch target for `shutil.which`; the module that supplies `invoke_model` (which `reasons.ask` re-binds).
- SQLite compiled with FTS5 — required by the fixtures and, presumably, by `ask`'s belief search.
- The CLI command surface: `reasons --db <path> init | add | ask`, with `ask` flags `--no-synth`, `--format`, `--full-sources`, `--dual`, `--natural` (the last two inferred from the `ValueError` message and `ask()`'s keyword arguments).

**Imported by:** nothing — this is a leaf test module discovered by pytest. It sits alongside `tests/conftest.py` but is fully self-contained.

## 5. Flow

The canonical full-mode test lifecycle:

1. `run_cli("init", db_path=...)` creates an empty belief network; `run_cli("add", <id>, <text>, ...)` inserts beliefs.
2. `patch("reasons.ask.invoke_model", ...)` replaces the LLM.
3. `ask(question, db_path=..., ...)` executes the pipeline under test:
   - FTS5 search over the belief DB for the question;
   - **full mode**: `build_ask_prompt` (with tool definition) → `invoke_model` → `extract_tool_call` → if `search_beliefs`, run the search, append to `tool_history`, rebuild the prompt (now containing "Additional search results"), loop (≤ 3 tool responses) → `build_final_prompt` (no tool definition) → final `invoke_model`;
   - **simple mode**: one `build_simple_prompt` call, a single LLM invocation;
   - **dual mode**: three invocations — beliefs leg, sources leg, merge;
   - **no_synth**: LLM skipped; formatted search results returned directly.
4. Assertions target the returned string, the mock's call count, and — via `mock_llm.call_args[0][0]` — the exact prompt text sent to the model.

The implied `ask()` signature is roughly `ask(question, db_path=None, no_synth=False, format=None, simple=False, natural=False, sources_db=None, dual=False)`, called from `cli.py` with the flag names above.

## 6. Invariants

- **Tool-loop cap**: at most 3 `search_beliefs` iterations; a 4th LLM call performs tool-free final synthesis. Pinned by two separate `calls[0] == 4` assertions.
- **No tool leakage in output**: user-visible results must never contain `search_beliefs` or a raw tool-call JSON — asserted even on the timeout/error fallback paths (`test_extra_synthesis_timeout_returns_beliefs`, `test_extra_synthesis_tool_call_returns_beliefs`).
- **Degradation ordering**: LLM failure *with* beliefs found → raw belief listing; LLM failure *without* beliefs → `NO_BELIEFS_MSG`; LLM refusal text → passed through verbatim. The fallback context is the union of initial results and tool-discovered results.
- **Prompt hygiene under `natural=True`**: no `**Status:**`, no `### ` headers, no "Cite belief IDs" instruction, "plain natural language" instruction present — enforced in simple mode, full mode, and the dual TMS leg.
- **Source persistence**: "Source Documents" content is re-included in every prompt after a tool call.
- **`extract_tool_call` determinism**: first valid `{"tool": ...}` wins; malformed lines and tool-less JSON are ignored.
- **`_strip_belief_metadata` identity cases**: `None → None`, `"" → ""`, plain text unchanged, blank-line runs collapsed.
- **`dual` requires `sources_db`** — a hard `ValueError`, not a soft fallback.
- **FTS query hygiene**: single-character words and stop words are filtered before hitting FTS5; `top_k` bounds result count.

## 7. Error Handling

- `run_cli` catches **only** `SystemExit`; any other exception from `main()` propagates and errors the test — real CLI crashes are meant to surface.
- `subprocess.TimeoutExpired` and `RuntimeError` from `invoke_model` are **swallowed inside `ask()`** and converted into fallback strings (raw beliefs or `NO_BELIEFS_MSG`). No test expects these to raise.
- `_invoke_claude` raising `FileNotFoundError` when the `claude` binary is missing is the one error these tests expect to propagate.
- `ask(dual=True)` without `sources_db` raises `ValueError` with the CLI-flag-flavored message `"--dual requires --full-sources"` — evidence that `ask()` is invoked by `cli.py` with those exact flag names.
- `_search_source_chunks` treats a nonexistent/unreadable DB as "no results" (`""`) rather than raising, so a bad `--full-sources` path degrades silently.
- Note the subtle sentinel diversity: the no-synth path prints "No results", the exhausted-loop fallback may print "No matching beliefs" (`test_unknown_tool_continues_loop`), while the exact-equality sentinel is `NO_BELIEFS_MSG` — worth confirming in `reasons/ask.py` whether these are the same message or three distinct ones.

## Topics to Explore

- [file] `reasons/ask.py` — The module under test; verify the 3-tool-call loop bound, the fallback union logic, and the `NO_BELIEFS_MSG` wording against what these tests pin.
- [file] `reasons/llm.py` — Home of `invoke_model` and the Claude subprocess wrapper; explains the `(prompt, model="claude", timeout=300)` signature and the `shutil.which` PATH check these tests patch.
- [file] `reasons/cli.py` — Maps CLI flags (`--no-synth`, `--format`, `--full-sources`, `--dual`, `--natural`) onto `ask()`'s parameters; explains the argv shape `run_cli` constructs.
- [file] `tests/test_ask_mcp.py` — The MCP-transport variant of these same ask semantics; compare which invariants (loop cap, fallbacks, source persistence) are shared across transports.
- [general] `tms-in-out-semantics` — The `[IN]`/`[OUT]` statuses in compact output come from truth-maintenance propagation and retraction; see `reasons/network.py` and `reasons/derive.py` for the engine behind them.

## Beliefs

- `ask-degrades-to-raw-beliefs-on-llm-failure` — When `invoke_model` times out or raises after beliefs were found (initially or via tool calls), `ask()` returns the raw belief search results; `NO_BELIEFS_MSG` is returned only when no beliefs match at all.
- `ask-tool-loop-capped-at-four-llm-calls` — Full-mode `ask()` makes at most four LLM calls: up to three that may return `search_beliefs` tool calls, plus one tool-free final synthesis built by `build_final_prompt`.
- `dual-requires-full-sources` — `ask(dual=True)` without `sources_db` raises `ValueError("--dual requires --full-sources")` rather than falling back to single-leg answering.
- `natural-mode-strips-metadata-and-citation-instruction` — `natural=True` removes Status/Source/justification headers from prompts via `_strip_belief_metadata` and replaces the "[brackets]" citation instruction with a plain-natural-language instruction, in simple, full, and dual modes.
- `search-source-chunks-swallows-db-errors` — `_search_source_chunks` returns an empty string for a nonexistent or unreadable sources DB and for queries reduced to stop words, instead of raising.
