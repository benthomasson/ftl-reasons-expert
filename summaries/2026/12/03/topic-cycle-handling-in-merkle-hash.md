---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Worth exploring because active cycles return `compute_text_hash("")`, and `visiting` is never pruned.

## Explanation

The observation points at the cycle-breaking path in `reasons/merkle.py`.

- `compute_text_hash` is a plain SHA-256 of the node text at `reasons/merkle.py:12`.
- `_fresh_merkle_hash` checks the cache first, then checks `if node_id in visiting: return compute_text_hash("")` at `reasons/merkle.py:21-22`.
- It adds the node to `visiting` at line 23, but there is no corresponding `visiting.remove(node_id)` before returning.
- `_fresh_content_hash` walks antecedents at `reasons/merkle.py:41-46`, and `_fresh_merkle_hash` calls it for the supporting justification at line 32. So the recursion can go `node -> justification -> antecedent -> node`.

When a back-edge is hit, the code returns `sha256("")` instead of recursing. That prevents infinite recursion, but it substitutes a real, non-unique hash value: it is exactly the same value produced by a legitimate node whose text is the empty string. The resulting Merkle root is therefore a traversal-dependent truncation of the cycle, not a canonical hash for the cyclic graph.

The `visiting` set is per top-level computation because `compute_merkle_hash` / `compute_content_hash` pass a fresh `set()` into the recursion. But within that computation it is never pruned. Because the cache check happens before the `visiting` check, a completed node left in `visiting` returns its cached hash rather than the empty-string sentinel. So in normal acyclic DAG reconvergence, the lingering `visiting` entry does not necessarily trigger a false cycle guard. The code relies on the invariant that every node added to `visiting` is cached before returning. If that invariant is broken by an early return, a cache miss, or a future refactor, a previously visited node would be treated as an active cycle and produce `compute_text_hash("")`.

The cycle behavior is also order-sensitive when caches are shared. `verify_all` and `backfill_hashes` reuse a single cache across multiple nodes/justifications. For cyclic data, a cycle-truncated hash computed during one traversal can be reused or recomputed differently depending on traversal order. The test at `tests/test_merkle.py:193` artificially creates a cycle, but its docstring says it only verifies “doesn’t infinite-loop,” so it likely does not assert that cycle hashes are canonical, deterministic, or distinguishable from an empty-text antecedent.

## Topics to Explore

- [file] `reasons/merkle.py` — Inspect all return paths in `_fresh_merkle_hash` to confirm whether `visiting` is ever pruned or whether cache population is the only safeguard.
- [function] `reasons/merkle.py:_fresh_merkle_hash` — Trace exactly when the `visiting` guard fires versus when the cache short-circuits, especially for shared DAG antecedents.
- [function] `reasons/merkle.py:verify_all` — See how the shared cache propagates cycle-truncated hashes across multiple verification calls.
- [file] `tests/test_merkle.py` — Examine `test_cycle_safety` around line 193 to see what cycle behavior is actually asserted versus merely “no infinite loop.”
- [general] `cycle-hash-canonicalization` — Decide whether cyclic justifications should be rejected, canonicalized, or represented by a distinct sentinel instead of `sha256("")`.

## Beliefs

- `compute-text-hash-empty-is-cycle-sentinel` — `_fresh_merkle_hash` returns `compute_text_hash("")` when `node_id in visiting` at `reasons/merkle.py:21-22`.
- `visiting-set-is-not-pruned` — `_fresh_merkle_hash` calls `visiting.add(node_id)` at line 23 but never removes `node_id` before returning.
- `cache-check-precedes-visiting-guard` — Completed nodes return from `cache` before the `visiting` check, so lingering `visiting` entries do not trigger the sentinel once cached.
- `cycle-sentinel-is-not-unique` — The cycle sentinel equals the SHA-256 of an empty-text node, so a cycle back-edge is indistinguishable from an empty-text antecedent by hash alone.
- `verify-all-shares-cache` — `verify_all` creates one cache and reuses it across node and justification verification, so cycle-truncated hashes can propagate across checks.
