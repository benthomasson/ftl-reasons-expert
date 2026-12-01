---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: _normalize_nogoods_markdown in reasons/import_agent.py

# `_normalize_nogoods_markdown` — Explained

## Purpose

`_normalize_nogoods_markdown` is a format-adapter shim. It takes the **raw markdown nogood source text** for an external agent and transforms it into the **canonical "normalized nogood" shape** that the rest of the import/sync pipeline consumes:

```python
{"id": ..., "nodes": [...], "discovered": ..., "resolution": ...}
```

The function exists so that the shared import logic (`_import_claims`, `_sync_claims`, `_import_nogoods`) does not need to know anything about markdown parsing or the field names used by `parse_nogoods`. It is the markdown twin of `_normalize_nogoods_json`.

A key detail: the normalizer **renames** the parser's field `affects` → `nodes`. That is the only field transformation; the rest is a projection.

## Contract

- **Precondition**: `nogoods_text` is a markdown-formatted string (or any falsy value). Nodes referenced in it are *unprefixed* (source-local IDs).
- **Postcondition**: Returns `list[dict]`. Every element has exactly four keys: `id`, `nodes`, `discovered`, `resolution`. Node IDs in `nodes` remain unprefixed.
- **Invariant**: On empty input, returns `[]` (never `None`, never raising).
- **Assumption (not type-enforced)**: `parse_nogoods` returns an iterable of mappings that each contain `id`, `affects`, `discovered`, and `resolution`. Any parse result missing a key raises `KeyError`; the type signature does not encode this.

## Parameters

| Parameter | Meaning | Type / Edge Cases |
|---|---|---|
| `nogoods_text` | Raw markdown nogoods section from another agent's beliefs file. | `str` (typical), `None`, `""`, or any falsy value. Falsy → `[]`. A truthy non-string is passed straight to `parse_nogoods` and will likely raise there. |

## Return Value

A `list[dict]` of normalized nogoods. It **always** returns a list — callers do not need to `None`-check. The list may be empty when:
- input is falsy, or
- `parse_nogoods` produces no nogoods.

The caller (`_import_claims` / `_sync_claims`) passes this through to `_import_nogoods`, which prefixes node IDs with the agent namespace and drops nogoods with < 2 valid (existing) nodes.

## Algorithm (step-by-step)

1. **Short-circuit falsy input.** `if not nogoods_text: return []`.
2. **Delegate parsing.** Call `parse_nogoods(nogoods_text)` — this owns the markdown grammar.
3. **Project each parsed record.** For each `ng` in the parse result, build a new dict by picking exactly four fields:
   - `id` ← `ng["id"]`
   - `nodes` ← `ng["affects"]` (rename)
   - `discovered` ← `ng["discovered"]`
   - `resolution` ← `ng["resolution"]`
4. **Return the list comprehension result.**

The comprehension is the entire body — there is no deduplication, sorting, or filtering.

## Side Effects

- **None.** This is a pure function: no I/O, no mutation of `network` or any module state, no caching. It does call `parse_nogoods`, which is presumably also pure (string → data), but any side effects there are outside this function's surface.

## Error Handling

- **No try/except.** Errors from `parse_nogoods` (e.g., malformed markdown) propagate unchanged.
- **`KeyError` risk**: If a parsed nogood lacks any of `id`/`affects`/`discovered`/`resolution`, the dict access raises `KeyError`. Unlike `_normalize_nogoods_json`, which uses `.get(...)` with defaults, this function is strict about the parser's output contract.
- **`TypeError` risk**: If `parse_nogoods` returns a non-iterable when the input is malformed, the comprehension fails.

## Usage Patterns

Called only from two markdown entry points:

- `import_agent(...)` → `_normalize_nogoods_markdown(nogoods_text)` → `_import_claims(...)`
- `sync_agent(...)` → `_normalize_nogoods_markdown(nogoods_text)` → `_sync_claims(...)`

**Caller obligations:**
- Pass the raw markdown text (already extracted from the file contents) — not a path.
- Do not expect prefixed IDs back. Prefixing happens later in `_import_nogoods`.
- Treat the returned list as read-only scratch data; it is not stored on the network directly.

## Dependencies

- `parse_nogoods` — imported from `reasons.import_beliefs` (same module that provides `parse_beliefs`). It defines the actual markdown syntax for nogoods.

## Notes / Assumptions Not Enforced by Types

- The renamed field `affects` is assumed to be a list of node-ID strings. The type system won't catch a scalar or `None`.
- The function assumes the parse output is a list — it iterates without checking `None`.
- `discovered` and `resolution` are copied verbatim; nullability is not normalized (contrast with the JSON variant, which defaults them to `""`).

---

## Topics to Explore

- [function] `reasons/import_beliefs.py:parse_nogoods` — Defines the markdown grammar and the exact shape (`affects`, `discovered`, `resolution`) that this normalizer depends on.
- [function] `reasons/import_agent.py:_normalize_nogoods_json` — The JSON counterpart; compare how it defaults missing fields versus this function's strict key access.
- [function] `reasons/import_agent.py:_import_nogoods` — Where normalized nogoods are actually consumed: namespacing, filtering (< 2 valid nodes), and deduplication by ID.
- [file] `tests/test_import_agent.py` — Exercises end-to-end import/sync behavior; look for nogood assertions to confirm the normalized shape.
- [general] `markdown-nogood-format` — Understand the `## Nogoods` section syntax so you can predict what `parse_nogoods` yields.

## Beliefs

- `normalizer-renames-affects-to-nodes` — The function maps the parser's `affects` field to the normalized key `nodes`.
- `falsy-nogoods-text-returns-empty-list` — Any falsy `nogoods_text` produces `[]` without calling `parse_nogoods`.
- `normalizer-leaves-node-ids-unprefixed` — Normalized nogoods contain source-local node IDs; namespacing is applied later by `_import_nogoods`.
- `normalizer-requires-parse_nogoods-keys` — Missing `id`/`affects`/`discovered`/`resolution` in a parsed record raises `KeyError`.
- `normalizer-is-pure-no-side-effects` — The function performs no I/O or mutation; it is a pure data transformation.
