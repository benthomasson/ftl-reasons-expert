---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Function: _format_data_for_prompt in reasons/report_belief.py

# `_format_data_for_prompt`

One-line summary: **serializes a belief's Truth Maintenance System (TMS) data — node detail, justification chain, root premises, and retrieved source evidence — into a flat, markdown-flavored text block that is substituted into `REPORT_BELIEF_PROMPT`'s `{data}` placeholder for LLM report generation.** It is the dict-to-prompt-text adapter for the LLM branch of `report_belief`.

## 1. Purpose

The LLM cannot consume Python dicts. When `report_belief` is called with a `model`, everything the LLM is allowed to cite must arrive as a single text blob. `REPORT_BELIEF_PROMPT` supplies the *instructions* ("Do NOT invent information", "highlight any premises that are OUT or lack source evidence"); this function supplies the *facts*. It is therefore the **sole data channel into the LLM**: anything it fails to serialize is invisible to the generated report.

It is the LLM-path counterpart to `_build_structured_report`, which renders the same inputs into a human-readable report without an LLM.

## 2. Contract

**Preconditions** (none enforced by the type system — everything is duck-typed):
- `node_detail`, each step in `explain_steps`, each premise in `premises_data`, and each chunk must be dict-like (support `.get`).
- Every premise dict **must** contain an `"id"` key (bracket access `pd["id"]`).
- `source_chunks` must be an actual mapping — `None` raises `AttributeError` here, even though `_build_structured_report` explicitly guards `source_chunks is not None`.
- Dict values should be strings or absent — a key present with value `None` leaks the literal string `"None"` into the prompt, because `.get(key, default)` only applies the default when the key is *absent*.

**Postconditions:**
- Returns a deterministic, non-empty string ending in a trailing `"\n"` (the last element appended to `lines` is always `""`).
- No input is mutated.

**Invariants:**
- Fixed section order: belief header → `### Justification Chain` → `### Root Premises (N)`.
- Evidence chunk numbering (`[1]`, `[2]`, …) restarts per premise.
- Pure function: identical inputs → identical output.

## 3. Parameters

| Parameter | Expected shape | Edge-case behavior |
|---|---|---|
| `node_id` | str, the belief node's identifier | Embedded verbatim in backticks; assumed backtick/newline-free |
| `node_detail` | dict with optional `truth_value`, `text`, `source` | Missing `truth_value` → `"UNKNOWN"`; missing `text` → empty (the `Text:` line still prints); falsy `source` suppressed |
| `explain_steps` | list of dicts with optional `node`, `truth_value`, `reason`, `antecedents` (list[str]), `label` | Step `truth_value` defaults to `""` (renders as `` `nid` (): reason ``) — *not* `"UNKNOWN"`; empty `antecedents`/`label` suppressed; **`outlist` is silently dropped** |
| `premises_data` | list of dicts; `id` mandatory, others optional | Missing `"id"` → `KeyError`; `truth_value` defaults to `"UNKNOWN"` |
| `source_chunks` | dict mapping premise id → list of chunk dicts (`filename`, `section`, `text`) | Unknown premise id → `.get(pid, [])` → evidence section silently omitted; a present-but-empty list is indistinguishable from an absent key (the structured path distinguishes these) |

## 4. Return Value

A single `str` (newline-joined, trailing newline, markdown-flavored with `###` headings). There are **no error or sentinel return values** — the function either succeeds or raises. The output is prompt *payload*, not a finished document: headings start at `###` because the final report title/header is added by the caller (`report_belief`) and the prompt explicitly instructs the model not to add a title.

The caller interpolates the result via `REPORT_BELIEF_PROMPT.format(data=data_text)`. This is safe even if the data contains `{`/`}` characters, because `str.format` only processes braces in the *template*, not in substituted values.

## 5. Algorithm

1. **Belief header**: append `Belief: \`node_id\` (status)` and the text; append `Source:` only if truthy. Blank line.
2. **Justification chain**: emit the `###` header, then one bullet per step: `` - `nid` (tv): reason ``, with indented `antecedents:` (bare comma-join, *no* backticks — unlike the structured path) and `label:` lines when truthy. `outlist` is never rendered. Blank line.
3. **Root premises**: header includes the count (`len(premises_data)`), so the LLM can notice "0 premises". Per premise: id + truth value, text, optional `Source file:`; then look up chunks by `pid` and, if non-empty, print `Source evidence:` followed by each chunk as `` [i] filename > section `` plus its text indented two spaces. Blank line after each premise.
4. `"\n".join(lines)` and return.

Example output:

```
Belief: `n12` (IN)
Text: The reactor is within thermal limits
Source: logs/day3.txt

### Justification Chain

- `n12` (IN): derived from sensor thresholds
  antecedents: n3, n7
  label: threshold-check

### Root Premises (1)

Premise: `n3` (IN)
Text: Sensor A reads 340K
Source file: sensors/a.log
Source evidence:
  [1] sensors/a.log > Section 4
  Sensor A recorded 340K at 06:00...
```

**Notable divergences from `_build_structured_report`:**

| Aspect | `_format_data_for_prompt` (LLM) | `_build_structured_report` (structured) |
|---|---|---|
| Step `outlist` | dropped | rendered |
| `source_chunks=None` | `AttributeError` | tolerated via `is not None` guard |
| Empty `explain_steps` | empty section, no message | "No justification chain available." |
| Empty `premises_data` | header shows `(0)` only | "No root premises found." |
| Empty chunk list for a premise | section omitted silently | "*No matching source chunks found.*" |
| Antecedents | bare comma-join | each backtick-wrapped |

The `outlist` drop is likely a bug or at least a fidelity gap: the LLM is told to explain OUT statuses but never sees outlist data.

## 6. Side Effects

**None.** No I/O, no logging, no network calls, no global state, no input mutation. It builds a fresh list of strings. (The LLM call happens downstream in `generate_report` → `invoke_model`, not here.)

## 7. Error Handling

There is no `try`/`except` — the function fails fast, and exceptions propagate to `report_belief`:

- **`KeyError: 'id'`** — a premise dict lacking `"id"` (the only bracket access in the function).
- **`AttributeError`** — any dict-like argument is `None`; most notably `source_chunks=None`.
- **`TypeError`** — `explain_steps` or `premises_data` is `None`/non-iterable, or `antecedents` contains non-strings (`', '.join(ants)`).
- **Silent data-quality issues (no exception)**: explicit `None` values print as `"None"`; a mismatch between `source_chunks` keys and premise ids silently removes all evidence for that premise; multi-line chunk text loses the two-space indent on all but the first line (embedded newlines pass through raw).

## 8. Usage Patterns

There is exactly **one call site**: `report_belief`, on the `if model:` branch. The pipeline is:

`_format_data_for_prompt(...)` → `generate_report(data_text, ...)` → `REPORT_BELIEF_PROMPT.format(data=data_text)` → `invoke_model(...)`.

Caller obligations:
- Pass well-formed dicts as described; ensure `source_chunks` is a real dict keyed by the same ids used in `premises_data`.
- Do not escape or post-process the output — the prompt's "Do NOT invent information" guideline means **serialization completeness is the correctness boundary** for the LLM report.
- Handle LLM/network failures in the caller; this function adds no failure modes of its own beyond the exceptions above.

## 9. Dependencies

**Zero runtime dependencies** — builtins only, no imports (module-level `from datetime import date` is used by siblings, not this function). Coupling is *semantic*, not syntactic:
- **Downstream**: the output shape is coupled to `REPORT_BELIEF_PROMPT`'s `{data}` placeholder and to how the LLM parses the guidelines.
- **Upstream**: input shapes are dictated by whatever produces `explain_steps` / `premises_data` / `source_chunks` (the TMS explain facility and source-chunk retrieval, not in this file). No validation exists at this boundary.

## Assumptions Not Enforced by Types

1. `source_chunks` is a mapping, never `None` (the sibling function tolerates `None`; this one doesn't).
2. Every premise dict has an `"id"` key.
3. Values are strings-or-absent; explicit `None` leaks as text.
4. Antecedent ids are comma-free and unambiguous when bare-joined (no backticks to delimit them).
5. Node/premise ids contain no backticks or newlines.
6. Chunk text is single-line, or ragged indentation is acceptable to the LLM.
7. `truth_value` follows the TMS IN/OUT convention (the prompt's "highlight OUT premises" instruction depends on this).
8. Steps may carry `outlist`, which is intentionally or accidentally ignored.

## Topics to Explore

- [function] `reasons/report_belief.py:report_belief` — The only caller and the branch point between the LLM and structured report paths; shows how this output becomes the prompt's data block.
- [function] `reasons/report_belief.py:_build_structured_report` — The no-LLM twin; a line-by-line comparison reveals what the LLM path omits (`outlist`, fallback messages, `None` tolerance).
- [repo] `tests/test_report_belief.py` — Tests that pin the exact prompt text shape; the best available documentation of the expected input dict schemas.
- [function] `reasons/report_belief.py:generate_report` — The downstream consumer that interpolates this string into `REPORT_BELIEF_PROMPT` and hands it to `invoke_model`.
- [general] `tms-explain-step-schema` — Where `explain_steps` and `premises_data` originate (the truth-maintenance explain facility), to confirm key names like `node`, `reason`, `antecedents`, and `outlist`.

## Beliefs

- `premise-id-key-is-mandatory` — `pd["id"]` is the only bracket-accessed key; a premise dict without `"id"` raises `KeyError` while every other field degrades gracefully via `.get`.
- `format-data-for-prompt-drops-outlist` — Step `outlist` data is rendered by `_build_structured_report` but silently omitted here, so LLM-generated reports cannot reference outlist information.
- `format-data-for-prompt-requires-source-chunks-mapping` — Passing `None` as `source_chunks` raises `AttributeError` here, even though `_build_structured_report` explicitly guards against it.
- `llm-report-path-requires-format-data-for-prompt` — This function is the sole data channel into the LLM prompt; any input field it does not serialize is invisible to the generated report.
- `step-truth-value-defaults-to-empty-string` — Missing step `truth_value` renders as empty parens, while missing node and premise truth values default to `"UNKNOWN"` — an inconsistency between the three defaults.
