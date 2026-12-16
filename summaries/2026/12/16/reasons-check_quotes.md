---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# File: reasons/check_quotes.py

## Purpose

`reasons/check_quotes.py` implements a literal, model-free quotation checker. Given a belief network, it extracts quoted text from each selected node’s `text`, resolves the node’s source file(s), and checks whether each quotation appears in the source after whitespace normalization.

It owns four responsibilities:

1. Parsing quotations from belief text using typographic and straight double quotes.
2. Parsing optional pinned line ranges from source references or node metadata.
3. Looking up quotation text in source files, with order-sensitive ellipsis-piece matching and word-boundary checks.
4. Producing per-quotation statuses and aggregate counts.

It is used by `reasons/api.py` and tested by `tests/test_check_quotes.py`.

## Key Components

### Constants

- `FOUND`, `FOUND_ELSEWHERE`, `MISSING`, `UNRESOLVED` — the four quotation statuses.
- `STATUSES = (FOUND, FOUND_ELSEWHERE, MISSING, UNRESOLVED)` — canonical ordering used to initialize `counts`.
- `DEFAULT_MIN_LENGTH = 12` — default minimum length for quotations and ellipsis pieces.
- `_PAIRS = {"«": "»", "“": "”"}` — supported typographic quote pairs.
- `_ELLIPSIS` — regex matching `...`, `…`, optionally wrapped in `[...]` or `(…)`, with flexible spacing.
- `_LINE_SUFFIX` — regex for `path/to/file.md:12` or `path/to/file.md:12-40`.
- `_RANK = {FOUND: 0, FOUND_ELSEWHERE: 1, MISSING: 2}` — used to pick the best result among multiple resolved sources.

### Quote extraction helpers

- `collapse_whitespace(text)`
  - Replaces every whitespace run with one space and strips the ends.
  - Used for both quotation text and source text.

- `_closing_index(text, start)`
  - Finds the closing index for a typographic quotation opened at `text[start]`.
  - Uses a stack so typographic quotations can nest.
  - A closing mark may close inner quotations left open and then close the outer one.

- `_typographic_spans(text)`
  - Returns `(open, close)` spans for outermost typographic quotations only.
  - Unclosed typographic quotations are ignored.
  - Because it jumps past a found closing mark, nested typographic quotations are not returned separately.

- `_can_open(text, j)` / `_can_close(text, j)`
  - Define when a straight `"` can open or close a quotation.
  - Opening requires start/non-alphanumeric before and non-whitespace after.
  - Closing requires non-whitespace before and end/non-alphanumeric after.
  - This prevents inch marks like `12" ruler` from pairing.

- `_straight_spans(text, lo, hi)`
  - Pairs straight quotes only inside the given non-typographic region.
  - Uses a single `opened` slot, so straight quotations are not nested.
  - Straight quotes inside typographic spans are never considered.

- `extract_quotations(text, min_length=DEFAULT_MIN_LENGTH)`
  - Extracts outermost quotations in order.
  - Typographic spans are collected first.
  - Straight-quote spans are collected only in gaps outside typographic spans.
  - Spans are sorted, inner text is whitespace-collapsed, and quotations shorter than `min_length` are skipped.

### Ellipsis and line-range parsing

- `split_pieces(quote, min_length=DEFAULT_MIN_LENGTH)`
  - Splits a quotation at ellipses via `_ELLIPSIS`.
  - Strips each piece and keeps only pieces at least `min_length` long.
  - If all pieces are too short, the quotation produces no pieces and is skipped.

- `parse_line_range(value)`
  - Parses `"12"` or `"12-40"` into `(first, last)`.
  - Returns `None` for absent/malformed ranges.
  - Enforces `first >= 1` and `last >= first`.

- `split_source_lines(source)`
  - Splits a trailing `:<line>` or `:<first>-<last>` from a source path.
  - Returns `(path, (first, last))` or `(source, None)` if no valid suffix exists.
  - Invalid ranges are treated as no suffix rather than raising.

### `CollapsedText`

`CollapsedText` stores a whitespace-collapsed version of a text while retaining a mapping back to original line numbers.

- `__init__(text, first_line=1)`
  - Tokenizes non-whitespace runs with `re.finditer(r"\S+", text)`.
  - Builds `self.text` as tokens joined by single spaces.
  - Stores `_collapsed_starts` and `_original_starts` for mapping collapsed positions back to original positions.
  - Stores newline positions and `_first_line` so line numbers can be absolute or offset for pinned slices.

- `find(piece, start=0)`
  - Finds `piece` in the collapsed text at or after `start`.
  - Enforces word boundaries only when the piece starts/ends with an alphanumeric character.
  - This prevents matching inside words, e.g. matching `"cat"` inside `"concatenate"` when the quotation begins and ends with letters.

- `line_at(i)`
  - Maps a collapsed-text index to a 1-based original line number using `bisect`.
  - Respects `first_line` for pinned line-range views.

- `find_line(piece)`
  - Convenience method returning the line of a piece or `None`.

- `find_sequence(pieces)`
  - Searches each piece after the end of the previous found piece.
  - Returns a list of line numbers or `None` per piece.
  - Enforces ellipsis-piece order and non-overlap.

### `_FileIndex`

`_FileIndex(path)` caches collapsed views of one file:

- Reads the file once with `encoding="utf-8", errors="replace"`.
- Stores `whole = CollapsedText(self.raw)`.
- Caches per pinned range via `lines(first, last)`.
- `lines(first, last)` slices `raw.split("\n")[first - 1:last]`, joins with newlines, and creates a `CollapsedText` with `first_line=first`.
- Line ranges are inclusive and are not validated against file length.

### Matching and orchestration

- `_check_pieces(pieces, index, pin)`
  - Returns `(status, checked)` where `checked` is `[(piece, piece_status, line), ...]`.
  - If `pin` is present, first searches the pinned range:
    - If all pieces are found in order inside the pinned lines, returns `FOUND`.
  - Then searches the whole file:
    - If `pin` is present and all pieces are found in the whole file, returns `FOUND_ELSEWHERE`.
    - If `pin` is absent and all pieces are found in the whole file, returns `FOUND`.
    - If any piece is missing, returns `MISSING`.
  - Per-piece statuses reflect whether each piece was found in the pinned/whole search.

- `_format_range(pin)`
  - Formats `(12, 12)` as `"12"` and `(12, 40)` as `"12-40"`.
  - Returns `None` for no pin.

- `check_quotes(...)`
  - Main entry point and orchestrator.
  - Validates `min_length >= 1`.
  - Selects nodes:
    - If `node_ids` is provided, uses exactly those nodes in the provided order.
    - Otherwise sorts `network.nodes.items()` and includes only `truth_value == "IN"` unless `include_out=True`.
    - With `include_out=True`, the filter becomes effectively “all nodes,” not only `IN` and `OUT`.
  - Skips nodes with no extractable quotations of sufficient length.
  - Builds source references from `node.source` plus `sources[nid]`, deduplicating by ref string only.
  - Resolves refs through `resolve_source_path(...)`.
  - Caches `_FileIndex` objects per resolved `Path`.
  - For each quotation, checks all resolved sources and picks the best status by `_RANK`.
  - Aggregates `counts` and returns the report dictionary.

## Patterns

- **Pure helper functions plus one orchestrator.** Most parsing and matching helpers are stateless and independently testable.
- **Caching.** `check_quotes` caches `_FileIndex` per file path, and `_FileIndex` caches pinned-range `CollapsedText` views.
- **State machine for straight quotes.** `_straight_spans` uses a simple `opened` state.
- **Stack-based nesting for typographic quotes.** `_closing_index` uses a stack to support nested `«…»` and `“…”`.
- **Best-candidate ranking.** Multiple resolved sources are compared using `_RANK`; first source wins ties.
- **Delimited literal matching.** Whitespace is normalized, but case and all other characters count.
- **No model / deterministic checking.** This is intentionally a literal grep-like verifier, not an LLM-based semantic checker.

## Dependencies

### Internal imports

- `resolve_source_path` from `reasons/check_stale.py`
  - Resolves a source reference string into a `Path` using repos, database directory, and optional agent metadata.
- `Network` from `reasons/network.py`
  - Type annotation for the belief network. `check_quotes` consumes `network.nodes` and `network.repos`.

### Standard library

- `bisect` — maps collapsed text positions to original line numbers.
- `re` — quotation, ellipsis, line-suffix, and whitespace regexes.
- `pathlib.Path` — file paths and reading source files.

### Imported by

- `reasons/api.py` — likely exposes quotation checking through the public API.
- `tests/test_check_quotes.py` — direct behavioral tests.

## Flow

1. `check_quotes` validates `min_length`.
2. If `repos` is not provided, it derives repos from `network.repos`.
3. It selects nodes either from `node_ids` or from sorted `network.nodes`, filtered by truth value unless `include_out=True`.
4. For each selected node:
   1. Extract quotations from `node.text`.
   2. Split each quotation at ellipses.
   3. If no quotation has usable pieces, skip the node entirely.
   4. Build source refs from `node.source` and `sources.get(nid, [])`.
   5. Resolve each ref to a file path and pinned line range.
   6. Record unresolved refs.
   7. Cache file indexes for resolved paths.
   8. For each quotation:
      - If no sources resolved, mark `UNRESOLVED`.
      - Otherwise check each resolved source with `_check_pieces`.
      - Pick the best status by `_RANK`.
      - Build the per-quotation result, including `pieces` when there are multiple pieces.
   9. Append a node report with quotations and unresolved source info.
5. Return:
   ```python
   {
       "nodes": [...],
       "counts": {status: int, ...},
       "nodes_checked": len(selected),
       "min_length": min_length,
   }
   ```

Important report details:

- `nodes_checked` is the number of selected nodes, not the number of nodes with quotations.
- Nodes with no usable quotations are omitted from `nodes`.
- `counts` counts quotations, not nodes.
- Per-quotation `line` is the first piece’s line when status is not `MISSING`; for `MISSING`, top-level `line` is `None`.
- Multi-piece quotations include `pieces` with per-piece status and line.
- `UNRESOLVED` quotations have `source`, `path`, `line`, and `pinned_lines` all `None`.

## Invariants

- `min_length` must be at least `1`; otherwise `ValueError` is raised.
- Quotations are checked case-sensitively and exactly after whitespace collapse.
- Only outermost typographic quotations are checked.
- Straight quotes inside typographic spans are not separately extracted.
- Unclosed typographic quotations are ignored.
- Straight quotes cannot pair inside typographic spans.
- Straight quotes open/close only under the alphanumeric boundary rules in `_can_open` / `_can_close`.
- Ellipsis pieces must appear in order; each later piece is searched only after the previous found piece’s end.
- A piece beginning/ending with a letter or digit cannot match inside a word.
- Quotations and pieces shorter than `min_length` are skipped.
- Source refs are deduplicated by ref string only. If `node.source` and `sources[nid]` share the same ref, the later pinned-line value is ignored.
- A source reference’s trailing `:line` or `:first-last` takes precedence over `metadata["pinned_lines"]` when the path without the suffix resolves.
- Among multiple resolved sources, `FOUND` beats `FOUND ELSEWHERE`, which beats `MISSING`; ties keep the first resolved source.
- `UNRESOLVED` means no source for that node resolved to a file. If at least one source resolved but the quotation was absent, the status is `MISSING`.
- Pinned line ranges are inclusive and are not validated against the actual file length.
- Files are read with `errors="replace"`, so invalid UTF-8 bytes do not raise decode errors.

## Error Handling

- Invalid `min_length < 1` raises `ValueError` immediately.
- Unknown IDs in `node_ids` will raise `KeyError` through `network.nodes[nid]`.
- Source refs that cannot be resolved to a file are collected in `unresolved_sources` rather than raising.
- Source paths that resolve but are not files are treated as unresolved.
- `_FileIndex` read failures raising `OSError` are caught and treated as unresolved sources.
- Malformed line ranges in `parse_line_range` or `split_source_lines` return `None` / no suffix rather than raising.
- Missing pieces do not raise; they produce `MISSING` statuses and per-piece `None` lines.
- If a node has no source at all, its quotations become `UNRESOLVED`, but `unresolved_sources` remains empty because there were no refs to fail.

## Topics to Explore

- [file] `tests/test_check_quotes.py` — Concrete cases for quote pairing, ellipses, pinned lines, word boundaries, and status precedence.
- [function] `reasons/check_stale.py:resolve_source_path` — How source references are resolved across repos, database directories, and agent metadata.
- [file] `reasons/network.py` — The node model consumed here: `text`, `source`, `metadata`, `truth_value`, and `repos`.
- [file] `reasons/api.py` — How `check_quotes` is exposed to callers and what arguments are passed from the API layer.
- [general] `pinned-line-precedence` — Explore the interaction between source refs like `file.md:12-20` and `metadata["pinned_lines"]`.

## Beliefs

- `default-min-length-is-12` — `DEFAULT_MIN_LENGTH` is 12, and `check_quotes` raises `ValueError` for `min_length < 1`.
- `quote-matching-is-literal` — Quotations are matched case-sensitively after whitespace collapse; no model or fuzzy matching is used.
- `ellipsis-pieces-are-order-constrained` — Ellipsis-split pieces are searched sequentially and non-overlapping, each after the previous found piece.
- `unresolved-requires-no-resolved-source` — A quotation receives `UNRESOLVED` only when the node has zero resolved source files; if at least one source resolves, a non-match is `MISSING`.
- `best-source-status-priority` — Among multiple resolved sources, status priority is `FOUND` < `FOUND ELSEWHERE` < `MISSING`; ties keep the first resolved source.
