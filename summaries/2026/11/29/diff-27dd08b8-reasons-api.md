---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: reasons/api.py (27dd08b8)

## Relevance Check

The diff is still present in the current code: `merge_networks` exists at `reasons/api.py:3820` and `_merge_add_node` at `reasons/api.py:4059`, with callers in `reasons/cli.py` (`cmd_merge`) and 11 tests in `tests/test_api.py`. Proceeding to extraction.

## Analysis

The change ports a battle-tested merge command from a sibling project (reasonsforge) into the `reasons/api.py` functional API. The design choices worth recording:

- **Why three-phase**: The merge deliberately separates *trivial additions* (only on one side) from *true conflicts* (present on both sides with different content). This lets the common case (fan-in of new beliefs) be automatic and only the ambiguous case require strategy selection.
- **Why topological insertion**: New beliefs from the remote file may reference antecedents/outlist nodes that also only exist in `theirs`. The multi-pass loop keeps re-trying pending nodes until all their *theirs-side* dependencies are already in the network, ensuring justifications never point at nodes that haven't been added yet. The final "no progress" pass force-adds the remainder, which handles cycles (justifications that mutually reference each other) by inserting them anyway — so the algorithm never deadlocks on malformed graphs.
- **Why interactive is a no-op on persistence**: `interactive` records `(conflict, None)` decisions, so the "apply conflict resolutions" loop skips every one (since `if not use_theirs: continue` treats `None` as falsy). All work is inside `if not dry_run`, so `interactive` and `dry_run` share the same effect: mutate the in-memory net for returns but don't persist. The caller is expected to read `conflict_details` and re-run with `ours`/`theirs`/`newest` (or edit manually).
- **What counts as a conflict**: Only `text`, `truth_value`, `justifications`, and `metadata` are compared. Critical fields like `source`, `date`, `created_at`, `verified_at`, `retracted_at`, `source_url`, `source_hash`, `text_hash` are copied over when adopting theirs but never *trigger* a conflict by themselves. Metadata keys starting with `_` are explicitly stripped from the snapshot, so internal/admin metadata doesn't generate false conflicts.
- **Timestamp comparison is strict**: `if theirs_ts > ours_ts` — so equal timestamps (including both empty strings, a common case for unset nodes) favor "ours". This makes the merge conservative: ties resolve in favor of the local network.
- **Dependents maintenance**: When adopting a theirs version of an existing node, the code detaches the node from its old antecedents'/outlists' `dependents` sets before replacing `justifications`, then re-attaches to the new ones. Otherwise stale dependents edges would leave the network in an inconsistent TMS state.
- **PostgreSQL backend is deliberately unsupported**: Unlike most api functions that route through `_pg_dispatch`, `merge_networks` raises `NotImplementedError` when `pg_conninfo` is supplied. This is an explicit scope boundary the porting effort chose not to close.

## Beliefs

- `merge-networks-requires-sqlite-backend` — `merge_networks` raises `NotImplementedError` when `pg_conninfo` is provided and does not route through `_pg_dispatch`, making it one of the few api functions PostgreSQL-incompatible.
- `merge-adds-theirs-only-nodes-in-topological-order` — New beliefs from the remote file are inserted in multi-pass dependency order (all theirs-side antecedents/outlist nodes must already exist), with a final force-add pass that resolves cycles rather than deadlocking.
- `merge-conflict-detection-covers-four-fields` — Only `text`, `truth_value`, `justifications`, and `metadata` are compared for conflict detection; other node fields (source, hashes, timestamps) are copied on adoption but never trigger a conflict.
- `merge-newest-strategy-keeps-local-on-tie-or-missing-timestamp` — The `newest` strategy uses strict `theirs_ts > ours_ts`, so equal, empty, or missing `updated_at` values always keep the local version.
- `merge-theirs-resolution-maintains-dependents-integrity` — When adopting the theirs version of an existing node, the code removes the node from its old antecedents'/outlists' `dependents` sets and re-adds it to the new ones, preserving TMS dependents invariants.
- `merge-ignores-internal-metadata-keys` — Keys in node `metadata` starting with `_` are stripped from the ours snapshot before diffing, so internal metadata changes never count as merge conflicts.

## Belief Maintenance Signals

- A belief like "all `reasons/api.py` public functions dispatch to the PostgreSQL backend via `_pg_dispatch` when `pg_conninfo` is set" — `merge_networks` is a deliberate counterexample that raises `NotImplementedError` instead.
- Any belief stating "`sync_status` is the sole mechanism for reconciling a `network.json` file with `reasons.db`" — `merge_networks` is now a separate write path that adds remote-only beliefs and resolves field conflicts, complementing (not replacing) `sync_status`.
- A belief about "node mutations in the TMS must keep `dependents` sets in sync with `justifications`" may need extending — the merge command honors it, but the interactive strategy can leave the on-disk network untouched, i.e., there's a code path where caller-side resolution is deferred entirely outside the module.
