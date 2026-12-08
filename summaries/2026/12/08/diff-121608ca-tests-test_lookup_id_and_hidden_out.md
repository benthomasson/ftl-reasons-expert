---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_lookup_id_and_hidden_out.py (121608ca)

Relevant — the current test file still contains the added `mixed` fixture and `TestHiddenOutNote`, and current production code still exposes `out_hidden` in `api.search`/`api.lookup` and `_print_out_hidden` in the CLI.

## Beliefs

- `search-lookup-report-hidden-out-on-stderr` — `search` and `lookup` emit `N matching node(s) are OUT; add --show-out` on stderr when OUT beliefs match but are omitted by default, using singular/plural wording.
- `hidden-out-note-preserves-stdout` — The OUT-hidden warning is written only to stderr; stdout remains the normal command output and JSON output stays parseable.
- `out-hidden-api-collects-omitted-out-ids` — `api.search` and `api.lookup` accept an optional `out_hidden` list and append the IDs of matching OUT nodes that would have been included with `include_out=True`.
- `hidden-out-count-respects-filters` — The hidden OUT count only includes nodes that pass the other active filters, so nodes excluded by `--visible-to`, namespace, or tag filtering are not disclosed in the warning.
- `meaningless-queries-suppress-out-hidden-count` — Queries without meaningful search terms suppress the hidden-OUT count, except regex search, because such queries would otherwise match/count every node.

## Belief Maintenance Signals

- `search-lookup-silently-exclude-out` — May be outdated: search/lookup still exclude OUT by default, but they now explicitly report the number of omitted OUT matches on stderr.
- `cli-search-lookup-only-use-stdout` — May be outdated: these commands now write a diagnostic to stderr in addition to their normal stdout result.
- `api-search-lookup-signatures` — Needs updating: both API functions gained an optional `out_hidden: list[str] | None` parameter with a documented contract.
- `out-filtering-and-pagination-order` — Needs alignment: hidden OUT IDs are collected after namespace/visibility/tag filtering but before final pagination/20-row cut, so the count should match what `--show-out` would reveal under those same filters.
