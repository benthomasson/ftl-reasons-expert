---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Locate the actual `truth_cache` identifier or equivalent cache structure so its assignment paths can be audited directly.

## Where the cache lives

The direct `truth_cache` identifier is in `reasons/pg.py`. The search returned 16 references, all in that file, so there is no evidence in the observations of a `truth_cache` in `reasons/network.py`, `reasons/api.py`, or the `reasons_lib/network.py` shim.

The cache appears to be a plain dict used for truth-value lookups during PG dependency checks. Its assignment and mutation paths are:

### Rebindings / full replacements in `reasons/pg.py`

- Line 3071: `truth_cache = {}`
- Line 3148: `truth_cache = {}`
- Line 3501: `truth_cache = {}`
- Line 3508: `truth_cache = {r[0]: r[1] for r in cur.fetchall()}`
- Line 3536: `truth_cache = {r[0]: r[1] for r in cur.fetchall()}`

These are the five matches from `find_truth_cache_assignments`. They replace the whole dictionary, so any previous contents are discarded at those points. Lines 3508 and 3536 are especially important because they load the entire cache from `cur.fetchall()`.

### Key-level writes / mutations in `reasons/pg.py`

These are not matched by `truth_cache\s*=` because they are subscript assignments:

- Line 3079: `truth_cache[row[0]] = row[1]`
- Line 3113: `truth_cache[dep_id] = new_tv`
- Line 3156: `truth_cache[row[0]] = row[1]`

So an audit must include both the five rebinding assignments and these three key writes.

### Read paths in `reasons/pg.py`

The cache is read through `.get(...)` with a default of `"OUT"`:

- Line 3097: `truth_cache.get(a, "OUT") == "IN" for a in ants`
- Line 3100: `truth_cache.get(o, "OUT") == "OUT" for o in outs`
- Line 3159: `inlist_ok = all(truth_cache.get(a, "OUT") == "IN" for a in ants)`
- Line 3160: `outlist_ok = all(truth_cache.get(o, "OUT") == "OUT" for o in outs)`
- Line 3510: `failed = [a for a in ants if truth_cache.get(a, "OUT") == "OUT"]`
- Line 3511: `violated = [o for o in outs if truth_cache.get(o, "OUT") == "IN"]`
- Line 3538: `inlist_ok = all(truth_cache.get(a, "OUT") == "IN" for a in antecedents)`
- Line 3539: `outlist_ok = all(truth_cache.get(o, "OUT") == "OUT" for o in outlist)`

A missing key therefore defaults to `"OUT"`, which is an important semantic to verify against expected TMS behavior.

## Equivalent cache structures elsewhere

The observations show several other caches, but they are not the same `truth_cache`:

- `_network_cache` in `reasons/api.py` is the closest equivalent persistent cache structure for `Network` objects. It is read at `reasons/api.py:130` via `cached = _network_cache.get(db_path)`. `tests/test_network_cache.py` imports `_network_cache`, `_with_network`, and `clear_network_cache`, and asserts behavior such as:
  - cache is keyed by `db_path`
  - external DB modification invalidates via mtime
  - write contexts load fresh networks
  - failed writes do not poison the cache
  - `what_if_retract` and `what_if_assert` mutate copies, not the cached original

  However, the actual definition/assignment of `_network_cache` is not included in the observations. Only the read at `reasons/api.py:130` and the test imports are visible. A direct audit should search `reasons/api.py` for `_network_cache =` and inspect `clear_network_cache` / `_with_network`.

- `reasons/cluster.py:41` contains `self._cache = {}`, which is a `ClusterCache`-internal cache, not a truth-value cache.
- `reasons/merkle.py:55`, `65`, `114`, and `134` contain local `cache = {}` assignments for Merkle hash computation.
- `reasons_lib/network.py` is only a re-export shim: `from reasons.network import *`, so it does not define a cache.
- `reasons/network.py` contains the core `Network` implementation, but the `truth_cache` search did not return matches there. Truth values in that module are represented through node fields and propagation methods such as `add_node`, `retract`, `assert_node`, and `_compute_truth`.

## What is still missing for a complete direct audit

The observations are enough to locate the direct `truth_cache` assignment and mutation points, but not enough to fully explain their scope and lifetime. Missing context:

- The enclosing function names and scopes for `reasons/pg.py` lines 3071–3160 and 3501–3539.
- The exact SQL queries feeding `row[0]`, `row[1]`, and `cur.fetchall()` at lines 3079, 3156, 3508, and 3536.
- Whether each `truth_cache` is local to a function call or shared across calls.
- The definition and all assignment/invalidation paths for `_network_cache` in `reasons/api.py`.
- Confirmation that no other files contain `truth_cache` beyond the reported search results.

## Topics to Explore

- [file] `reasons/pg.py` — Inspect the full functions containing lines 3071–3160 and 3501–3539 to determine the scope, lifetime, and call sites of each `truth_cache` instance.
- [general] `truth-cache-assignment-audit` — Trace every rebinding, key write, and `.get` read of `truth_cache` to verify that missing keys defaulting to `"OUT"` is intentional and that stale values cannot leak between checks.
- [file] `reasons/api.py` — Find the actual definition/assignment of `_network_cache` and inspect `_with_network` and `clear_network_cache` to audit the equivalent Network cache structure.
- [file] `tests/test_network_cache.py` — Use the tests as the behavioral contract for `_network_cache`, especially mtime invalidation, write-fresh loading, cache clearing, and copy-on-write what-if operations.
- [file] `reasons/network.py` — Compare the PG `truth_cache` lookup behavior against the core TMS propagation logic in `Network` to confirm truth-value semantics.

## Beliefs

- `truth-cache-is-in-reasons-pg` — The `truth_cache` search returned 16 matches, all in `reasons/pg.py`.
- `truth-cache-has-five-rebinding-assignments` — `truth_cache` is rebound at `reasons/pg.py` lines 3071, 3148, 3501, 3508, and 3536.
- `truth-cache-mutates-by-key` — `truth_cache` receives key writes at `reasons/pg.py` lines 3079, 3113, and 3156.
- `truth-cache-reads-default-to-out` — All observed `truth_cache.get(...)` reads use `"OUT"` as the missing-key default.
- `network-cache-is-keyed-by-db-path` — `_network_cache` is read with `db_path` in `reasons/api.py:130`, and `tests/test_network_cache.py` asserts membership via `db in _network_cache`.
