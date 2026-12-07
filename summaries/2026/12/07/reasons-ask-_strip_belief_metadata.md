---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: _strip_belief_metadata in reasons/ask.py

# `_strip_belief_metadata` — Explanation

## Purpose

Converts a **structured, markdown-formatted belief graph** (as produced by `api.search(..., format="markdown")`) into **plain natural-language paragraphs** by deleting structural markup: belief headers (`### b1`), status markers (`**Status:**`), provenance (`**Source:**`), and the justification-dependency edges (`**Depends on:**`, `**Supported by:**`, `**Supports:**`, `**Depended on by:**`, `**Related nodes:**`).

It exists to support the `natural=True` mode of `ask()` — a "lossy" presentation path where the LLM is asked to answer *without* being shown belief IDs, truth-value markers, or TMS graph metadata. This prevents the model from citing IDs (`_CITE_RULE_NATURAL` explicitly forbids it) and from over-indexing on TMS internals that are irrelevant to a plain-language answer.

## Contract

- **Precondition:** `beliefs_context` is either falsy (`None`, `""`) or a `str`. There is no type annotation enforcing this.
- **Postcondition:** Returns a `str` in which:
  - All lines beginning with one of the recognized prefixes (see Algorithm) have been removed.
  - Lines matching the belief-bullet regex have been removed.
  - Lines that are `---` after `.strip()` have been removed.
  - Consecutive blank lines have been collapsed so the output contains **at most one blank line** between content blocks.
  - Leading/trailing whitespace is stripped.
- **Invariants:** The relative order of surviving lines is preserved. The function is **pure** — no mutation of input (strings are immutable, all working state is local).

## Parameters

| Name | Type | Notes |
|---|---|---|
| `beliefs_context` | `str` (or any falsy value) | The markdown belief dump. If falsy, returned verbatim (`None` stays `None`, `""` stays `""`). If non-string truthy (e.g. `dict`, int), the later `.split("\n")` will raise `AttributeError`. |

Edge cases:
- `None` → `None` (identity return).
- `""` → `""`.
- `"No results found."` → truthy, so passes through the loop and returns `"No results found."` unchanged (it contains no markup).
- Whitespace-only string like `"   "` → truthy, loops, all lines survive, then `.strip()` yields `""`.

## Return Value

A `str`. The caller must handle:
- **Empty string** — if every line was filtered out (degenerate but possible).
- **`None`** — only if the caller passed `None`.

In every call site in this file, the invocation is gated by `if natural and beliefs_context:`, so `None`/empty is never actually passed. The result may still be `""` if input was only markup, and callers append it directly to prompt strings.

## Algorithm

1. **Falsy guard:** `if not beliefs_context: return beliefs_context` — preserves `None`/`""`/`0` semantics literally.
2. **Split** on `"\n"` into a list of lines.
3. **Filter** each line — drop it if any of the following hold:
   - `line.startswith("### ")` — belief heading (e.g. `### b1`).
   - `line.startswith("**Status:**")`
   - `line.startswith("**Source:**")`
   - `line.startswith("**Depends on:**")`
   - `line.startswith("**Justification:**")`
   - `line.startswith("**Supported by:**")`
   - `line.startswith("**Supports:**")`
   - `line.startswith("**Depended on by:**")`
   - `line.startswith("**Related nodes:**")`
   - `re.match(r'^- \*\*\S+\*\* \((?:IN|OUT)\):', line)` — belief-ID bullet lines of the form `- **b12** (IN): ...`.
   - `line.strip() == "---"` — visual separator lines (with optional surrounding whitespace).
   Otherwise the line is kept and appended to `out`.
4. **Join** surviving lines with `"\n"` and `.strip()` leading/trailing whitespace.
5. **Collapse blank runs:** `re.sub(r'\n{3,}', '\n\n', result)` — reduces three-or-more newlines to exactly two, i.e. at most one blank line.

## Side Effects

**None.** Strictly pure: no I/O, no mutation of module/global state, no sqlite/network calls. The only "external" dependency is the module-level `re` module, whose internal regex cache is used (harmless).

## Error Handling

- Never raises for the expected string input.
- No try/except — a non-string truthy input raises `AttributeError` on `.split`. Callers are trusted to pass strings.
- The regex pattern `r'^- \*\*\S+\*\* \((?:IN|OUT)\):'` is valid, so `re.match` cannot raise for string inputs.

## Usage Patterns

Three call sites, all in `ask()` and all gated by `natural`:

1. **Simple path:** `if natural and beliefs_context: beliefs_context = _strip_belief_metadata(beliefs_context)` — once, after `api.search(format="markdown", depth=2)`.
2. **Full (tool-loop) path, initial context:** same pattern after `api.search(format="markdown")`.
3. **Tool-loop search results:** `history_result = _strip_belief_metadata(result) if natural and result else result` — strips metadata from *each* `search_beliefs` tool result before appending to `tool_history`, then re-strips the `beliefs_context` that feeds the next round.

Caller obligations:
- Pass a markdown-formatted belief dump (the output of `api.search(..., format="markdown")`).
- Do not depend on the result being non-empty; concatenate safely.
- The `format` argument to `ask()` affects what markdown structure is emitted, which in turn determines which `startswith("**...")` filters actually fire.

## Dependencies

- **Internal:** none — no imports from other `reasons` modules.
- **External stdlib:** `re` (imported at module top).

## Assumptions not enforced by types

- The input is a `str`. No annotation, no `isinstance` check.
- Markdown metadata lines begin at **column 0** — `line.startswith(...)` will *not* match indented variants like `"  **Status:** IN"`. If `api.search` ever indents these fields, they will leak through.
- The specific set of metadata keys is a closed list; new keys (e.g. `**Confidence:**`) would leak into output silently.
- The regex only matches one bullet shape (`- **id** (IN|OUT):`); alternate truth-marker spacing or missing colons will not be stripped.
- The separator is exactly a line of `---` (after strip); longer rules (`----`) or `***` would pass through.

## Topics to Explore

- [file] `reasons/ask.py` — See the three `_strip_belief_metadata` call sites and how `natural` mode threads through `ask()`.
- [function] `reasons/api.py:search` — Produces the markdown this function parses; the exact header/field prefixes are defined here.
- [file] `tests/test_ask.py` — Verify which markup the tests expect to be stripped (and which to survive).
- [file] `tests/test_ask_mcp.py` — Check whether MCP tool results are also expected to be stripped in `natural` mode.
- [general] `belief-markdown-format` — The implicit column-0, closed-set contract this function relies on.

## Beliefs

- `_strip-belief-metadata-is-pure` — The function performs no I/O and mutates no external state; all work is local to `lines` and `out`.
- `_strip-belief-metadata-requires-column-zero-prefix` — Line filters use `line.startswith(...)`, so indented metadata lines will not be stripped.
- `_strip-belief-metadata-passes-falsy-input-verbatim` — `if not beliefs_context: return beliefs_context` returns `None`/`""` unchanged rather than coercing to `""`.
- `_strip-belief-metadata-collapses-blank-runs` — Any run of 3+ newlines in the result is collapsed to exactly two (`\n\n`).
- `_strip-belief-metadata-is-gated-by-natural-flag` — All three call sites inside `ask()` require `natural is True` and a truthy `beliefs_context`.
