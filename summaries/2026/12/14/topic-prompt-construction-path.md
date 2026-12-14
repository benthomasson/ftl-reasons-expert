---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Locate where the model prompt is assembled and where failure-mode/basis choices are currently enumerated.

There is no single central prompt-assembly module. Each feature builds its own prompt string and passes it to `reasons/llm.py:invoke_model` for CLI/API transport.

## Prompt assembly points

- **Belief-network Q&A** — `reasons/ask.py`
  - Prompt templates: `ASK_PROMPT` (`reasons/ask.py:21`), `FINAL_ASK_PROMPT` (`reasons/ask.py:56`), `SIMPLE_ASK_PROMPT` (`reasons/ask.py:80`), `FTS_RAG_PROMPT` (`reasons/ask.py:268`), `MERGE_PROMPT` (`reasons/ask.py:294`).
  - Builders:
    - `build_simple_prompt()` at `reasons/ask.py:102`, formats `SIMPLE_ASK_PROMPT` at line 104.
    - `build_ask_prompt()` at `reasons/ask.py:130`, formats `ASK_PROMPT` at line 146 and injects tool history/citation/MCP sections.
    - `build_final_prompt()` at `reasons/ask.py:156`, formats `FINAL_ASK_PROMPT` at line 168.
  - Call sites: `reasons/ask.py:450`, `496`, `498`, `552`; FTS RAG prompt at `327`; merge prompt at `333`.
- **Derivation** — `reasons/derive.py`
  - Template: `DERIVE_PROMPT` at `reasons/derive.py:21`.
  - Assembly: `build_prompt()` at `reasons/derive.py:438`, selects template at line 539, formats at line 541.
- **Contradiction detection** — `reasons/contradictions.py`
  - Template: `CONTRADICTION_PROMPT` at `reasons/contradictions.py:15`.
  - Formatting at `reasons/contradictions.py:168` and `244`.
- **Proposal updates** — `reasons/propose_update.py`
  - Template: `PROPOSE_UPDATE_PROMPT` at `reasons/propose_update.py:30`.
  - Assembly: `PROPOSE_UPDATE_PROMPT.format(beliefs=beliefs_text)` at `reasons/propose_update.py:320`.
- **Defeat failure-mode classification** — `reasons/review.py`
  - Inline prompt text around `reasons/review.py:71` and `96-100`.
- **Transport only** — `reasons/llm.py`
  - `invoke_model()` at `reasons/llm.py:275` receives already-built prompt text and dispatches to CLI/API providers. It does not assemble feature prompts.

## Where failure-mode/basis choices are enumerated

The main proposal taxonomy lives in `reasons/propose_update.py`:

- `FAILURE_MODES = {` starts at `reasons/propose_update.py:15`.
- The prompt instructs the model to choose a `failure_mode` at line 43 and a `basis` at line 51, then says to use the taxonomies exactly at line 85.
- Example output uses `"failure_mode": "smuggled-premise"` and `"basis": "prior-knowledge"` at lines 70-71.
- Post-processing validates choices:
  - `failure_mode` must be in `FAILURE_MODES`; otherwise set to `""` at `reasons/propose_update.py:187-189`.
  - `basis` must be in `BASES`; otherwise default to `"prior-knowledge"` at `reasons/propose_update.py:190-192`.
- Human-readable proposal rendering includes failure mode and basis at `reasons/propose_update.py:222-223`.

The MCP server exposes `failure_mode` and `basis` as tool arguments, but does not appear to enumerate the full taxonomy there:

- `reasons/mcp_server.py:318-439` defines proposal/retract tools with `failure_mode` and `basis` parameters.
- `basis` defaults to `"prior-knowledge"` in multiple signatures, e.g. `reasons/mcp_server.py:319`, `348`, `383`, `421`.
- Documentation gives example failure modes like `"outdated"` and `"incorrect"` at `reasons/mcp_server.py:328`.

There is also a separate failure-mode prompt for defeat verdicts in `reasons/review.py`:

- Prompt text says to use exactly one logical failure mode around `reasons/review.py:71` and `100`.
- The function returns one of `DEFEAT_REASON_TYPES` at `reasons/review.py:118`.

What is missing from the observations: the full contents of `FAILURE_MODES`, `BASES`, and `DEFEAT_REASON_TYPES` are not shown. So the exact complete choice lists cannot be enumerated from the provided snippets. Also, the `PROPOSE_UPDATE_PROMPT` appears to describe the taxonomy in prompt text while validation uses constants, so keeping the prompt list and constants in sync is a likely maintenance risk.

## Topics to Explore

- [file] `reasons/propose_update.py` — Inspect the full `FAILURE_MODES` and `BASES` definitions and confirm whether the prompt taxonomy is hard-coded or generated from them.
- [file] `reasons/review.py` — Locate `DEFEAT_REASON_TYPES` and compare the defeat failure-mode taxonomy with the proposal failure-mode taxonomy.
- [function] `reasons/ask.py:build_ask_prompt` — See how the main belief-network answer prompt injects tools, MCP instructions, citations, and tool history.
- [function] `reasons/derive.py:build_prompt` — Examine how derivation prompt inputs such as domain/topic/budget/sample/cluster data are assembled.
- [general] `prompt-template-inventory` — Catalog all prompt constants and inline prompts to identify duplicated taxonomies or drift between prompt text and validation constants.

## Beliefs

- `prompt-assembly-is-distributed-per-command` — Each command/feature module defines or formats its own prompt rather than using a central prompt builder.
- `propose-update-enumerates-failure-modes-and-bases` — `reasons/propose_update.py` uses `FAILURE_MODES` and `BASES` to validate proposal taxonomy fields.
- `llm-invoke-does-not-assemble-prompts` — `reasons/llm.py:invoke_model` only transports already-built prompts to CLI/API providers.
- `mcp-proposal-tools-default-basis-to-prior-knowledge` — The MCP proposal/retract tool signatures default `basis` to `"prior-knowledge"`.
- `review-module-has-separate-defeat-failure-mode-prompt` — `reasons/review.py` contains a separate inline prompt for classifying defeat verdict failure modes via `DEFEAT_REASON_TYPES`.
