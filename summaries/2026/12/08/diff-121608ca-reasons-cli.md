---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/cli.py (121608ca)

## Step 1: Relevance Check

**Relevant.** The current `reasons/cli.py` still contains all the added code: `out_hidden: list[str] = []` in both `cmd_search` and `cmd_lookup`, the `_print_out_hidden` helper, and the expanded `--show-out` help text. The `out_hidden` parameter also still exists in `reasons/api.py` (`_note_out_hidden` at line 3107, used at lines 3206–3207 and 3323–3324), and `tests/test_lookup_id_and_hidden_out.py` exercises it directly.

## Step 2: Beliefs

The change solves a silent-failure UX problem: `search` and `lookup` hide retracted (OUT) beliefs by default, so a query that matched a retracted belief printed "No results found." — indistinguishable from a query that matched nothing. The fix threads an *out-parameter* (`out_hidden`) through the API so the CLI can report the count while keeping `stdout` byte-identical for all formats. Critically, the counting is done on the *filtered* set, so the new stderr message cannot become a side channel that discloses nodes the caller isn't allowed to see.

## Beliefs

- `out-hidden-param-is-optional-and-backward-compatible` — `api.search` and `api.lookup` take `out_hidden: list[str] | None = None`; when `None`, no ids are collected, which is why existing callers in `ask.py`, `mcp_server.py`, and `repair.py` need no changes.
- `out-hidden-respects-other-filters` — Only OUT nodes that pass the namespace/visibility/tag filters are appended to `out_hidden`, so nodes hidden by `--visible-to` are never counted or disclosed via the stderr hint.
- `out-hidden-only-populated-when-include-out-is-false` — The API only fills `out_hidden` when `include_out` is `False` (see the `not include_out` guards in `reasons/api.py`), because when OUT nodes are already shown there is nothing hidden to report.
- `cli-out-hint-writes-to-stderr-not-stdout` — `_print_out_hidden` prints `"N matching node(s) ... OUT; add --show-out"` to `sys.stderr`, leaving stdout unchanged in every output format (markdown, json, minimal, names-only, full).
- `out-hidden-counts-deduplicated-by-set` — `_print_out_hidden` counts `len(set(out_hidden))`, so a node matching via both direct FTS and neighbor expansion is reported once.

## Belief Maintenance Signals

- `search-returns-no-results-when-only-out-matches` — This belief remains true for *stdout*, but is now incomplete: a matching OUT node additionally produces a stderr line and a non-empty `out_hidden` list. Any belief asserting "the CLI gives no indication when only OUT nodes matched" is invalidated.
- `search-and-lookup-have-no-hidden-node-visibility` — Invalidated: `api.search`/`api.lookup` now expose hidden-OUT ids to callers that opt in, which changes the API's observability contract.
- `show-out-flag-help-description` — The `--show-out` argparse help text for both `search` and `lookup` was rewritten to mention the stderr notice; any belief quoting the old one-liner help string is stale.
- `cli-output-is-parseable-without-side-channel` — Strengthened, not broken: the implementation deliberately keeps stdout unchanged and routes the hint to stderr, so machine consumers of stdout are unaffected.
