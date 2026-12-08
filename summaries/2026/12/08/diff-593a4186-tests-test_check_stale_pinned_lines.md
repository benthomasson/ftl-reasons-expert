---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: tests/test_check_stale_pinned_lines.py (593a4186)

Relevant. The added tests are present in the current file, and the observed `api.check_stale` / `check_stale` implementations still reflect the behavior described in the commit: `lines_moved` results are separated from stale results, moved nodes are reported with old/new line numbers, and unhashed/backfilled counts are returned.

The change establishes that a pinned-line node whose text moved is a distinct non-stale outcome from a node whose pinned text changed. This distinction propagates through the API response contract, CLI output, summary wording, and exit status.

## Beliefs

- `check-stale-separates-moved-from-stale` — `api.check_stale` returns results with reason `lines_moved` under the `moved` key and excludes them from both `stale` and `stale_count`.
- `moved-pinned-line-result-carries-old-and-new-locations` — A moved pinned-line result contains `old_lines`, `new_lines`, and `matches`, allowing the CLI to print the move and a re-pin command.
- `moved-pinned-nodes-are-not-auto-repinned` — Detecting `lines_moved` does not mutate the node’s `pinned_lines`; the user must explicitly re-pin the node.
- `check-stale-exit-status-depends-only-on-stale-nodes` — A `check-stale` run with only fresh or moved nodes exits 0; exit status 1 is reserved for actual stale nodes.
- `api-check-stale-reports-lines-hash-coverage` — `api.check_stale` returns `lines_unhashed` as the post-check count of pinned nodes without a lines hash, and `lines_backfilled` as the decrease in that count during the call.

## Belief Maintenance Signals

- `check-stale-stale-count-covers-all-non-fresh-results` — Superseded: `lines_moved` outcomes are now explicitly excluded from `stale_count`.
- `check-stale-exit-status-on-pinned-line-move` — Superseded: moving pinned text is now reported as non-stale and does not cause exit status 1.
- `pinned-lines-auto-update-on-move` — Invalidated: tests confirm moved nodes keep their original pin until the user re-pins them.
