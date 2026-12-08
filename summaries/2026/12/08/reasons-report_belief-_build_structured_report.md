---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: _build_structured_report in reasons/report_belief.py

## `_build_structured_report`

### Purpose

Builds a **deterministic, LLM-free markdown report** for a single belief in the Truth Maintenance System. It is the default (fallback) rendering path used by `report_belief` whenever the caller does **not** supply an LLM model. The report explains the belief's current status, the justification chain that derived it, and each root premise with its supporting source evidence.

The function exists so that a useful report can be produced even when no LLM is available/configured and so that the LLM path can be tested against a stable, non-hallucinating baseline.

### Contract

- **Preconditions (implicit, not type-checked):**
  - `node_detail` is a `dict`.
  - `explain_steps` is a `list[dict]` (may be empty/`None` — falsy is handled).
  - `premises_data` is a `list[dict]`; each dict contains a `"id"` key.
  - `source_chunks` is a `dict[pid -> list[dict]]`. **Despite the `elif source_chunks is not None and ...` guard, `None` is *not* actually accepted** — the earlier `source_chunks.get(pid, [])` would raise `AttributeError` (see Error Handling).
- **Postconditions:** Returns one `str` — markdown lines joined by `\n`. Sections appear in a fixed order: title → generated/status banner → `## Belief` → `## Justification Chain` → `## Root Premises (N)`. Each root premise is a `###` subsection that may include `Source Evidence` in `<details>` blocks.
- **Invariants:**
  - Does not mutate any argument (only `.get` reads and iteration).
  - Section headers always present, even with empty data (`Root Premises (0)`, `No justification chain available.`, `No root premises found.`).
  - `[+]` marker means `truth_value == "IN"`; **everything else** (including `"UNKNOWN"`, `"OUT"`, `None`, missing key) becomes `[-]`.

### Parameters

| Name | Expected type | Usage / edge cases |
|---|---|---|
| `node_id` | `str` | Interpolated into the `# Belief Report: \`...\`` title. Any object with `str()`/`__format__` works. |
| `node_detail` | `dict` | Reads `truth_value` (default `"UNKNOWN"`), `text` (default `""`), and `source` (rendered only when truthy). Must be a dict (`.get`). |
| `explain_steps` | `list[dict]` / falsy | Iterated; per step reads `node`, `truth_value`, `reason`, `antecedents` (list), `label`, `outlist` (list). Empty/`None` triggers the "No justification chain available." branch. |
| `premises_data` | `list[dict]` | `len()` is called on it and each element is expected to be a dict with a hard `"id"` key. `text`, `truth_value`, `source` are optional. |
| `source_chunks` | `dict[pid, list[dict]]` | Lookup via `.get(pid, [])`. Each chunk optionally provides `filename`, `section`, and `text`. |

Non-string values in the dicts (e.g., `text` being an int) will survive `.get` but blow up on the final `"\n".join(lines)` or on `header += ...` (see below).

### Return Value

A single `str` of well-formed markdown. Never returns `None`. The caller (`report_belief`) is expected to return it directly to its own caller and handle presentation (printing/writing) downstream.

### Algorithm

1. Accumulate `lines: list[str]`.
2. Title: `` # Belief Report: `{node_id}` `` followed by blank line.
3. Banner: `*Generated {today} — status: {status}*` where `today = date.today().isoformat()` and `status = node_detail.get("truth_value", "UNKNOWN")`.
4. `## Belief`: blockquote (`> ...`) of `node_detail["text"]`; optionally a `**Source:** \`...\`` line if `node_detail["source"]` is truthy.
5. `## Justification Chain`:
   - If `explain_steps` is falsy → "No justification chain available."
   - Else, for each `step`:
     - Compute `marker = "+" if truth_value == "IN" else "-"`.
     - Emit an indented line `  [+/-] \`{node}\`: {reason}`.
     - Conditional indented sub-lines for `antecedents` (comma-joined in backticks), `label`, and `outlist` (same joining style) — each only when non-empty.
   - Then a trailing blank line.
6. `## Root Premises ({len(premises_data)})` — the count is computed **before** the emptiness check, so `(0)` still gets its own section.
7. If `premises_data` is empty → "No root premises found."
8. Else, for each `pd`:
   - Emit `### [+/-] \`{pd["id"]}\`` (hard `__getitem__`, `KeyError` if missing).
   - Emit `pd.get("text", "")`.
   - Optionally `**Source:** \`{source}\`` when present.
   - Look up `chunks = source_chunks.get(pd["id"], [])`:
     - If non-empty → emit `**Source Evidence:**`, then for each chunk `i`:
       - Compose `header` from `filename` plus ` > {section}` when a section exists.
       - Wrap the chunk text in a `<details><summary>[i] {header}</summary> ... </details>` block, each block followed by a blank line.
     - **`elif source_chunks is not None and pd["id"] in source_chunks:`** → emit `*No matching source chunks found.*` (only when the id is a *known key* mapped to an empty list; this branch is unreachable when `source_chunks is None` because the earlier `.get` already raised).
9. `return "\n".join(lines)`.

### Side Effects

- **No I/O**, no LLM calls, no mutation of arguments, no global state.
- The only external interaction is `date.today()` reading the system clock — so the output is **not** byte-stable across days, which matters for snapshot tests.
- Rendering is pure otherwise: repeated calls with identical inputs yield identical strings (ignoring the date).

### Error Handling

No `try/except`; all errors propagate to the caller:

- `AttributeError` — any of `node_detail`, a `step`, a `pd`, or a `chunk` being non-dicts (they use `.get`); also `source_chunks is None` at the `chunks = source_chunks.get(...)` line, contradicting the surviving `is not None` guard.
- `TypeError` — `premises_data is None` on `len(...)`; `premises_data` being a non-sized iterable; non-string values reaching `"\n".join(...)`; non-string `filename` when `section` is present (`header += ...`).
- `KeyError` — a `premises_data` element missing `"id"`.
- `TypeError` in `', '.join(...)` if `antecedents`/`outlist` contain non-iterables? — no, those are iterated by the generator and each element is `str()`-formatted; the risk is only if `antecedents`/`outlist` is a **non-iterable truthy** value.

### Usage Patterns

- Only called by `report_belief` **when `model` is falsy**, as the non-LLM default.
- Tests in `tests/test_report_belief.py` likely call it directly with fixture-shaped dicts.
- Caller obligations: pass dictionaries whose scalar fields render as strings (or that coerce cleanly under f-strings); provide `"id"` on every premise; never pass `source_chunks=None` (despite the message hinting at it).

### Dependencies

- `from datetime import date` (module-level).
- No dependency on `_format_data_for_prompt`, `generate_report`, or `REPORT_BELIEF_PROMPT`; those belong to the LLM branch of `report_belief`.
- Relies on `source_chunks` supporting `.get(key, default)` — a `dict`/`Mapping`, not a plain list.

### Assumptions not enforced by the type system

- `source_chunks` is never `None` despite the guard suggesting it could be.
- `premises_data` elements always contain `"id"` — a hard `pd["id"]` instead of `pd.get("id", ...)`.
- `node_detail`, `step`, `pd`, and `chunk` are all dicts.
- `filename`/`section`/`text` are all `str` — the f-string formatting of a `None` inside `<summary>` would silently print `None`, and the `header += ...` path would raise.
- Truth marking: only `"IN"` maps to `+`; a TMS that adds another "in-like" state (e.g., `"ASSERTED"`) would silently be marked `-`.

## Topics to Explore

- [file] `tests/test_report_belief.py` — Concrete assertions on section ordering, marker mapping, and empty-list rendering that pin the contract above.
- [function] `reasons/report_belief.py:report_belief` — The dispatcher; confirms `_build_structured_report` is only reached when `model` is falsy.
- [function] `reasons/report_belief.py:_format_data_for_prompt` — The companion serializer feeding the LLM path; compare field handling (e.g., it does not use `"id"` access the same way).
- [general] `truth-maintenance-explain-steps-shape` — Where `explain_steps` (with `antecedents`, `label`, `outlist`) is produced, to verify the field names used here.
- [file] `reasons/llm.py` — `invoke_model` is the alternate path; useful to see how timeouts/errors are handled compared to this build path.

## Beliefs

- `_build_structured_report-returns-string` — The function always returns a single `str` produced by `"\n".join(lines)`; it never returns `None` or a structured object.
- `report-belief-uses-structured-report-when-model-empty` — `report_belief` invokes `_build_structured_report` only when `model` is falsy; a non-empty `model` routes to `_format_data_for_prompt` + `generate_report` instead.
- `source-chunks-none-causes-attributeerror` — Passing `source_chunks=None` raises `AttributeError` at `source_chunks.get(pid, [])`, making the later `source_chunks is not None` guard unreachable in that case.
- `premises-data-requires-id-key` — Every element of `premises_data` must contain an `"id"` key; it is accessed via `pd["id"]` (raising `KeyError` if absent), unlike other fields which use `.get`.
- `structured-report-has-no-llm-dependency` — `_build_structured_report` performs no LLM/model invocation and no file I/O; its only external read is `date.today()` for the generated date.
