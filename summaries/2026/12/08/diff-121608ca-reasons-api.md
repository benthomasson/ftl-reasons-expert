---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (121608ca)

## Step 1: Relevance Check

Relevant. The current `reasons/api.py` still contains `_note_out_hidden`, the `out_hidden` parameters on both `lookup` and `search`, the `_filter` closure in `search`, and the `_find(True)`/`all_blocks` restructuring in `lookup`. `reasons/cli.py` still defines and calls `_print_out_hidden`, and `tests/test_lookup_id_and_hidden_out.py` exercises the behavior. The implementation has been refined since the diff (e.g., `lookup` now uses an `all_blocks`/`_find(with_out)` split rather than separate `blocks`/`out_blocks`, and `search` gained a `regex or re.search(r"\w", query)` guard), but the change's effects and intent are clearly still in force.

## Step 2: Extraction

The change addresses a silent-correctness problem: `search` and `lookup` hide OUT beliefs by default, so a query that only matched retracted beliefs returned "No results found." with no indication that matches existed. The fix threads a caller-supplied `out_hidden` list through the API, collects the IDs of OUT nodes that would have matched *after* the same namespace/visibility/tag filters, and has the CLI print a count to stderr (leaving stdout unchanged) so output formats remain stable. Access control is preserved deliberately: OUT nodes eliminated by `--visible-to` or tags are never counted, so the stderr message cannot leak the existence of filtered nodes. The design keeps the new capability opt-in (the list parameter is optional; `_note_out_hidden` no-ops on `None`) and SQLite-only (the PostgreSQL dispatch path was not extended).

## Beliefs

- `search-and-lookup-report-hidden-out-on-stderr` — Both `api.search` and `api.lookup` accept an optional `out_hidden` list; the CLI passes one in and `_print_out_hidden` reports "N matching node(s) are OUT; add --show-out" on stderr, never on stdout.
- `out-hidden-count-respects-access-filters` — Only OUT nodes passing namespace, `visible_to`, and tag filters are appended to `out_hidden`, so nodes hidden by `--visible-to` are never disclosed in the stderr count.
- `out-hidden-is-opt-in-via-caller-supplied-list` — `_note_out_hidden` extends the list only when it is not `None`; API callers that do not pass `out_hidden` see no change in behavior, and stdout output is unchanged by the feature.
- `search-out-hidden-ignores-wordless-queries` — `search` only records hidden OUT ids when `regex` is set or the query contains a word character, and `lookup` skips it when no term is at least two characters long, because such queries match every node.
- `search-filter-consolidation` — The `_filter` closure applies namespace, visibility, and tag filters in one place and is used both for remaining results and for the OUT-id set, ensuring the hidden count corresponds to the same filtered result set (recorded before `limit`/`offset` pagination).

## Belief Maintenance Signals

- `search-default-excludes-out-with-no-notice` — Previously, the invariant was that a query matching only OUT nodes returns "No results found." with no other signal. That behavior is preserved on stdout but now accompanied by a stderr note; any belief asserting "no indication of OUT matches" should be revised.
- `search-filter-order-with-early-returns` — An earlier belief about `search` applying namespace → visibility → tags with early `return "No results found."` is outdated; these checks are now a single `_filter` helper with one terminal no-results check.
- `lookup-blocks-built-excluding-out` — The older structure built one block list excluding OUT nodes; the current code builds `all_blocks` and selects via `_find(with_out)`, so any belief about how `lookup` prepares its corpus should be updated.
- `out-hidden-sqlite-only` — A new constraint worth recording: `out_hidden` is not forwarded to the PostgreSQL backend (`_pg_dispatch` calls omit it), so the feature's availability is backend-specific.
