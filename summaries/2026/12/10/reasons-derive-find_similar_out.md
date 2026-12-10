---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: find_similar_out in reasons/derive.py

## `find_similar_out`

### Purpose
`find_similar_out` scans the belief network for **OUT** nodes whose IDs are token-similar to a proposed belief ID. It exists as a guard against re-proposing a belief that resembles something already retracted/OUT, which would otherwise resurrect or duplicate a previously invalidated conclusion.

It is used by `validate_proposals` before a proposal is accepted.

### Contract
- **Preconditions**
  - `proposal_id` is expected to be a string ID.
  - `nodes` is expected to be a mapping of `node_id -> node_dict`.
  - Each node dict should support `.get("truth_value")`.
  - Node IDs are expected to be strings, typically kebab-case and optionally agent-namespaced with `:`.
- **Postconditions**
  - Returns a new list of `(out_id, similarity)` tuples.
  - Only nodes with `truth_value == "OUT"` are considered.
  - Only similarities `>= threshold` are included.
  - Result is sorted by similarity descending.
  - Does not mutate `nodes`.
- **Invariants**
  - Similarity is computed with token-set Jaccard over `_tokenize_id(...)`.
  - The comparison is ID-based only; text, label, justifications, and outlist metadata are ignored.
  - `truth_value` matching is exact and case-sensitive: only `"OUT"` qualifies.

### Parameters
- `proposal_id: str`
  - The proposed belief ID to compare against OUT node IDs.
  - Tokenized via `_tokenize_id`: lowercased, `:` replaced with `-`, then split on `-` into a set.
- `nodes: dict[str, dict]`
  - Full or filtered node mapping.
  - Each node value must expose `.get("truth_value")`.
  - Node keys are passed into `_tokenize_id`, so non-string keys will fail.
- `threshold: float = 0.5`
  - Inclusive similarity cutoff.
  - If `threshold <= 0`, all OUT nodes match because similarity is non-negative.
  - If `threshold > 1`, no nodes match.
  - `None` or non-numeric values can raise `TypeError`.

### Return Value
Returns:

```python
list[tuple[str, float]]
```

Each tuple is `(out_node_id, similarity)`, where:
- `out_node_id` is a key from `nodes`.
- `similarity` is the Jaccard score in `[0.0, 1.0]` under normal tokenization.
- The list is sorted by similarity descending.
- Returns `[]` when no OUT node meets the threshold.

Tie behavior is not explicitly specified; Python’s sort is stable, so equal similarities retain the iteration order of `nodes.items()`.

### Algorithm
1. Tokenize `proposal_id`:
   - lowercase
   - replace `":"` with `"-"`
   - split on `"-"`
   - convert to a set
2. Initialize `matches = []`.
3. Iterate over `nodes.items()`.
4. Skip any node whose `truth_value` is not exactly `"OUT"`.
5. Tokenize the OUT node ID with the same `_tokenize_id` logic.
6. Compute Jaccard similarity:
   - intersection size divided by union size
   - returns `0.0` if either token set is empty
7. If `sim >= threshold`, append `(nid, sim)`.
8. Sort matches by descending similarity using `key=lambda x: -x[1]`.
9. Return matches.

### Side Effects
None. The function:
- does not mutate `nodes`
- does not write files or databases
- does not call external services
- only sorts the local `matches` list in place before returning it

### Error Handling
There is no explicit error handling. Possible exceptions include:
- `AttributeError` if a node value is not dict-like and lacks `.get`.
- `AttributeError` if a node key is not a string and `_tokenize_id(nid)` calls `.lower()`.
- `TypeError` if `proposal_id` is not a string, if `threshold` is not comparable to a float, or if malformed node data is encountered.
- No exceptions are caught or converted into error values.

### Usage Patterns
The primary caller is `validate_proposals`:

```python
similar = find_similar_out(p["id"], nodes)
if similar:
    best_id, best_sim = similar[0]
    skipped.append(
        (p, f"similar to retracted belief: {best_id} ({best_sim:.0%} overlap)")
    )
    continue
```

Caller obligations:
- Pass a node mapping that includes OUT nodes if the caller wants OUT-similarity protection.
- Treat a non-empty result as a rejection signal.
- Use `similar[0]` for the best match, since the list is sorted descending.
- Do not rely on this function to detect exact duplicate IN nodes; `validate_proposals` handles exact existing IDs separately with `if p["id"] in nodes`.

Important behavioral nuance: this function only protects against similarity to **OUT** nodes. A proposed ID that is non-exactly similar to an existing **IN** node will not be flagged here.

### Dependencies
Internal dependencies in `reasons/derive.py`:
- `_tokenize_id(node_id)`
- `_jaccard(a, b)`

No external libraries or modules are used.

### Assumptions Not Enforced by Types
- `nodes` is assumed to be a dictionary-like mapping of string IDs to dict-like nodes.
- `truth_value` is assumed to be exactly `"OUT"` for retracted nodes; `"out"` or `"Out"` will not match.
- IDs are assumed to be reasonably kebab-case tokenizable. IDs using underscores, dots, or other separators may produce poor token overlap.
- Consecutive or trailing hyphens can introduce empty tokens due to `split("-")`, affecting Jaccard scores.
- Similarity is based only on ID tokens, not semantic text similarity, so it can both over-match and under-match.

## Topics to Explore
- [function] `reasons/derive.py:_tokenize_id` — Defines the exact tokenization behavior used for ID similarity.
- [function] `reasons/derive.py:_jaccard` — Shows how token-set overlap is converted into a similarity score.
- [function] `reasons/derive.py:validate_proposals` — Uses `find_similar_out` as a gate against re-proposing retracted beliefs.
- [file] `tests/test_derive.py` — Likely covers proposal validation and similarity checks.
- [general] `outlist-gating-semantics` — Explains how OUT truth values and GATE beliefs interact in the reasoning system.

## Beliefs
- `find-similar-out-filters-to-out-nodes` — Only nodes whose `truth_value` is exactly `"OUT"` are considered.
- `find-similar-out-uses-jaccard-id-similarity` — Similarity is token-set Jaccard over `_tokenize_id(proposal_id)` and `_tokenize_id(nid)`.
- `validate-proposals-uses-find-similar-out` — `validate_proposals` skips a proposal when `find_similar_out` returns any match, reporting the highest-similarity OUT node.
- `find-similar-out-does-not-mutate-nodes` — The function reads `nodes` and returns a new list without modifying node data or the mapping.
- `find-similar-out-threshold-is-inclusive` — A node is included when its similarity is greater than or equal to `threshold`.
