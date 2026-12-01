---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: write_proposals_file in reasons/derive.py

# `write_proposals_file` — Explanation

## Purpose

Serializes validated derivation proposals into a **human-editable markdown file** and returns the path. The file's body deliberately mirrors the exact format that `parse_proposals()` consumes (the v0.10 `### DERIVE <id>` / `### GATE <id>` block), so the output file can be round-tripped through `reasons accept <file>` after a human deletes unwanted entries. It's the write side of the derive → review → accept workflow; `parse_proposals` is the read side, and `validate_proposals` sits between them.

## Contract

- **Precondition**: `valid` is an iterable of dicts each carrying at least the keys `kind`, `id`, `text`, `antecedents`, `unless`, and `label`. `mode` is optional. `output_path` is a path-like value acceptable to builtin `open(path, "w")`.
- **Postcondition**: The file at `output_path` is truncated and rewritten with a header, instructions, a `---` separator, and one block per proposal. The function returns the original `output_path` object unchanged.
- **Round-trip invariant** (informal, not enforced): The body between blocks is parseable by `parse_proposals()`'s `new_pattern`, so `reasons accept` can consume the file. This only holds if `text`, `label`, and `id` are single-line and comma-free, respectively (see below).

## Parameters

- **`valid`** — Iterable of proposal dicts (usually the first element of `validate_proposals()`'s `(valid, skipped)` return). Practically a `list[dict]`. Note `p["unless"]` and `p["antecedents"]` are accessed **directly**, so they must exist; only `mode` is defensively defaulted via `.get`.
- **`output_path`** — `str | os.PathLike`. Opened with `"w"` (truncate/create). The parent directory must already exist — `open()` will raise `FileNotFoundError` otherwise. Same object is returned, so callers can chain with it.

## Return Value

Returns `output_path` verbatim (whatever was passed in — if you pass a `Path`, you get a `Path` back). No other value, no success indicator. The caller is responsible for the fact that the file was written (exceptions are the only failure signal).

## Algorithm

1. `open(output_path, "w")` — truncate/create the file (default text mode, default encoding, no explicit newline control).
2. Emit a fixed header (`# Proposed Derivations`), instructions pointing at `reasons accept proposed-derivations.md`, and a `---` rule.
3. For each `p` in `valid`:
   - `kind = "DERIVE"` if `p["kind"] == "derive"` else `"GATE"` — an **else-branch fallback**: any non-`"derive"` kind, including unknown values, is written as `GATE`.
   - `mode = p.get("mode", "all").upper()` — normalizes the lowercase value stored by `parse_proposals` back to uppercase for the file. Missing mode defaults to `ALL`.
   - Emit the header line, the claim text line, `- Antecedents:` line, an optional `- Unless:` line (only written when `p["unless"]` is truthy — empty list ⇒ omitted), `- Mode:` line, `- Label:` line, and a trailing blank line to separate blocks.
4. Return `output_path`.

The output is byte-for-byte compatible with `parse_proposals`'s new-format regex:
```
### (DERIVE|GATE) (\S+)\n
(.+?)\n
- Antecedents: (.+?)\n
(?:- Unless: (.+?)\n)?
(?:- Mode: (ALL|ANY)\n)?
- Label: (.+?)(?:\n|$)
```

## Side Effects

- **File I/O only**: opens, truncates, and writes `output_path`. Silently overwrites any existing file (no existence check, no atomic write/rename — a mid-write crash leaves a partial file).
- No network, no logging, no DB access, no mutation of `valid`.
- Default text encoding and newline translation apply (platform-dependent), not explicit UTF-8.

## Error Handling

Nothing is caught; all failures propagate:

- `FileNotFoundError` / `NotADirectoryError` — parent dir missing.
- `PermissionError`, `IsADirectoryError`, `OSError` — from `open()` or writes.
- `KeyError` — from direct access to `p["kind"]`, `p["id"]`, `p["text"]`, `p["antecedents"]`, `p["unless"]`, `p["label"]`. Notably `unless` is *not* defaulted, unlike `mode` — a proposal missing `unless` blows up.
- `TypeError` — `', '.join(p['antecedents'])` if it isn't an iterable of strings.
- `AttributeError` — `p.get("mode", "all").upper()` if `mode` is explicitly `None` (the dict has the key but it's `None`).

## Usage Patterns

Typical flow: `derive` command → LLM response → `parse_proposals()` → `validate_proposals()` → `write_proposals_file(valid, "proposed-derivations.md")` → human edits → `reasons accept proposed-derivations.md` (which internally calls `parse_proposals`). Callers should tell users the file is meant to be edited (delete lines / whole blocks), not overwritten elsewhere.

## Dependencies

- Only Python builtins (`open`, string formatting, `str.join`). No imports from sibling modules.
- **Implicit coupling** to `parse_proposals()`, `validate_proposals()`, and `apply_proposals()` in the same file via the shared dict schema and the markdown grammar. There is a de-facto contract but no shared dataclass or serializer — the agreement is by convention, tested in `tests/test_derive.py`.

## Assumptions Not Enforced by Types

1. **`unless` key is required** even though the writer only uses it truthily — missing key → `KeyError`, not an omitted line.
2. **Single-line `text` and `label`** — the parser's `(.+?)` non-greedy captures only one line; multiline values silently corrupt round-trip (lines become part of the fixup before `- Antecedents:`).
3. **Comma-free antecedents/unless IDs** — `', '.join` uses commas as separators; parser splits back on commas, so comma-containing IDs break.
4. **Whitespace-free `id`** — parser requires `(\S+)` for the ID; an ID with a space would match only the first token.
5. **`kind` is semantic only in one direction** — `"derive"` maps to `DERIVE`; everything else maps to `GATE` silently. Stray values like `"derive "` (trailing space) or `"Derive"` would silently become `GATE` blocks.
6. **`mode` values are exactly `"all"`/`"any"` (or absent)** — `.upper()` yields `ALL`/`ANY`; anything else produces a `- Mode: <X>` line that the parser's `(ALL|ANY)` group will not match, breaking the block.

## Topics to Explore

- [function] `reasons/derive.py:parse_proposals` — The reader counterpart; confirms round-trip compatibility and its old-format fallback path.
- [function] `reasons/derive.py:validate_proposals` — Produces the `valid` dicts this function consumes; determines which fields are guaranteed present.
- [file] `tests/test_derive.py` — Existing tests; check whether the round-trip and format invariants are asserted.
- [general] `accept-command-flow` — Where `reasons accept` invokes `parse_proposals` on the file this function writes, closing the loop.
- [general] `proposal-dict-schema` — The untyped dict contract shared by parse/validate/apply/write; a candidate for a dataclass refactor to eliminate the assumptions listed above.

## Beliefs

- `write-proposals-file-parses-via-parse-proposals` — Its output is designed to be re-parsed by `parse_proposals`, but the function does not call or import the parser itself.
- `write-proposals-file-requires-unless-key` — The `unless` key is accessed directly (`p["unless"]`), so any proposal dict lacking it raises `KeyError`, unlike `mode` which is defaulted.
- `write-proposals-file-defaults-mode-to-all` — Missing `mode` is defaulted to `"all"` and uppercased to `ALL` before writing.
- `write-proposals-file-maps-unknown-kind-to-gate` — Any `kind` other than `"derive"` (including typos) is silently written as `### GATE`.
- `write-proposals-file-returns-output-path` — The input `output_path` is returned unchanged and no success/failure indicator is provided beyond raised exceptions.
- `write-proposals-file-assumes-single-line-text` — `text` and `label` are assumed single-line because `parse_proposals` cannot round-trip multiline values.
