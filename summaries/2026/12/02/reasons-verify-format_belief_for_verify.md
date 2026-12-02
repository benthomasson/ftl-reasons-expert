---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-02
---

# Function: format_belief_for_verify in reasons/verify.py

# `format_belief_for_verify`

## Purpose

Formats a single belief and its associated source document into a structured markdown block suitable for embedding in an LLM verification prompt. It exists to give the model a consistent, predictable rendering of each belief — a headed section with the belief ID, the claim text, optional provenance (source file/URL), and the source document content inside a fenced code block — so the model can attribute verdicts to specific belief IDs.

It is the per-belief half of the prompt-building logic; `verify_beliefs` joins several of its outputs together with `"\n\n---\n\n"` separators and injects the combined string into the `{beliefs}` slot of `VERIFY_PROMPT`.

## Contract

- **Preconditions**
  - `belief` must be a mapping (dict-like) that supports both `[]` subscripting and `.get()`.
  - `belief` must contain keys `"id"` and `"text"` (these are accessed with `belief["id"]` / `belief["text"]`, so they are required).
  - Keys `"source"` and `"source_url"` are optional.
  - `source_content` should be a `str` or `None` (the function only checks truthiness, so it technically works with any value).

- **Postconditions**
  - Returns a single `str` with the belief header, claim line, optional source metadata lines, a blank line, a "**Source document content:**" header, and a triple-backtick fence containing `source_content` (or the placeholder).
  - No trailing newline is added; `"\n".join(lines)` produces exactly one newline between lines.
  - No mutations to `belief` or `source_content`.

- **Invariants**
  - The ID appears verbatim (backtick-wrapped) in the `### \`{id}\`` header.
  - The source content always appears inside a fenced block, even if missing (placeholder text instead).

## Parameters

- `belief` — dict describing a belief record. This function assumes at minimum:
  - `id` (used as both the visible header and the key the LLM is expected to echo back in its JSON response — see `parse_verify_response`).
  - `text` (the human-readable claim).
  - Optional `source` (path string) and `source_url` (URL string). Both are checked with `.get(...)` and only rendered when truthy, so empty strings are silently dropped.
- `source_content` — the raw text of the source document, or `None`/empty string when the file could not be read. In `verify_beliefs`, this comes from `read_source`, which returns `None` for missing/unreadable files and truncates content beyond `MAX_SOURCE_CHARS` (30,000).

**Edge cases not enforced by the type system:**
- `belief["id"]` may not be a string — f-strings will coerce, but the header formatting assumes textual IDs.
- `belief["text"]` could be `None` or a non-string; it would be stringified via f-string interpolation silently.
- `source_content` containing ` ``` ` (triple backticks) would break out of the fence — no escaping is performed.
- `belief["id"]` containing a backtick would break the header's inline-code formatting.
- Truthiness check means a legitimate empty source document (`""`) is indistinguishable from "not available."

## Return Value

Returns a plain `str`. Callers must handle:
- The return value is not JSON or structured data — it is prompt text.
- If `source_content` is falsy, the string contains the literal `"(source not available)"` inside the fence, which the prompt instructions map to an `INCONCLUSIVE` verdict.
- The exact `### \`{id}\`` header format matters because the LLM is instructed to return a JSON object keyed by that ID; a caller parsing the response via `parse_verify_response` relies on the model echoing the ID unchanged.

## Algorithm

1. Initialize `lines` with a single header line: `### \`<id>\``.
2. Append the claim line: `**Claim:** <text>`.
3. If `belief.get("source")` is truthy, append `**Source file:** <source>`.
4. If `belief.get("source_url")` is truthy, append `**Source URL:** <source_url>`.
5. Append an empty string (renders as a blank line separator).
6. Append `**Source document content:**`.
7. Append an opening fence ` ``` `.
8. Append `source_content or "(source not available)"` (Python `or` short-circuits on falsy values).
9. Append a closing fence ` ``` `.
10. Join all lines with `\n` and return.

## Side Effects

None. This is a pure function: no file I/O, no network calls, no mutation of arguments, no global state. (The surrounding `verify_beliefs` does all I/O — reading sources and invoking the LLM.)

## Error Handling

No try/except. Exceptions bubble up:

- `KeyError` if `belief` is a dict lacking `"id"` or `"text"`.
- `TypeError` if `belief` is not subscriptable or lacks `.get` (e.g., `None` or a list).
- `AttributeError` if `belief` has no `.get` method (unusual for dict-likes).

The function intentionally does not validate or sanitize — the caller (`verify_beliefs`) is responsible for supplying well-formed belief dicts. Missing source files are handled downstream in `read_source` (returns `None`) and reflected here via the placeholder.

## Usage Patterns

Typical call site:

```python
beliefs_text = "\n\n---\n\n".join(
    format_belief_for_verify(b, src)
    for b, src in beliefs_with_sources
)
prompt = VERIFY_PROMPT.format(beliefs=beliefs_text)
```

Caller obligations:
- Provide each belief with at least `id` and `text`.
- Pass `None` or `""` for `source_content` when the source is unavailable (rather than raising).
- Ensure IDs are unique across the batch — otherwise the LLM's JSON response (keyed by ID) will collide.
- Be aware that arbitrary text in `source_content` (potentially from untrusted files) is embedded verbatim, which is a prompt-injection surface.

## Dependencies

- **Standard library:** none directly in this function (only f-strings and `str.join`).
- **Internal:** none. This function has no imports of its own; the module-level imports it relies on indirectly (`re.sub`, `json`, `Path`) are used by sibling functions, not this one.
- **Consumers:** `verify_beliefs` (via the join expression) and, transitively, `parse_verify_response` (which expects IDs formatted here to be echoed back).

## Topics to Explore

- [function] `reasons/verify.py:verify_beliefs` — Orchestrates the per-belief formatting, separator joining, prompt assembly, and LLM invocation.
- [function] `reasons/verify.py:read_source` — Produces the `source_content` argument and truncates documents at `MAX_SOURCE_CHARS`.
- [file] `reasons/check_stale.py` — Provides `resolve_source_path`, which `read_source` relies on for locating source files.
- [function] `reasons/verify.py:parse_verify_response` — Consumes the LLM's JSON response keyed by the belief IDs formatted here; if the ID echo is malformed, verdicts are dropped.
- [general] `prompt-injection-in-verify` — Whether untrusted `source_content` embedded inside the fence can override the verification instructions and steer verdicts.

## Beliefs

- `format-belief-for-verify-requires-id-and-text` — The function directly subscripts `belief["id"]` and `belief["text"]`, so a missing key raises `KeyError` rather than silently omitting the line.
- `format-belief-for-verify-treats-falsy-source-content-as-placeholder` — A `None` or empty-string `source_content` is rendered as the literal string `"(source not available)"` inside the code fence.
- `format-belief-for-verify-produces-verify-prompt-sections` — Its return value is one belief block that `verify_beliefs` joins with `"\n\n---\n\n"` and injects into the `{beliefs}` placeholder of `VERIFY_PROMPT`.
- `format-belief-for-verify-has-no-io` — The function performs no file reads, network calls, or mutations of its inputs; all I/O happens in `read_source` and `verify_beliefs`.
- `format-belief-for-verify-embeds-source-content-without-escaping` — Source text is inserted verbatim between triple-backtick fences, so embedded backticks or instructions in the source can break formatting or affect the prompt.
