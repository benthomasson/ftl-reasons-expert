---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: How `verify_dependents` is wired into save/load and mutation paths, since `_propagate` correctness depends entirely on this reverse index being clean.

# How `verify_dependents` is wired into save/load and mutation paths

## Short answer: it isn't — at least not in production code

The strongest signal in the observations is the grep result:

- `verify_dependents` has **zero non-test call sites**. Of the 12 hits, 1 is the definition (`reasons/network.py:44`) and 11 are in `tests/test_dependents_integrity.py`.
- There is **no hook** from `Storage.save()` (`reasons/storage.py`), `Storage.load()` (`reasons/storage.py`), `_with_network` (`reasons/api.py`), or any mutation method into `verify_dependents`.

So `verify_dependents` is **not a guard rail wired into the write path**. It is a **diagnostic / test oracle** that asserts the invariant held *after* an operation. The thing that actually keeps `_propagate` correct is:

1. **`_rebuild_dependents()`** on load, and
2. **incremental maintenance** inside each `Network` mutation, plus
3. **defensive skipping** inside `_propagate` when the index is dirty anyway.

Below is how each of those wiring points works.

## Save path: dependents are *not* persisted

`Storage.save()` (`reasons/storage.py`) clears and rewrites `nodes`, `justifications`, `nodogs`, `network_meta`, `propagation_log`, etc. It never reads `node.dependents`. The reverse index is treated as **derived state**, so it is simply not serialized.

Consequences:

- A corrupted in-memory index does **not** survive a save/load round-trip *as an index* — the next `load()` will rebuild it.
- However, `_propagate` uses `node.dependents` to decide which downstream nodes to re-evaluate. If the index was dirty during a write session, `_propagate` may have **skipped** a node that should have flipped. The stale `truth_value` **is** persisted by `save()` (`storage.py`, the `INSERT INTO nodes ... truth_value` loop). The rebuilt index on load will happily sit on top of those wrong truth values — and `verify_dependents()` will report clean.

## Load path: `_rebuild_dependents()` is the canonical repair

`Storage.load()` builds `Node` objects directly into `network.nodes[nid]`, bypassing `add_node` (the code comment says: *"Build nodes directly (bypass add_node to preserve exact state)"*). Because `add_node` is skipped, the usual "hook a new justification into its antecedents' `dependents` sets" side-effect never fires. So immediately after nodes are constructed, `load()` calls:

```python
network._rebuild_dependents()
```

This is the **only** production wiring point into the reverse index (from the observations). It:

- Clears every `Node.dependents` set and re-derives it from `justification.antecedents` **and** `justification.outlist` (see `tests/test_dependents_integrity.py::TestRebuildDependents::test_outlist_dependency` and `test_both_antecedent_and_outlist`).
- Is idempotent (`test_rebuild_idempotent`).
- Clears stale entries (`test_rebuild_clears_stale_entries`).

This is why `tests/test_dependents_integrity.py::TestStorageRoundTripDependents` passes: survive `save()` → `load()` → index is reconstructed from the justifications table.

## Mutation paths: incremental updates + `_propagate`

Each `Network` mutation method is expected to keep the set invariants in sync as it mutates `justifications`. The tests in `TestMutationPathIntegrity` (`tests/test_dependents_integrity.py`) assert `assert_clean(net)` (which calls `net.verify_dependents()`, line 24) immediately after each of:

- `add_node` with a justification
- `add_justification`
- `retract` / `assert_node`
- `supersede`
- `challenge` / `defend`
- `convert_to_premise`
- `add_nogood`
- `summarize`

Roughly half of these also fire `_propagate` on the affected nodes, per `find_propagate_usages`:

| network.py line | Triggered by |
|---|---|
| `178` | `retract` path |
| `201` | `assert_node` path |
| `485`, `529`, `608`, `693`, `749` | other mutations (supersede, challenge/defend, add justification, etc.) |

`_propagate` (defined at `reasons/network.py:927`) reads `node.dependents` to walk forward. If a mutation *forgets* to add/remove a dependent, `_propagate` will silently under- or over-propagate. The tests are the safety net — they would fail with a `"missing …"` or `"extra …"` error string from `verify_dependents()` (see `test_detects_missing_dependent` / `test_detects_extra_dependent`).

Two mutation helpers outside `Network` also touch the index and are covered by the same invariant:

- `_rewrite_dependents(net, old, new)` in `reasons/api.py` (used by deduplication) — exercised by `test_api_rewrite_dependents_stays_clean` and `test_api_rewrite_dependents_outlist`.
- `Network._propagate_access_tags` (`reasons/network.py:218`, called from 521) — a separate propagation pass.

## `_propagate` is defensive against a dirty index, but does not verify

`tests/test_dangling_dependents.py` shows the contract `_propagate` actually relies on:

- It tolerates ghosts — `net.nodes["a"].dependents.add("nonexistent")` does not raise (`TestDanglingDependentNoCrash`).
- It **warn-logs** each dangling ID (`action == "warn"`, `target == ghost`, `value` includes the parent node ID) — `TestDanglingDependentWarningLogs`.
- It **does not** include the ghost in `changed` and **does not** add it to `visited` — so if the ghost later becomes a real node, it isn't skipped (`test_dangling_does_not_enter_visited`).
- Valid dependents still propagate even when a ghost is interleaved (`test_valid_dependent_still_retracted`, `test_chain_with_dangling_in_middle`, `test_diamond_with_dangling`).

So `_propagate`'s correctness doesn't strictly require a *perfectly* clean index — it requires the index to be clean **in the forward direction** (no missing edges). Extra edges are survivable (they become warnings). Missing edges are silent data corruption, which is exactly what `verify_dependents` is designed to catch:

- "extra" dependents → detectable but non-fatal at propagate time
- "missing" dependents → not detectable at propagate time, only via `verify_dependents` or by noticing a downstream node didn't flip

## `verify_dependents` itself is read-only

Per `TestVerifyDependents::test_does_not_modify_state` (`tests/test_dependents_integrity.py:117–126`), `verify_dependents()` returns `list[str]` of human-readable errors and explicitly leaves the index untouched. Repair is always `_rebuild_dependents()` (`test_detect_and_repair_extra`, `test_detect_and_repair_missing`). So the pair is:

- `verify_dependents()` → **detect**, no side effects
- `_rebuild_dependents()` → **repair**, idempotent

Only `_rebuild_dependents()` is on the production load path; `verify_dependents()` is opt-in.

## The `_with_network` write-cache: a place where a dirty index can leak

`_with_network(db_path, write=True)` in `reasons/api.py`:

- Calls `self.store.save(self.network)` on clean `__exit__`.
- Then **puts that same `Network` object into `_network_cache`** (keyed on `(mtime, network)`).

Because `save()` doesn't serialize `dependents`, the object left in cache still carries whatever `dependents` sets it had at the end of the write. If a mutation had silently violated the invariant, subsequent read-only calls would reuse that dirty `Network` until the DB mtime changes (external writer) or `clear_network_cache()` is called. Nothing on that path calls `verify_dependents()` or `_rebuild_dependents()`.

This is the practical gap: **the invariant is enforced by construction + tests, not by runtime verification at save/load boundaries.**

## What the observations do not tell us

We can say *where* things are wired, but not *how the mutations populate the index*. Missing bodies:

- `Network.verify_dependents` body (`reasons/network.py:44`) — we know it returns `list[str]` and is read-only, but not exactly which invariants it checks (forward? reverse? dangling antecedents? self-loops?).
- `Network._rebuild_dependents` body — we can infer it clears and re-derives from inlist + outlist, but the exact traversal (does it use `justification.outlist` for all types, or only for SL?) isn't shown.
- `Network._propagate` body (`reasons/network.py:927`) — we infer it walks `node.dependents` with a `visited` set and warning log, but the worklist algorithm isn't visible.
- Each mutation method's in-memory maintenance of `dependents` (e.g., does `add_justification` iterate both `antecedents` and `outlist`?).
- Whether any CLI command or admin tool (`reasons/cli.py`) ever surfaces `verify_dependents` — from the usages list it appears not; `cmd_propagate` at `cli.py:872` is the import-agent propagator, not a verifier.

If you want to close the "missing edges silently break propagation" hole, the minimal change would be: call `_rebuild_dependents()` (or `verify_dependents()` and log) at the top of `save()`, or defend `_propagate` against missing edges the same way it defends against dangling ones.

## Topics to Explore

- [function] `reasons/network.py:verify_dependents` — The exact error-string contract (what counts as "extra" vs "missing", whether it validates dangling antecedents and self-loops).
- [function] `reasons/network.py:_rebuild_dependents` — Confirm whether it derives `dependents` from `outlist` for all justification types, and how it treats dangling antecedent IDs (`test_dangling_antecedent_reference`).
- [function] `reasons/network.py:_propagate` — The visited-set / worklist algorithm and the warning-log emission site; maps directly to the `tests/test_dangling_dependents.py` behavior.
- [function] `reasons/api.py:_with_network` — The write-cache refresh in `__exit__`, since it re-seats the mutated `Network` (and its `dependents`) into the cache without re-verifying.
- [file] `tests/test_dependents_integrity.py` — Enumerates the complete set of mutation paths that are expected to leave the index clean; use it as a checklist for any new `Network` mutator.

## Beliefs

- `verify-dependents-has-no-production-call-sites` — All 11 usages of `verify_dependents` outside its definition (`reasons/network.py:44`) live in `tests/test_dependents_integrity.py`; no save/load/mutation path invokes it.
- `dependents-not-persisted` — `Storage.save` never writes `Node.dependents`; the reverse index is purely derived state from `justifications.antecedents_json` and `outlist_json`.
- `load-requires-rebuild-dependents` — `Storage.load` must call `_rebuild_dependents()` because it constructs nodes directly into `Network.nodes` (bypassing `add_node`), so the index is never populated incrementally.
- `propagate-tolerates-dangling-dependents` — `_propagate` warns and skips IDs in `node.dependents` that are absent from `network.nodes`, and never adds them to `changed` or `visited`.
- `dirty-index-can-leak-via-write-cache` — `_with_network.__exit__` on a write stores the mutated `Network` (including its `dependents` sets) in `_network_cache`, so an unverified index survives for subsequent read-only calls until the DB mtime changes.
