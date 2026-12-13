---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: Decide whether cyclic justifications should be rejected, canonicalized, or represented by a distinct sentinel instead of `sha256("")`.

## Current behavior

The codebase does **not** currently reject cyclic justifications, and it does **not** canonicalize them. It tolerates cycles by substituting `compute_text_hash("")` when recursion re-enters a node already in the `visiting` set:

- `reasons/merkle.py:17-38` — `_fresh_merkle_hash`
- Specifically `reasons/merkle.py:22`:

```python
if node_id in visiting:
    return compute_text_hash("")
```

`compute_text_hash` is defined at `reasons/merkle.py:12-14` as:

```python
return hashlib.sha256(text.encode("utf-8")).hexdigest()
```

So `compute_text_hash("")` is exactly `sha256("")`. The search for `sha256("")` returned zero direct matches because the call is hidden behind `compute_text_hash`.

Other cycle guards confirm that cycles are treated defensively rather than rejected:

- `reasons/derive.py:123` — `memo[node_id] = 0  # cycle guard` in `_get_depth`
- `reasons/api.py:3820` — same pattern in API depth computation
- `tests/test_merkle.py:193-194` — `test_cycle_safety` only verifies that verification does not infinite-loop on an artificial cycle

## Why `sha256("")` is not a valid sentinel

`sha256("")` is a real hash of empty text, not a distinct marker. The storage schema allows `nodes.text` to be `TEXT NOT NULL`, but there is no non-empty constraint visible in `reasons/storage.py`’s `SCHEMA`. Even if empty text were rejected elsewhere, using its hash as the cycle sentinel is semantically ambiguous.

More importantly, the current cycle handling is **not canonical**. In `reasons/merkle.py:43-47`, antecedent hashes are sorted, which canonicalizes sibling order in a DAG, but it does not canonicalize cycles. For a cycle `A -> B -> A`, starting at `A` and starting at `B` can produce different recursive hashes because the back-edge sentinel lands on a different node.

There is also a root-handling issue in `compute_content_hash` at `reasons/merkle.py:59-67`:

```python
return _fresh_content_hash(text_hash, justification, net, cache, set())
```

The root node is not inserted into `visiting` before recursing. For cyclic graphs, the same cycle can therefore be expanded differently depending on whether the node was reached as a root or as an antecedent. `verify_all` at `reasons/merkle.py:110-127` also uses a shared `cache`, so cycle hash results can depend on verification iteration order.

## Decision

**Cyclic justifications should be rejected at write/validation time.**

A justification graph used for Merkle hashing is expected to be a DAG. The current `sha256("")` behavior only prevents infinite recursion; it does not give cycles a stable identity, and it can make verification order-dependent. Rejecting cycles before persisting a justification’s `content_hash` keeps the Merkle model sound.

Recommended approach:

1. Validate that adding a justification would not create a cycle before persisting it.
2. Return a clear error from the add-justification/write path.
3. Keep the `_fresh_merkle_hash` guard only as a defensive fallback for corrupt or legacy data.
4. If that fallback remains, do **not** return `sha256("")`. Return a distinct, versioned sentinel or raise/report a `cycle` finding instead of producing a hash that looks valid.
5. If cycles ever become first-class, canonicalize by strongly connected components, not by a per-edge empty hash.

The observations do not include the exact `add_justification` implementation or save path, so the precise validation hook is not visible here. That write path should be inspected before implementing the rejection.

## Topics to Explore

- [file] `reasons/merkle.py` — Merkle hashing, cycle guard, and `compute_content_hash` root handling
- [function] `reasons/merkle.py:compute_content_hash` — Does not mark the root node as visiting before recursing
- [function] `reasons/merkle.py:verify_all` — Shared cache can make cyclic hash verification order-dependent
- [file] `tests/test_merkle.py` — `test_cycle_safety` only checks termination, not cycle validity or canonical hashes
- [general] `justification-write-validation` — Find the add-justification path where cycle rejection should be enforced

## Beliefs

- `merkle-cycle-guard-returns-empty-text-hash` — `_fresh_merkle_hash` returns `compute_text_hash("")`, equivalent to SHA-256 of the empty string, when it detects a node already in the `visiting` set.
- `compute-content-hash-does-not-mark-root-visiting` — `compute_content_hash` calls `_fresh_content_hash` with a fresh `set()`, so the root node is not initially treated as part of the recursion path.
- `verify-all-shares-one-cache` — `verify_all` passes a single cache across all node and justification checks, so cyclic hash results can depend on iteration order.
- `cycle-safety-test-checks-termination-only` — `tests/test_merkle.py:193` verifies that an artificial cycle does not infinite-loop, not that cyclic justifications are accepted or canonicalized.
- `storage-schema-does-not-forbid-empty-node-text` — The `nodes.text` column is `TEXT NOT NULL` without a non-empty check, so `sha256("")` can collide with a real empty-text hash.
