---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: tests/test_api.py (1a8388f8)

## Step 1: Relevance Check

**Relevant.** The observations confirm that `TestSyncStatus` exists in the current `tests/test_api.py` (lines ~700–762), and that `api.sync_status` (reasons/api.py:3795) and `cmd_sync_status` (reasons/cli.py:2229, registered as `"sync-status"` in the CLI dispatch table at line 4172) are present in the codebase. The diff's additions are still visible in the current code, so the change is not stale.

## Step 2: Extraction

The diff adds an integration-test class for the `sync-status` feature, which reveals the API contract:

- `api.sync_status(network_file, db_path=...)` takes a path to an exported network JSON and compares it against the live DB, returning a structured dict with four keys: `in_sync`, `new_in_db`, `only_in_file`, `changed`.
- `in_sync` is a derived invariant — true only when the three diff lists are empty.
- Diffs are computed by node ID: `new_in_db` = nodes the DB has but the file lacks; `only_in_file` = nodes the file has but the DB lacks.
- `changed` entries carry `id` plus a `field` discriminator. Only `text` and `truth_value` are exercised, indicating per-field comparison of those attributes (retraction state matters — a node retracted in DB but `IN` in the file surfaces as `truth_value` change).
- The test for `only_in_file` builds two DBs (full vs. partial) and exports from the full one, confirming the comparison is symmetric and independent of how the network file was produced (round-trip of `export_network`).

## Beliefs

- `sync-status-implements-diff` — `api.sync_status` implements a three-way diff (new_in_db, only_in_file, changed) between `reasons.db` and an exported `network.json`, returned as a dict with an `in_sync` boolean.
- `in-sync-requires-empty-diffs` — `in_sync` is true iff `new_in_db`, `only_in_file`, and `changed` are all empty; it is not a stored flag but derived from the diff lists.
- `changed-entries-carry-field` — Each entry in the `changed` list contains `id` and `field`; comparisons currently cover at least `text` and `truth_value`.
- `truth-value-changes-detect-retractions` — Node comparison includes `truth_value`, so a node retracted in the DB but still `IN` in the network file is reported as a `truth_value` change, not a removal or addition.
- `sync-status-exposed-via-cli` — The `sync-status` CLI subcommand (`cmd_sync_status` in reasons/cli.py) is backed by `api.sync_status` and is registered in the CLI dispatch table; the commit also introduces `--json` and `--short` output flags.

## Maintenance Signals

- Any belief enumerating the CLI subcommand set (e.g., a list of `reasons` commands) is now outdated — `sync-status` was added to the dispatch table at reasons/cli.py:4172.
- Any belief describing `export_network` as the only means to inspect a network JSON should be revised — `sync_status` now provides structured comparison against a live DB.
- Beliefs about the `tests/test_api.py` structure (class ordering near `TestListNogoods`/`TestListNegative`) may be affected since `TestSyncStatus` was inserted between them.
