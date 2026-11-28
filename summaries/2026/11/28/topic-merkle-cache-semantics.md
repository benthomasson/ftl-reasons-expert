---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Why reusing a cached hash after graph mutation can produce stale results, and how cache invalidation should be handled.

## Why reusing a cached hash after graph mutation can produce stale results

Merkle hashes in this codebase are **recursive over current graph state**:

- `compute_text_hash` hashes the node’s current text.
- `_fresh_merkle_hash` computes a node’s Merkle hash from its current text and, when it has a supporting justification, from the content hash of that justification.
- `_fresh_content_hash` hashes `text_hash + "|" + sorted(antecedent_merkle_hashes)`.

That means any mutation to a node’s text, its justifications, its antecedents, its `supporting_justification`, or the set of nodes can change the correct hash for that node and every ancestor that depends on it.

The stale-result bug comes from the memoization cache in `reasons/merkle.py`:

- `_fresh_merkle_hash` checks `if node_id in cache: return cache[node_id]` before recomputing anything. See around `reasons/merkle.py:19-20`.
- It stores results in `cache[node_id] = result` around `reasons/merkle.py:37`.
- The cache key is **only `node_id`**. It does not include text, justification structure, antecedent hashes, supporting-justification index, or a mutation version.

So if a node’s text or dependency structure changes after its entry has been placed in the same `cache` dict, a later lookup returns the old Merkle hash. Because parent hashes are built from child hashes, one stale cache entry propagates stale results to every ancestor computed through that cache.

Example failure mode:

1. Compute `_fresh_merkle_hash("A", net, cache, visiting)`.
2. `cache["A"]` now contains a hash based on A’s old text and antecedents.
3. Mutate `net.nodes["A"].text` or add/remove a justification/antecedent.
4. Compute a dependent node that references A using the **same** `cache`.
5. `_fresh_merkle_hash("A", ...)` hits `cache["A"]` and returns the old hash.
6. The dependent’s computed content hash is stale even though the graph has changed.

The module’s docstring says `_fresh_merkle_hash` computes from current text and “never uses stored hashes,” but that is only true if the passed `cache` is scoped to a single unchanged traversal. The function does use cached computed hashes.

There are two related cache-like layers:

### 1. Merkle memoization cache

`compute_merkle_hash` and `compute_content_hash` create a fresh cache when `cache=None`, so a default call is safe:

- `compute_merkle_hash` creates `cache = {}` around `reasons/merkle.py:52-56`.
- `compute_content_hash` creates `cache = {}` around `reasons/merkle.py:59-67`.

But callers can pass a shared cache. `verify_all` creates one `cache = {}` for the whole verification pass around `reasons/merkle.py:110-127`. That is safe while the graph is not being mutated during verification, because verification intentionally compares stored hashes against freshly recomputed current hashes. But it would be unsafe if the graph were mutated mid-pass or if the cache were reused across separate verification/mutation operations.

`backfill_hashes` also creates one cache for the whole network around `reasons/merkle.py:130-146`. It does not mutate node text, so it is generally safe during the backfill itself. However, `backfill_hashes` only fills hashes when `node.text_hash` or `j.content_hash` is falsy. It does **not** invalidate or overwrite existing hashes. So it is not a repair mechanism after mutation; it only fills missing hashes.

### 2. Persisted node/justification hashes

`node.text_hash` and `justification.content_hash` are snapshots. They are persisted by `Storage.save` and loaded by `Storage.load` in `reasons/storage.py`.

Tests such as `tests/test_merkle.py:test_verify_chain_mutation` and `test_verify_text_mutation` show the intended behavior: after a mutation, `check_integrity` recomputes hashes from current text and detects mismatches. Stored hashes are assertions to verify, not inputs to trust. Reusing a stored `content_hash` after mutation without recomputing would produce a stale result.

### 3. In-memory `Network` cache

The API also caches whole `Network` objects by DB path via `_network_cache` and `_with_network`, as described by `tests/test_network_cache.py`. The tests show the intended invalidation rules:

- read paths may reuse the cached network,
- write contexts load fresh and update the cache only after successful writes,
- write exceptions must not poison the cache,
- external DB modifications invalidate by mtime,
- what-if operations mutate a copy, not the cached network.

If a cached `Network` object is mutated directly or reused after the DB changed without invalidation, reads can return stale graph state. The observation payload does not include `reasons/api.py`, so the exact `_with_network` implementation is not visible; only the behavioral tests are available.

## How cache invalidation should be handled

1. **Scope Merkle memoization caches to one unchanged computation.**
   - Prefer the default `cache=None` behavior in `compute_merkle_hash` and `compute_content_hash`.
   - Do not reuse the same cache dict across graph mutations.
   - If a shared cache is needed, give it a mutation epoch/version or key it by content fingerprint including text, justification structure, antecedents, outlist, and supporting-justification index.

2. **Invalidate transitively on mutation.**
   - If a node’s text changes, recompute its `text_hash`, its justifications’ `content_hash`, and the hashes of all transitive dependents that incorporate its Merkle hash.
   - If a justification changes, invalidate that node and all ancestors/dependents that include it.
   - If nodes are added/removed or antecedent/outlist edges change, invalidate affected nodes and dependents.
   - A simple safe approach is to blank affected hashes and then run a fresh backfill/verification pass, but `backfill_hashes` currently only fills missing hashes; it does not overwrite existing stale hashes.

3. **Treat stored hashes as verification assertions.**
   - `verify_all` already recomputes from current text with a fresh cache and compares against stored hashes. That is the correct read-only integrity path.
   - Do not use stored `content_hash` values as inputs when computing new Merkle roots after a mutation.

4. **Handle the network cache with write scopes and explicit invalidation.**
   - Load fresh inside `_with_network(db, write=True)`.
   - Update the cache only after the write/save succeeds.
   - Do not update the cache if the write context raises.
   - Invalidate when the DB file changes externally; the tests use mtime for this.
   - Clear or invalidate the cache on DB replacement/migration.
   - Use copies for speculative operations such as `what_if_retract` and `what_if_assert`.

## File/function references

- `reasons/merkle.py:_fresh_merkle_hash` — cache hit at around lines 19–20; cache write at around line 37.
- `reasons/merkle.py:_fresh_content_hash` — builds parent hash from sorted antecedent Merkle hashes around lines 41–49.
- `reasons/merkle.py:compute_content_hash` — fresh cache by default around lines 59–67.
- `reasons/merkle.py:verify_all` — creates one cache per verification pass around lines 110–127; intended for read-only verification.
- `reasons/merkle.py:backfill_hashes` — fills only missing hashes around lines 130–146; does not invalidate existing hashes.
- `reasons/network.py:add_node` — computes text/content hashes on creation.
- `reasons/network.py:add_justification` — computes content hash for a newly added justification.
- `reasons/storage.py:save` / `load` — persists and restores hashes as stored state.
- `tests/test_merkle.py:test_verify_chain_mutation` — demonstrates stale stored content hashes are detected by recomputation.
- `tests/test_network_cache.py` — documents expected network-cache invalidation for writes, exceptions, external modifications, and what-if operations.

Caveat: the observation payload does not provide line numbers for most files, and `reasons/api.py` itself is not included. The Merkle line references above are based on the returned `merkle.py` content; network-cache behavior is inferred from the tests.

## Topics to Explore

- [file] `reasons/api.py` — Contains `_with_network`, `_network_cache`, and `clear_network_cache`; inspect exact mtime-check and write-cache-update logic.
- [function] `reasons/merkle.py:backfill_hashes` — Understand why it only fills missing hashes and where a force-invalidation or recompute path should be added.
- [function] `reasons/network.py:add_justification` — Review the mutation path that computes a new `content_hash` without a shared cache.
- [file] `tests/test_network_cache.py` — Shows expected cache invalidation behavior for writes, exceptions, external DB changes, and what-if operations.
- [general] `transitive-dependent-hash-invalidation` — Design pattern for invalidating ancestor Merkle hashes after any node or edge mutation.

## Beliefs

- `merkle-cache-keyed-only-by-node-id` — `_fresh_merkle_hash` returns `cache[node_id]` before recomputing from current text.
- `verify-all-uses-fresh-cache` — `verify_all` creates a new `cache = {}` per call and recomputes current hashes for comparison.
- `backfill-hashes-skips-existing-hashes` — `backfill_hashes` only computes hashes when `node.text_hash` or `j.content_hash` is falsy.
- `stored-content-hash-includes-sorted-antecedent-merkle-hashes` — `_fresh_content_hash` hashes `text_hash` plus sorted antecedent Merkle hashes.
- `network-write-context-loads-fresh-network` — Tests specify that `_with_network(db, write=True)` bypasses the cached network and updates the cache only after a successful write.
