---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Determine the data model for `results` and `result` from producer functions, type hints, serializers, or tests.

## Determining the `results` / `result` data model

### Bottom line: there is no unified data model

The observations do **not** reveal a central `Results` / `Result` type. In fact, they argue strongly against one:

- The `locate_results_in_core` scan (`\bresults?\b`) returned **0 matches** across core modules.
- The `locate_result_models` scan (`class .*Result|TypedDict|dataclass|NamedTuple|BaseModel|to_dict|serialize`) also returned **0 matches**.

So there is no `Result` dataclass, `TypedDict`, `NamedTuple`, or Pydantic `BaseModel` in the codebase. The "producer" search (`producer|produce`) returned 24 hits, but nearly all are prose in docstrings/prompts (e.g., `reasons/derive.py` prompt text at line 88 of `import_agent.py`, `reasons/ask.py:295`, `reasons/repair.py:261`) or test names (e.g., `tests/test_derive.py:442, 510`, `tests/test_pg_dispatch.py:167`). None of these are producers returning a typed `result`.

**Consequence:** any understanding of "the data model for `results`/`result`" must be reconstructed from the *actual return types* of individual functions the reads expose.

### Result shapes that are actually visible

From the source files that were read, result shapes are ad-hoc, per-function types:

| Producer | Location | Return shape |
|---|---|---|
| `Network.retract()` | `reasons/network.py` | `list[str]` — "list of all node IDs whose truth value changed" |
| `Network.assert_node()` | `reasons/network.py` | `list[str]` — same contract |
| `Network.verify_dependents()` | `reasons/network.py` | `list[str]` — error strings |
| `get_cost_summary()` | `reasons/llm.py` | `-> dict` with keys `calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`, `by_model` (see `_cost_tracker` initialization) |
| `build_prompt()` | `reasons/derive.py` (tested in `tests/test_derive.py:73`) | tuple `(prompt: str, stats: dict)` |
| `parse_proposals()` | `reasons/derive.py` (tested at `tests/test_derive.py:167`) | `list[dict]` with keys `kind`, `id`, `antecedents`, `unless`, `label` |
| `extract_tool_call()` | `reasons/ask.py` | `dict \| None` |
| `_parse_cli_json()` | `reasons/llm.py` | `str` — extracts response text from CLI JSON |

The tests are the best contract documentation here. For example, `tests/test_derive.py:167-187` (`test_parse_proposals_derive`) asserts `p["kind"]`, `p["id"]`, `p["antecedents"]`, `p["unless"]`, `p["label"]` — which is the closest thing to a declared schema in the whole observation set, and it's expressed only in assertions, not in a type.

### `result` as a wire-format key, not a Python model

`reasons/llm.py:_parse_cli_json()` contains `text = data.get("result", output)`. Here `"result"` is a **JSON field name** emitted by the Claude CLI (`--output-format json`), used to pull response text out of the CLI's envelope. It is analogous to Gemini's `data.get("response", output)` handled just above it. This is a serialization boundary, not a Python data model, and it is the only place where the literal token `result` appears as a named key in the exposed reads.

### What would confirm/deny this

The observation set is incomplete for a definitive model. It only reads 200 lines from `derive.py`, `ask.py`, `llm.py`, `network.py`, and `test_derive.py`, and does not include `reasons/__init__.py`, `reasons/api.py` producer bodies, or the full `derive.py` `parse_proposals`/`validate_proposals`/`apply_proposals` implementations. To fully pin down a "results data model," we'd need to grep for `return` statements in `api.py`, `cli.py`, and the remaining ~500 lines of `derive.py`, plus any TypedDicts that may be declared in `reasons/__init__.py`.

## Topics to Explore

- [function] `reasons/derive.py:parse_proposals` — Confirm the exact dict schema (keys/types) returned by the proposal producer; this is the richest observed result shape.
- [function] `reasons/derive.py:validate_proposals` — Check what shape validation expects and whether it returns a modified list vs errors, which would reveal a de-facto result contract.
- [file] `reasons/api.py` — Source of the top-level public producer functions used by CLI and tests; likely where a `results` contract would live if one exists.
- [file] `reasons/__init__.py` — Not in the observation set; may declare `Node`, `Justification`, `Nogood` and possibly result-related type aliases.
- [general] `test-contracts-as-schema` — The `tests/test_derive.py` assertions (lines 167-187) are the only in-repo evidence of a proposal schema; survey other tests for similar dict-shape assertions.

## Beliefs

- `no-central-results-model` — Core modules contain no `class *Result`, `TypedDict`, `dataclass`, `NamedTuple`, or `BaseModel` for results; both discovery scans returned zero matches.
- `retract-returns-changed-node-ids` — `Network.retract()` returns `list[str]` of node IDs whose truth value changed, propagating through the dependents index.
- `cost-summary-returns-dict` — `get_cost_summary()` returns a `dict` with keys `calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`, and `by_model`.
- `parse-proposals-returns-dict-list` — `parse_proposals()` returns a list of dicts with keys `kind`, `id`, `antecedents`, `unless`, and `label`, as asserted in `tests/test_derive.py:167-187`.
- `cli-result-is-wire-format` — The token `"result"` in `reasons/llm.py:_parse_cli_json` is a JSON field from Claude CLI output, not a Python data model.
