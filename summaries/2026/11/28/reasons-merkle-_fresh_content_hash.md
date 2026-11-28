---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Function: _fresh_content_hash in reasons/merkle.py

# `_fresh_content_hash`

## Purpose

`_fresh_content_hash` computes the Merkle content hash for a single justification using the **current text-derived hash** of the owning node plus the **current recursive Merkle hashes** of that justification’s antecedents.

It exists so that justification hashes can be recomputed from live graph state rather than trusting stored hashes. This is what makes mutations anywhere in the justification chain detectable during verification.

## Contract

### Preconditions

- `text_hash` should be the SHA-256 hex digest of the owning node’s current text.
- `justification` should expose an iterable `antecedents` attribute, typically node IDs.
- `net.nodes` should be a mapping from node ID to node objects.
- `cache` should be a mutable dict keyed by node ID, scoped to the current graph/text state.
- `visiting` should be a mutable set used by `_fresh_merkle_hash` for cycle handling.

### Postconditions

- Returns a lowercase SHA-256 hex digest string.
- Does **not** assign the result to `justification.content_hash`.
- Does **not** mutate `net` or `justification`.
- May populate `cache` with Merkle hashes for antecedent nodes via `_fresh_merkle_hash`.
- May add node IDs to `visiting` via `_fresh_merkle_hash`.

### Invariants

- Antecedent order does not matter: antecedent Merkle hashes are sorted before hashing.
- Duplicate antecedents are preserved and therefore affect the hash.
- Antecedents missing from `net.nodes` are silently ignored.
- The hash is deterministic for the same current text, same reachable graph, same `text_hash`, and same cache state.

### Assumptions not enforced by the type system

- `text_hash` is not validated; any string is accepted, but callers are expected to pass the current text hash.
- `justification.antecedents` is expected to contain hashable node IDs. Unhashable entries raise `TypeError`.
- `cache` must not contain stale Merkle hashes from a different graph/text state.
- The graph is expected to be acyclic. Cycles are not rejected; `_fresh_merkle_hash` substitutes `sha256("")` on a back-edge, which can make cyclic hashes depend on the entry point.
- `justification` is not checked to belong to the node whose `text_hash` was passed.

## Parameters

- `text_hash: str` — SHA-256 hex digest of the owning node’s current text. This function does not recompute it.
- `justification` — Object with an `antecedents` iterable, typically node IDs. It may have other attributes, but this function only reads `antecedents`.
- `net` — Graph-like object with a `.nodes` mapping. Missing antecedent IDs are skipped.
- `cache: dict` — Shared memoization table for node Merkle hashes. Mutated indirectly through `_fresh_merkle_hash`.
- `visiting: set` — Shared set used by `_fresh_merkle_hash` to detect recursive re-entry. Mutated indirectly.

## Return Value

Returns a `str` containing the SHA-256 hex digest of the constructed content string.

Under normal operation this is a 64-character lowercase hex string. The function does not return `None` and does not return error objects. Any malformed input raises an exception rather than returning an error.

## Algorithm

1. Iterate over `justification.antecedents`.
2. Keep only antecedents whose ID exists in `net.nodes`.
3. For each kept antecedent, call `_fresh_merkle_hash(a, net, cache, visiting)` to compute its Merkle hash from current text.
4. Sort the resulting antecedent hash strings lexicographically.
5. Build the content string:
   - If there are antecedent hashes: `text_hash + "|" + "|".join(ant_hashes)`
   - Otherwise: just `text_hash`
6. UTF-8 encode that string.
7. Return `hashlib.sha256(...).hexdigest()`.

The conditional is effectively:

```python
parts = (
    text_hash + "|" + "|".join(ant_hashes)
    if ant_hashes
    else text_hash
)
```

So an empty or fully-filtered antecedent list reduces the content hash to `sha256(text_hash)`.

## Side Effects

- Calls `_fresh_merkle_hash`, which may mutate the shared `cache` by storing Merkle hashes for antecedent nodes.
- Calls `_fresh_merkle_hash`, which may add node IDs to `visiting`.
- Does not write I/O.
- Does not update stored hashes on the node or justification.
- Does not modify `net.nodes` or `justification.antecedents`.

## Error Handling

There is no explicit error handling. Exceptions propagate.

Possible exceptions include:

- `AttributeError` if `justification.antecedents` is missing or if node objects lack expected attributes during recursive traversal.
- `TypeError` if `cache` or `visiting` are invalid, or if an antecedent ID is unhashable in `if a in net.nodes`.
- `RecursionError` for very deep chains.
- `KeyError` is generally avoided for missing antecedents because of the `if a in net.nodes` filter, but `_fresh_merkle_hash` assumes filtered IDs are present.

Missing antecedents are not treated as errors; they are silently omitted. That is a semantic choice, not an exception path.

## Usage Patterns

`_fresh_content_hash` is an internal helper typically called by:

- `_fresh_merkle_hash` when a node has a supporting justification.
- `compute_content_hash`, which computes `text_hash` from `node.text` and then delegates here.
- `verify_justification` indirectly through `compute_content_hash`.
- `backfill_hashes` indirectly through `compute_content_hash`.

Callers should generally pass a fresh cache scoped to the current graph/text state. For verification, the returned hash is compared against `justification.content_hash`. For backfilling, the caller assigns the returned hash to `justification.content_hash`.

## Dependencies

- Standard library `hashlib`.
- Internal `_fresh_merkle_hash`.
- Through `_fresh_merkle_hash`, indirectly `compute_text_hash`.

## Topics to Explore

- [function] `reasons/merkle.py:_fresh_merkle_hash` — Recursive node-level Merkle hashing and cycle handling that `_fresh_content_hash` depends on.
- [function] `reasons/merkle.py:compute_content_hash` — Public wrapper that computes `text_hash` before calling `_fresh_content_hash`.
- [function] `reasons/merkle.py:verify_justification` — Shows how content hashes are recomputed and compared during verification.
- [file] `tests/test_merkle.py` — Tests likely cover ordering, mutation detection, missing hashes, and chain integrity.
- [general] `merkle-cycle-handling` — Explore the implications of using `sha256("")` on back-edges and why acyclic graphs are assumed.

## Beliefs

- `content-hash-sorts-antecedent-hashes` — `_fresh_content_hash` sorts antecedent Merkle hashes before hashing, making the content hash independent of antecedent order.
- `missing-antecedents-are-ignored` — Antecedent IDs not present in `net.nodes` are silently omitted from the content hash.
- `content-hash-trusts-caller-text-hash` — The function does not recompute or validate `text_hash`; callers must pass the hash of the node’s current text.
- `content-hash-mutates-cache-and-visiting` — Recursive calls populate the shared `cache` and add node IDs to `visiting`.
- `content-hash-does-not-store-result` — `_fresh_content_hash` returns the hash but never assigns it to `justification.content_hash`.
