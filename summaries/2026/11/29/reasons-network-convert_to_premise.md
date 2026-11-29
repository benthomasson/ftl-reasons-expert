---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: convert_to_premise in reasons/network.py

# `convert_to_premise` — `Network.convert_to_premise`

## Purpose

Turns an already‑derived node (one that is `IN` because its *justifications* succeed) into a **premise** — a node with no justifications that is `IN` on its own authority. It exists because Doyle‑style truth‑maintenance networks need a way to *demote justification structure to assumption* after import: a "Depends on:" edge that was only contextual (true *while investigating X*) may need to be promoted into a standalone assumption, so the node is no longer coupled to its former antecedents or its former outlist blockers.

This is the inverse counterpart of `challenge()` (which *adds* a justification to a premise) and of `add_justification()`.

---

## Contract

**Preconditions**
- `node_id` must exist in `self.nodes` (enforced — raises `KeyError`).
- The node may be a premise, a derived node with 1+ justifications, or a currently‑`OUT` node.

**Postconditions**
- `node.justifications == []`.
- `node.supporting_justification is None`.
- `node.truth_value == "IN"` (unconditional — even if the node was `OUT` before the call).
- The node has been removed from `dependents` of every node referenced in its *old* `antecedents` **and** *old* `outlist` sets.
- If the node was not already `IN`, its dependents have been recomputed via `_propagate()`.
- A log entry is appended with action `"convert-to-premise"`.

**Invariants preserved**
- `verify_dependents()` remains consistent: because the node's justifications were cleared, the bidirectional "expected dependents" derived from justifications no longer lists this node as depending on its former antecedents/outlist — and the explicit `discard` calls remove the *live* edge too.
- `X.dependents` is **not** cleared. Nodes that reference `X` (e.g. have `X` in their own outlist, or use `X` as an antecedent) still legitimately depend on `X`.

---

## Parameters

| Param | Type | Meaning | Edge cases |
|---|---|---|---|
| `node_id` | `str` | ID of the node to demote to a premise | Raises `KeyError` if not in `self.nodes`. Any ID is valid otherwise (premise, derived, IN, OUT). |

---

## Return Value

```python
{
  "node_id": str,                # same as the argument
  "old_justifications": int,     # len(node.justifications) BEFORE clearing
  "truth_value": str,            # always "IN" after this call
  "changed": list[str],          # IDs whose truth value changed
}
```

`changed` **includes** `node_id` only if the value *actually changed* (i.e. it was `"OUT"` before). If the node was already `"IN"`, `changed` will be `[]` even though the justifications were stripped — the caller should use `old_justifications` if they need to know whether anything was stripped.

---

## Algorithm (step by step)

1. **Existence check.** `if node_id not in self.nodes: raise KeyError(...)`.
2. **Snapshot.** `old_count = len(node.justifications)`.
3. **Detach from reverse index.** Iterate *current* justifications:
   - For each `ant_id` in `j.antecedents`: `self.nodes[ant_id].dependents.discard(node_id)`.
   - For each `out_id` in `j.outlist`: `self.nodes[out_id].dependents.discard(node_id)`.
   - Both are guarded with `if ... in self.nodes` — dangling references are silently skipped.
   - **Order matters:** this loop must run *before* the justifications are cleared; otherwise it would iterate over nothing.
4. **Erase justification data.** `node.justifications = []`; `node.supporting_justification = None`.
5. **Promote to `IN`.**
   - If `node.truth_value != "IN"`: set to `"IN"`, log `"convert-to-premise"` with value `"IN"`, append `node_id` to `changed`, then run `self._propagate(node_id)` and extend `changed` with the returned list.
   - Else (already `IN`): log `"convert-to-premise"` with value `"IN (unchanged)"`; do **not** propagate. Rationale: if the node was already `IN`, dependents already saw it as `IN`, so no scheduled flip can occur.
6. **Return** the summary dict.

---

## Side Effects

- Mutates `node.justifications`, `node.supporting_justification`, `node.truth_value`.
- Mutates `self.nodes[ant_id].dependents` and `self.nodes[out_id].dependents` for every former antecedent / outlist node.
- May mutate **other** nodes' `truth_value` and `supporting_justification` via `_propagate` → `_compute_truth`.
- Appends to `self.log` (one entry, possibly more from `_propagate`).
- **No** file I/O, network calls, or hash recomputation (see Topics).

---

## Error Handling

- **Enumeration:** raises `KeyError("Node '<id>' not found")` if the node is absent.
- **Best-effort cleanup:** dangling antecedent/outlist IDs are skipped silently via the `in self.nodes` checks — this is deliberate, matching how `add_node` populates `dependents`.
- **No return-value errors.** The function either returns a dict or raises.
- **Does not** catch errors thrown from `_propagate` or `_log`.

---

## Usage Patterns

- Typical usage: right after deserialization / import, when a CSV/JSON `Depends on:` column captured *contextual* dependency that the modeler decides should be a standalone fact rather than a derived one.
- Common idiom: `net.convert_to_premise("n42")` — the method is idempotent in the sense that calling it on an already‑premise node is safe (no `changed`, just re‑logs).
- **Caller obligations:**
  - If the caller wants to also push access‑tag propagation or update `updated_at`, they must call `_propagate_access_tags` / set the timestamp themselves — this method does neither.
  - If the caller wants the old justifications back, they must capture them *before* the call (only the count is returned).

---

## Dependencies

- `self.nodes` — `Node` objects (dict of ID → `Node`).
- `Node.justifications`, `Node.supporting_justification`, `Node.truth_value`, `Node.dependents`.
- `Justification.antecedents`, `Justification.outlist`.
- `Network._propagate` — BFS truth recomputation on dependents.
- `Network._log`.
- No direct dependency on `_compute_truth`, `recompute_all`, or `_justification_valid`, because the node's new value is decided structurally (`IN` unconditionally).

---

## Assumptions not enforced by the type system

- That `Node.dependents` is a `set` (uses `.discard`); a list would be silently wrong.
- That `Node.supporting_justification` is either `None` or an `int` index into `justifications` — the code sets it to `None` before clearing the list, avoiding a stale index.
- That `node_id` never legitimately self-references inside its own justifications in a way worth preserving — if it does, the method still clears everything, which may or may not be intended.
- That truth propagation only needs to happen when the node's `truth_value` *changes*. This is valid because `_compute_truth` for a premise returns the current value — so no side path exists by which a dependent would recompute differently if the value didn't change.
- That `content_hash` on this node and on the (now‑discarded) justifications does not need to be refreshed. Callers relying on Merkle provenance should rebuild hashes separately.

---

## Topics to Explore

- [function] `reasons/network.py:_propagate` — BFS recomputation of dependents; the only mechanism that makes downstream nodes follow the state flip
- [function] `reasons/network.py:verify_dependents` — the invariant checker this function must not break
- [function] `reasons/network.py:challenge` — the inverse operation (turns a premise into a justified node)
- [function] `reasons/network.py:_justification_valid` — the SL/CP rule that decides whether a dependent sees the new `IN` state as satisfying antecedents or violating outlists
- [general] `dependents-integrity-invariant` — how the `dependents` set is kept in sync across add/remove/supersede/convert; useful for auditing any new mutation method

## Beliefs

- `convert-to-premise-requires-existing-node` — Raises `KeyError` if `node_id` is not present in `self.nodes`
- `convert-to-premise-produces-empty-justifications` — After the call, `node.justifications` is `[]` and `node.supporting_justification` is `None`
- `convert-to-premise-causes-truth-value-IN` — Unconditionally sets `node.truth_value = "IN"`, regardless of prior value
- `convert-to-premise-propagates-only-if-truth-changed` — `_propagate` is invoked only when the pre-call truth value was not `"IN"`
- `convert-to-premise-discards-reverse-dependents-links` — Removes `node_id` from the `dependents` set of every former antecedent and outlist node
- `convert-to-premise-produces-changed-list` — Returns a `changed` list containing only IDs whose truth value actually flipped (so `node_id` is absent if it was already `IN`)
