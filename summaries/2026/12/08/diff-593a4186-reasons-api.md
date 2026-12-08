---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Diff: reasons/api.py (593a4186)

## Step 1: Relevance Check

The diff is **relevant**. The observations confirm the changed code is still present in the current codebase: `reasons/api.py` line 2784 imports `count_unhashed_pins`, and lines 2800/2804 call it for before/after counts — exactly matching the added lines in the diff. The `count_unhashed_pins` definition also exists at `reasons/check_stale.py:135`. None of this has been reverted or rewritten.

## Step 2: Extract Beliefs

The change refines the contract of `api.check_stale`. Previously all `_check` results were lumped into `stale`/`stale_count`. Now results carrying `reason == "lines_moved"` are split out into a separate `moved` list, so moved pins no longer inflate the stale count. The change also adds observability counters: how many pinned nodes still fall back to whole-file hashing (`lines_unhashed`) and how many lines hashes this call wrote (`lines_backfilled`, derived as the before/after delta of pin counting). This makes the "moved vs stale" distinction visible to callers (the CLI prints MOVED) while keeping exit status driven solely by truly stale nodes.

## Beliefs

- `check-stale-separates-moved-from-stale` — `api.check_stale` partitions `_check` results by `reason`: entries with `"lines_moved"` go into `"moved"`, all others into `"stale"`, and `stale_count` reflects only the stale list.

- `check-stale-result-shape-extends-with-moved-and-lines-counters` — `check_stale` returns a dict that now adds `"moved"` (list), `"lines_unhashed"` (int), and `"lines_backfilled"` (int) alongside the pre-existing `stale`/`checked`/`stale_count`/`upgraded`/`sha_bumped` keys.

- `lines-backfilled-is-computed-from-unhashed-pin-delta` — `lines_backfilled` is derived as `count_unhashed_pins(net)` before minus after the `_check` run, so it measures lines-hash backfill performed during that call (when `upgrade_hashes` or `git_aware` is active).

- `pinned-lines-node-is-stale-only-when-line-text-changed` — a node pinned to lines is reported stale only when its lines' text changed; if the same text now lives at different line numbers it is reported as `"lines_moved"` with `"old_lines"`, `"new_lines"`, and `"matches"` fields, not as stale.

- `count-unhashed-pins-counts-lines-pins-without-lines-hash` — `count_unhashed_pins(network)` in `reasons/check_stale.py` counts pinned nodes that still lack a lines hash and therefore get verified against the whole file.

- `check-stale-exit-status-depends-on-stale-only` — the check-stale command exits status 1 for stale nodes only; moved pins (and their `moved` count) are printed for information but do not affect exit status.

## Belief Maintenance Signals

No existing beliefs were found via search ("No results found" for `check_stale stale moved lines pin-lines`). However, any prior belief asserting that `check_stale` returns only `{stale, checked, stale_count, upgraded, sha_bumped}` — or that every non-fresh `_check` result appears in `stale` — is now outdated: the return contract has additional keys and `lines_moved` results are excluded from `stale`/`stale_count`.
