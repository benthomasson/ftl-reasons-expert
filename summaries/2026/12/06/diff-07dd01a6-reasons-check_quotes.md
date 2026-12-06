---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Diff: reasons/check_quotes.py (07dd01a6)

## Relevance

The diff creates `reasons/check_quotes.py`, and that module still exists with the same public surface (`check_quotes`, the four statuses, `split_source_lines`, `parse_line_range`, `_FileIndex`, pinned-line handling) and the same CLI/API wiring (`reasons/cli.py:cmd_check_quotes`, `reasons/api.py:check_quotes`). The change is therefore still relevant — the `check-quotes` command it introduced is live in the codebase.

However, several details in the diff were later refined in the current file: straight `"` quotes are no longer in `_PAIRS` (they pair via a separate `_straight_spans` pass restricted to text outside typographic spans, with alnum/whitespace boundary heuristics), and piece matching is no longer independent per piece — the current code requires pieces to appear in order (`find_sequence`) and rejects matches inside words (`CollapsedText.find`). I'll capture the durable facts and flag the superseded specifics.

## Beliefs

- `check-quotes-is-literal-no-model` — `check_quotes` verifies quotations by literal, whitespace-collapsed substring search in source files and never calls a model; the extraction and matching logic is pure string/regex code.
- `check-quotes-reuses-resolve-source-path` — Quotation verification resolves source refs through `resolve_source_path` imported from `check_stale`, so it shares the repo-name/db-dir/agent resolution rules (and pinning semantics) with staleness detection.
- `quotation-status-has-four-values` — Every checked quotation is reported as exactly one of `FOUND`, `FOUND ELSEWHERE`, `MISSING`, or `UNRESOLVED`, matching the documented `STATUSES` tuple.
- `multiple-sources-pick-best-status` — When a node has several resolved sources, `check_quotes` computes a status per source and keeps the minimum under `_RANK` (`FOUND` < `FOUND ELSEWHERE` < `MISSING`), so a quotation found in any source is not reported MISSING.
- `pinned-lines-accepted-from-ref-suffix-or-metadata` — A pinned line range may be supplied either as a trailing `:N`/`:N-M` on the source ref (parsed by `split_source_lines` before resolution) or via `node.metadata["pinned_lines"]`/`pinned_lines` on an added source; only if the ref suffix form fails to resolve does the metadata pin get used.
- `pinned-search-precedes-whole-file-search` — Where a pin exists, the pinned line slice is searched first; a hit there yields `FOUND`, a hit only in the whole file yields `FOUND ELSEWHERE`, and no hit anywhere yields `MISSING`.

## Maintenance signals

- `straight-quotes-self-close-in-quotation-pairing` — Outdated: the diff's `_PAIRS` mapped `'"' → '"'`, making straight quotes self-closing and treated identically to typographic quotes. Current code removes `"` from `_PAIRS` and pairs straight quotes only in text outside typographic spans, ignoring marks that cannot open/close (inch marks, dangling quotes). Any belief describing straight quotes as a `_PAIRS` entry or as freely nestable must be updated.
- `each-ellipsis-piece-is-checked-independently` — Outdated: the diff's `_check_piece` searched each piece for the best status without ordering constraints. Current `_check_pieces`/`CollapsedText.find_sequence` require the pieces to appear in order, each after the previous one, and skip over not-found pieces when searching subsequent ones.
- `quotation-matching-is-pure-substring` — Outdated/narrowed: the diff matched raw collapsed substrings; current `CollapsedText.find` additionally requires non-alphanumeric boundaries where a piece starts/ends with a letter or digit, so matches inside words are rejected.
- `nested-quotations-are-returned-separately` — Confirm/refine: the diff stated a nested quotation "is part of its outer one and is not returned on its own"; current `extract_quotations` keeps only the outermost typographic spans plus straight spans in the gaps, which is the same invariant but now codified via `_typographic_spans` + `_straight_spans` — the belief likely still holds but its mechanism description should reference the newer helpers.
- `min-quotation-length-threshold` — Still valid but worth recording: `DEFAULT_MIN_LENGTH = 12` filters both whole quotations and individual ellipsis pieces; any belief about which quotations get checked must include this threshold.
