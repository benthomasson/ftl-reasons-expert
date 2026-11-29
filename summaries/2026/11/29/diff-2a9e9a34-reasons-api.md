---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Diff: reasons/api.py (2a9e9a34)

## Relevance Check

The diff is still relevant. Both new functions (`get_stats`, `list_nogoods`) plus the added PG dispatch branches are present in the current `reasons/api.py`, and the other observation data confirms active callers in `reasons/cli.py` (`cmd_stats`, `cmd_list_nogoods`, the `"list-nogoods"` command registration) and test suites (`tests/test_api.py`, `tests/test_cli.py`). The surrounding `get_status`/`_pg_dispatch` bodies also match the diff context.

## Analysis

The change addresses a performance/ergonomics gap: `get_status` loads the whole network through `_with_network` (the cached `Storage.load()` path) and iterates every node in Python, which is expensive for a mere overview. The author chose a **direct-SQL** implementation for `get_stats` (commit message: "fast overview … no full network load"), touching only the `nodes`, `justifications`, and `nogoods` tables. Crucially it preserves the *semantic* definitions used by `get_status`:
- Premise = node with no justifications (SQL: `id NOT IN (SELECT DISTINCT node_id FROM justifications)`), and `derived_count = total - premise_count`.
- IN/OUT from `nodes.truth_value`, with `total = in + out`.

It also introduces a new concept not present in `get_status`: **blocked/blocker counts**, computed by loading justifications whose `outlist_json != '[]'`, filtering to nodes that are OUT, then checking whether any outlist entry is itself IN. So "blocked" means an OUT node whose defeat is actively held down by an IN blocker, and `blocker_count` is the distinct set of such IN nodes.

`list_nogoods` takes the opposite approach to `get_stats`: it uses the standard `_with_network` load and simply projects `Network.nogoods`, returning `id/nodes/discovered/resolution`. Both functions follow the module convention of branching to `_pg_dispatch` when `pg_conninfo` is supplied, so backend parity is preserved via `PgApi`.

One notable asymmetry worth capturing: `get_stats` deliberately *does not* report `challenged_count`, `superseded_count`, or `by_namespace` (which `get_status` does), so consumers wanting those must still call `get_status`.

## Beliefs

- `get-stats-bypasses-network-load` — `get_stats` queries the SQLite `nodes`, `justifications`, and `nogoods` tables directly instead of going through `_with_network`, so it avoids loading/deserializing the full `Network` (the faster, minimal-overview counterpart to `get_status`).
- `premise-count-requires-absent-justifications` — In `get_stats`, a node is a premise iff it appears in `nodes` but not in `SELECT DISTINCT node_id FROM justifications`; `derived_count` is then `total - premise_count`, matching `get_status`'s "no justifications ⇒ premise" invariant.
- `blocked-count-requires-in-outlist-entry` — `get_stats` counts a node as blocked only when it is not IN and at least one entry of one of its justifications' outlist is an IN node; `blocker_count` is the number of *distinct* IN nodes appearing in those active outlists.
- `stats-and-list-nogoods-dispatch-to-pg` — Both `get_stats` and `list_nogoods` forward to `PgApi` through `_pg_dispatch` when `pg_conninfo` is provided, keeping SQLite and PostgreSQL backends at feature parity for the new commands.
- `list-nogoods-loads-full-network` — Unlike `get_stats`, `list_nogoods` uses `_with_network` (full load, cached) and projects `id`, `nodes`, `discovered`, `resolution` from `Network.nogoods`.
- `get-stats-omits-challenged-superseded` — `get_stats` does not return `challenged_count`, `superseded_count`, or `by_namespace`; callers needing those counts must still use `get_status`.

## Belief Maintenance Signals

- `get-status-is-sole-status-provider` (or similar) — If any existing belief asserted that `get_status` is the only entry point for network counts, it is now weakened: `get_stats` provides an overlapping-but-not-identical count surface (IN/OUT/premise/derived/nogood/blocked/blocker) via raw SQL, so "use get_status for counts" should be split by which fields are needed.
- Beliefs about premise classification being computed in Python from `node.justifications` — The invariant is preserved, but there is now a second implementation (SQL-based `NOT IN justifications`) that must be kept in sync; any belief stating "premises are determined by iterating nodes in `get_status`" should be generalized to "premises are nodes with zero justifications, computed in both `get_status` (Python) and `get_stats` (SQL)."
- Beliefs about the `_with_network` cache being used for all read-only API calls — `get_stats` is now an intentional exception that skips the cache/full load; any belief asserting read-path uniformity should note this fast-path exception.
- Beliefs enumerating CLI commands (`init`, `add`, `list-gated`, `report-gated`, …) — The command set now includes `stats` and `list-nogoods`; any list-of-commands belief needs updating.
