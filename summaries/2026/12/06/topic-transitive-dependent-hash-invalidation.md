---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Design pattern for invalidating ancestor Merkle hashes after any node or edge mutation.

## Design pattern: Merkle DAG with lazy, verification-time invalidation

The code in `reasons/merkle.py` does **not** eagerly invalidate or rewrite ancestor hashes after a mutation. Instead, it uses a **content-addressed Merkle DAG** where stored hashes are integrity assertions, and invalidation is detected lazily by recomputing the Merkle root from current graph state and comparing it to the stored value.

In other words: a mutation makes dependent stored hashes stale, and `verify_all`/`verify_justification` discover that staleness at verification time.

### How mutation propagation works

- `compute_text_hash` hashes a node’s current text.
- `_fresh_merkle_hash` computes a node’s Merkle hash from **current text and current justification data**, never from stored hashes. It explicitly recomputes `text_hash = compute_text_hash(node.text)` and then incorporates the supporting justification’s fresh content hash.
- `_fresh_content_hash` recursively computes antecedent Merkle hashes from current text, sorts them, and hashes the node’s text hash with them.
- Therefore:
  - A **node text mutation** changes that node’s fresh Merkle hash.
  - An **edge mutation** — changing antecedents, adding/removing justifications, or changing `supporting_justification` — changes the relevant fresh content hash and possibly the node’s Merkle hash.
  - Every node that transitively cites the mutated node will recompute to a different Merkle root, so its stored `content_hash` becomes stale.

`verify_justification` compares `j.content_hash` against `compute_content_hash(node, j, net, cache)` and returns a `"chain_mutation"` finding on mismatch. `verify_all` walks all nodes and all justifications and aggregates these findings.

This is demonstrated by `tests/test_merkle.py`:

- `test_merkle_transitive` mutates `c` and expects both `b` and `a` to be flagged because their justifications transitively depend on `c`.
- `test_verify_chain_mutation` mutates `p1` text and updates `p1.text_hash`, then expects `d1`’s justification hash to be stale.
- `test_multiple_justifications_each_hashed` confirms each justification gets its own content hash.

### What is not present

The observations do **not** show an eager invalidation pattern such as “walk reverse dependencies and clear/rewrite every ancestor’s `content_hash`.” In fact:

- `find_invalidation_code` found only unrelated hits such as `reasons/review_justifications.py:27` and `tests/test_network_cache.py:82`; no Merkle invalidation function is shown.
- `find_mutation_entrypoints` returned no matches, so the actual mutation/write path is not visible in the provided snapshot.
- `backfill_hashes` only fills **missing** hashes. It does not repair stale non-empty hashes:
  - `if not node.text_hash:` updates node text hashes.
  - `if not j.content_hash:` updates missing justification hashes.
  - Existing but stale hashes are skipped.

So the current design is: **detect stale hashes by fresh recomputation**, not **proactively invalidate ancestor hashes during mutation**.

If you wanted an eager invalidation design, you would need to add a reverse-dependency traversal or dirty-marking mechanism that finds all transitive dependents of the mutated node/edge and recomputes or clears their `content_hash` values in topological order. That code is not present in the observations.

## Topics to Explore

- [file] `reasons/merkle.py` — Contains the Merkle recomputation, verification, and backfill logic; inspect exact line-level implementation and cache behavior.
- [function] `reasons/merkle.py:verify_all` — Aggregates text and chain mutation findings by recomputing all stored hashes from current state.
- [function] `reasons/merkle.py:backfill_hashes` — Only fills missing hashes; it does not repair stale existing hashes after mutations.
- [general] `mutation-entrypoints` — The API/storage write path is not visible in the provided search results; inspect where `add_node`, `add_justification`, `update_node`, and `supersede_with_text` mutate graph state.
- [file] `tests/test_merkle.py` — Tests show transitive staleness detection, stale justification detection, and cycle safety.

## Beliefs

- `merkle-verification-recomputes-from-current-text` — `_fresh_merkle_hash` and `_fresh_content_hash` compute hashes from current node text and antecedents, not from stored hashes.
- `verify-all-detects-transitive-stale-justifications` — `verify_all` flags dependent justifications whose stored `content_hash` no longer matches the recursively recomputed Merkle root.
- `merkle-py-has-no-eager-invalidation-routine` — `reasons/merkle.py` contains verification and backfill logic but no explicit ancestor invalidation or dirty-marking function.
- `backfill-hashes-skips-existing-stale-hashes` — `backfill_hashes` updates only empty `text_hash` and `content_hash` fields, so it does not repair non-empty stale hashes.
- `merkle-cache-is-per-verification-call` — `verify_all` creates a fresh `cache` dict per call, so verification cannot be fooled by a persistent stale cache.
