---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# File: reasons/check_quotes.py

# `reasons/check_quotes.py` — Quotation Verification

## Purpose

This module owns one narrow responsibility: **verify that literal quotations in a belief node's `text` actually appear in the source file(s) that node claims**. It is a pure, model-free literal check — no LLM involved, no fuzzy matching — that returns a structured report with per-quotation statuses. It is the enforcement mechanism behind the project's "quote your sources" discipline: a node can claim `source = "...md:12-40"` and this module tells you whether the quoted spans really live in that file (and specifically in the pinned lines, if any).

## Key Components

### Constants

| Name | Meaning |
|---|---|
| `FOUND`, `FOUND_ELSEWHERE`, `MISSING`, `UNRESOLVED` | The four statuses a quotation can have. |
| `STATUSES` | Ordered tuple; also the key order for the `counts` dict. |
| `DEFAULT_MIN_LENGTH = 12` | Quotations and ellipsis pieces shorter than this (post-collapse) are ignored. |
| `_PAIRS = {"«": "»", "“": "”"}` | Typographic quote pairs. |
| `_ELLIPSIS` | Regex matching `...`, `…`, optionally bracketed/parenthesized, with surrounding whitespace. |
| `_LINE_SUFFIX` | Regex for `path:12` or `path:12-40` source suffixes. |
| `_RANK = {FOUND: 0, FOUND_ELSEWHERE: 1, MISSING: 2}` | Lower is better; used to select the best source when a node has several. |

### Parsing / extraction

- **`collapse_whitespace(text)`** — `" ".join(re.findall(r"\S+", text))`. Whitespace runs → single space, ends stripped. Applied to both quotation and source.
- **`_closing_index(text, start)`** — Given an opening typographic mark at `start`, scans forward maintaining a close-mark stack, allowing nesting (`«a “b” c»`). Returns index of the closing mark, or `None` if unclosed.
- **`_typographic_spans(text)`** — Top-level scanner: finds the **outermost** typographic quotations only (advances `i` past each matched span).
- **`_can_open` / `_can_close`** — Straight-quote pairing rules:
  - Open only if preceded by start-of-text or non-alnum **and** followed by a non-whitespace char.
  - Close only if preceded by non-whitespace **and** followed by end-of-text or non-alnum.
  - Anything else (e.g. inch mark `12"`, dangling `"`) is ignored and shifts nothing.
- **`_straight_spans(text, lo, hi)`** — Applies `_can_open`/`_can_close` only within `text[lo:hi]`, i.e. the gaps **outside** typographic spans.
- **`extract_quotations(text, min_length)`** — Combines both: collects typographic spans plus straight spans from the inter-span regions, sorts by `(start, end)`, extracts the text between marks, collapses whitespace, and drops anything shorter than `min_length`.
- **`split_pieces(quote, min_length)`** — Splits on ellipses; strips and filters pieces by length. A quote with no ellipsis yields a single piece.
- **`parse_line_range(value)`** — Accepts `"12"` or `"12-40"` (tolerant of whitespace), returning `(first, last)`. Malformed or `first < 1` / `last < first` → `None`.
- **`split_source_lines(source)`** — Splits a trailing `:12` / `:12-40` off a path. Same validation rules.

### Matching

- **`CollapsedText`** — The workhorse. Takes original text, builds `self.text` (whitespace-collapsed) alongside parallel arrays mapping collapsed→original positions and precomputed newline offsets. Provides:
  - `find(piece, start)` — index in collapsed text; enforces **word-boundary** rule: if `piece[0].isalnum()`, char before must not be alnum; if `piece[-1].isalnum()`, char after must not be alnum.
  - `line_at(i)` — bisect collapsed index → original position → line via newline bisect; adds `first_line` offset so pinned-slice line numbers are correct.
  - `find_line(piece)` — convenience returning the line of a first match.
  - `find_sequence(pieces)` — searches each piece after the end of the last found one. **Order matters**: a piece found later disables earlier positions for subsequent pieces.
- **`_FileIndex`** — Per-file cache: lazily reads `raw` once, keeps a `whole` `CollapsedText`, and a `_ranges` dict of `(first, last) → CollapsedText` for pinned line slices. Slice uses `self.raw.split("\n")[first-1:last]`.
- **`_check_pieces(pieces, index, pin)`** — The status decision:
  - If `pin` is set and all pieces match in order within the pinned slice → `FOUND`.
  - Else try the whole file: if `pin` was set, success is `FOUND_ELSEWHERE`; if no pin, success is `FOUND`.
  - Otherwise `MISSING`.
  - Returns `(status, [(piece, piece_status, line_or_None), ...])`.
- **`_format_range(pin)`** — `"12"` for single line, `"12-40"` for range, `None` for no pin.

### The entry point

**`check_quotes(network, sources, repos, db_dir, node_ids, include_out, min_length)`** — see Flow below. Returns:

```python
{
  "nodes": [ {node_id, truth_value, sources, unresolved_sources, quotations: [...]}, ... ],
  "counts": {FOUND: n, FOUND_ELSEWHERE: n, MISSING: n, UNRESOLVED: n},
  "nodes_checked": int,
  "min_length": int,
}
```

Each `quotations[i]` has `quote, status, source, path, line, pinned_lines`, plus `pieces` when multi-piece.

## Patterns

- **Two-tier status rank for multi-source selection** — When a node's quotation is checked against several resolved files, `_check_pieces` runs on each and the best `(_RANK[status], ref, path, pin, status, checked)` is kept. `_RANK` enforces a clear preference: FOUND beats FOUND ELSEWHERE beats MISSING.
- **Cache-as-side-table** — `indexes: dict[Path, _FileIndex]` is built once per `check_quotes` call, and `_FileIndex` internals cache per-pin-range `CollapsedText` slices. Avoids re-reading files and re-collapsing for repeated nodes referencing the same source.
- **Streaming regex building** — `CollapsedText.__init__` uses `re.finditer(r"\S+", text)` to build parallel position arrays in one pass.
- **Position tracking via parallel arrays + bisect** — `_collapsed_starts` / `_original_starts` let you invert a collapsed index to an original char and then to a line number without re-scanning.
- **Fallback resolution ladder** — embedded `:lines` suffix first, then `pinned_lines` metadata, then the raw ref. Guarded by `if path is None`.
- **Sentinel-driven span scanning** — Straight-quote handling only touches regions outside typographic spans by re-iterating with `lo`/`hi` boundaries.

## Dependencies

**Imports (upstream):**
- `bisect`, `re`, `pathlib.Path` — stdlib.
- `resolve_source_path` from `reasons.check_stale` — path resolution with repo map, DB-relative paths, and per-agent overrides (`agent=`).
- `Network` from `reasons.network` — supplies `.nodes` (dict of node objects with `.text`, `.source`, `.truth_value`, `.metadata`) and `.repos` (name → path).

**Imported by (downstream):**
- `reasons/api.py` — exposes `check_quotes` via the public API surface.
- `tests/test_check_quotes.py` — direct contract tests for this module's helpers and `check_quotes`.

## Flow

For each call to `check_quotes`:

1. **Validate** `min_length >= 1` (raises `ValueError` otherwise).
2. **Resolve repos**: default `repos = {k: Path(v) for k, v in network.repos.items()}` when not supplied.
3. **Select nodes**: either explicit `node_ids` (any truth value) or all nodes with `truth_value == "IN"` (or all if `include_out=True`), sorted by id.
4. **For each selected node:**
   - `extract_quotations(node.text, min_length)` → for each, `split_pieces` → keep only quotes with at least one surviving piece. Nodes with no qualifying quotes are **omitted from the output entirely** (they don't count toward `nodes_checked` either way, but that counts `len(selected)`).
   - Build `refs`: `(node.source, metadata["pinned_lines"])` first, then each `(ref, pinned)` from `sources[node_id]`, deduplicating by ref.
   - Resolve each ref via the fallback ladder → `resolved = [(ref, path, pin)]`, or append to `unresolved`.
   - For each quote: if `resolved` is empty → `UNRESOLVED`. Otherwise run `_check_pieces` on every resolved source, pick the best by `_RANK`, build the result dict. `line` is the first checked piece's line, except `MISSING` forces `None`.
   - Accumulate `counts[status]` and append a `{node_id, truth_value, sources, unresolved_sources, quotations}` report.
5. **Return** the aggregate dict.

## Invariants

- **`min_length >= 1`** — enforced by `raise ValueError` at the top of `check_quotes`. Note: `extract_quotations` and `split_pieces` themselves do **not** validate; they honor whatever they're given.
- **Only the outermost typographic quotation is checked** — `_typographic_spans` advances past each match, so nested inner-tag text is part of the outer quoted string.
- **Straight quotes never pair across a typographic span** — `_straight_spans` is only called on the gaps, so `"a «b» c"` never yields a straight span containing `«b»`.
- **Pairing rule stability** — `_can_open`/`_can_close` reject ambiguous marks (`12"`, dangling) without affecting nearby pairings.
- **Ordered ellipsis** — `find_sequence` requires each piece to appear strictly after the previous piece's end.
- **Word boundary** — a piece beginning/ending in alnum cannot match inside a word (e.g. `cat` won't match `concat` or `cater`).
- **Whole-file fallback** — when `pin is None`, only the whole file is searched, and success is `FOUND` (never `FOUND_ELSEWHERE`).
- **Multi-source tie-breaking** — first source in `resolved` order wins on the same rank (`candidate[0] < best[0]`, strictly).
- **Line numbers compose with pin slice** — `_FileIndex.lines` passes `first_line=first` to `CollapsedText`, so `find_sequence` returns original file line numbers, not 1-based slice numbers.

## Error Handling

- **`ValueError`** — only for `min_length < 1`.
- **Unreadable source files** — a resolved path that exists but raises `OSError` on `_FileIndex` construction is appended to `unresolved` and simply skipped; no exception escapes.
- **Malformed line suffixes** — `split_source_lines` and `parse_line_range` return `None` rather than raising; the resolution ladder then tries the next fallback.
- **Nonexistent paths** — `resolve_source_path` returning `None` (or a non-file) becomes `unresolved`.
- **No sources at all** — every quotation is `UNRESOLVED`; `line`, `source`, `path`, `pinned_lines` are all `None`.
- **No quotations** — the node is silently omitted from `nodes`; no error.

There is no partial-failure flag apart from `unresolved_sources` on each node and the `UNRESOLVED` status counts.

## Topics to Explore

- [file] `reasons/check_stale.py` — Defines `resolve_source_path`, the path-resolution contract this module leans on for repo-relative, DB-relative, and per-agent source lookup.
- [function] `reasons/check_stale.py:resolve_source_path` — Understanding how `agent=` overrides and `db_dir` affect which file the same `source` string resolves to.
- [file] `tests/test_check_quotes.py` — Concrete assertions on pairing, ellipsis ordering, word boundaries, and pinned-line precedence.
- [file] `reasons/api.py` — How `check_quotes` is surfaced to callers and what the surrounding API guarantees (return shape, filtering).
- [general] `belief-quotation-integrity` — How the `FOUND`/`FOUND ELSEWHERE`/`MISSING`/`UNRESOLVED` statuses feed into review, repair, and downstream trust decisions in this system.

## Beliefs

- `check-quotes-raises-on-nonpositive-min-length` — `check_quotes` raises `ValueError` when `min_length < 1`; helper functions `extract_quotations` and `split_pieces` do no such validation.
- `status-rank-prefers-found-over-elsewhere-over-missing` — `_RANK` orders statuses `FOUND < FOUND_ELSEWHERE < MISSING`, and multi-source selection keeps the strictly best-ranked candidate (first wins on ties).
- `pinned-lines-metadata-is-fallback-to-source-suffix` — A source's embedded `:12-40` suffix takes precedence; the node's `metadata["pinned_lines"]` is only consulted when `split_source_lines` yields no pin or the split path fails to resolve.
- `ellipsis-pieces-must-appear-in-order` — `CollapsedText.find_sequence` searches each piece strictly after the previous piece's end, so out-of-order pieces yield `MISSING`.
- `nodes-without-qualifying-quotations-are-omitted` — Only nodes that extract at least one piece-length quotation appear in the returned `nodes` list, even though `nodes_checked` counts every selected node.
