---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: reasons/cli.py (27dd08b8)

The diff is still relevant. The observations confirm `cmd_merge` exists in `reasons/cli.py` (line 2176 calls `api.merge_networks`) and `merge_networks` is present in `reasons/api.py` (lines 3820–4056). The `merge` subparser would still be present in `main()`. Test coverage for both the API function and the CLI command is present. The changes have not been superseded.

## Beliefs

- `merge-networks-implements-three-phase-merge` — Merging a remote `network.json` is a three-phase process: auto-accepting beliefs present on only one side, detecting conflicts (nodes on both sides that differ), then resolving conflicts according to the strategy flag.

- `merge-is-sqlite-only` — `merge_networks` raises `NotImplementedError` when `pg_conninfo` is provided, so the merge command only works with the SQLite backend despite the CLI accepting `**_backend_kwargs(args)`.

- `newest-strategy-uses-updated-at-timestamp` — The `newest` conflict-resolution strategy compares each node's `updated_at` timestamp and keeps `theirs` only when its timestamp is strictly greater than `ours`, otherwise keeps `ours`.

- `merge-dry-run-computes-but-does-not-persist` — With `dry_run=True`, `merge_networks` opens the network in read-only mode (`write=False`) yet still reports addition/conflict counts; no nodes are actually inserted (verified by `test_dry_run` confirming `added == 1` while the node cannot be fetched afterward).

- `topological-insertion-orders-new-beliefs` — Beliefs present only in `theirs` are inserted via a multi-pass topological sort that adds a node only after all of its antecedents/outlist dependencies (that exist in `theirs`) are present, so dependents never reference missing nodes.

## Belief Maintenance Signals

No existing beliefs were retrievable (the `reasons_search` step failed with "No reasons.db found"), so no specific belief IDs can be cited. Conceptually, any prior belief asserting that `merge`/sync is unsupported or that network reconciliation is read-only (via `sync-status`) should be revisited: this change establishes an active write path for merging, distinct from the read-only comparison performed by `cmd_sync_status`.
