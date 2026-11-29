---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: tests/test_api.py (27dd08b8)

## Relevance Check

The diff is **still relevant**. Although the current file is truncated before `TestMergeNetworks`, the observations confirm the exact tests from the diff exist in `tests/test_api.py` at matching line numbers (537, 555, 573, 584, 597, 611, 626, 641, 662, 681, 688), and the production caller `cmd_merge` in `reasons/cli.py:2176` still delegates to `api.merge_networks`. The `merge_networks` function is defined at `reasons/api.py:3820`. The change has not been reverted or superseded.

## Analysis

This commit ports a `merge` command from the `reasonsforge` codebase. The test diff reveals the API contract of `api.merge_networks`:

- **Signature**: `merge_networks(file_path, strategy=?, dry_run=False, db_path=?)` — takes a path to a "theirs" `network.json` and merges into the local `reasons.db`.
- **Strategies**: The tests demonstrate `ours`, `theirs`, and `newest` conflict resolution strategies. The commit message adds `interactive`. The `newest` strategy compares `updated_at` timestamps (tests `test_strategy_newest` / `test_strategy_newest_keeps_ours_when_newer`).
- **Return shape**: A dict with at least `added`, `conflicts`, `only_ours`, `conflict_details`, `resolved`, `kept_ours`, `kept_theirs`. `conflict_details` is a list of dicts with `id` and `fields` keys.
- **Dry-run semantics**: With `dry_run=True`, `added` is computed but nothing is written — `show_node` afterwards raises because the node was never persisted.
- **Error semantics**: Missing files raise `FileNotFoundError` (not a generic exception).
- **Insertion order**: `test_adds_dependent_beliefs_in_order` confirms new beliefs are inserted respecting dependency order (topological ordering cited in the commit message).
- **CLI**: `reasons/cli.py::cmd_merge` wraps `api.merge_networks` with `strategy`, `dry_run`, and file arguments.

## Beliefs

- `merge-networks-implements-multi-strategy` — `api.merge_networks` supports at least four conflict-resolution strategies: `ours`, `theirs`, `newest` (by `updated_at`), and `interactive`, selected via the `strategy` argument.
- `merge-networks-dry-run-does-not-persist` — Calling `api.merge_networks(..., dry_run=True)` returns computed `added`/conflict statistics but writes nothing to the database; nodes reported as added remain absent afterward.
- `merge-networks-result-includes-conflict-details` — The return dict of `api.merge_networks` includes a `conflict_details` list whose entries have `id` (node id) and `fields` (list of conflicting field names), plus counters `added`, `conflicts`, `only_ours`, `resolved`, `kept_ours`, `kept_theirs`.
- `merge-networks-raises-file-not-found` — `api.merge_networks` raises `FileNotFoundError` when the target `network.json` path does not exist, rather than returning an error dict.
- `merge-networks-inserts-in-topological-order` — New beliefs from the "theirs" network are inserted in topological order (dependencies before dependents) so that, e.g., a node whose `sl` references another newly-added node is created only after that dependency.

## Belief Maintenance Signals

The observations could not load an existing `reasons.db`, so no prior belief ids could be retrieved. Based on the interfaces touched, the following kinds of existing beliefs should be reviewed:

- A belief asserting the reasons API has no multi-source merge capability, or that `network.json` is a one-way export only — this commit adds round-trip merge semantics and invalidates such claims.
- A belief describing `reasons/cli.py`'s command surface without a `merge` subcommand (`cmd_merge`) — the CLI now exposes merge with `--strategy` and `--dry-run` options.
- Any belief about `sync_status` being the sole comparison between local DB and `network.json` — merge introduces a complementary, mutating counterpart and is worth linking as a related operation.
