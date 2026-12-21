---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Function: _propagate_access_tags in reasons/network.py

# `_propagate_access_tags`

## 1. Purpose

This is the **forward half of the access-tag machinery**. `access_tags` in node metadata behave like classification labels ("confidential", "internal", …). The design rule they enforce: *a derived node inherits the restrictions of everything it derives from* — a conclusion can't be less restricted than its evidence.

Two methods implement this:

- `_inherit_access_tags(node)` — enforces the rule for **one** node by unioning in its direct antecedents' tags.
- `_propagate_access_tags(changed_id)` — makes a tag change **stick transitively**: when a node's tags change, every downstream dependent is re-inherited, and the wave continues as far as tags keep changing.

It exists to keep the cached `metadata["access_tags"]` on each node consistent without a full-network recompute — a delta-propagation BFS. Structurally, it is the tag-maintenance twin of `_propagate` (which does the same job for IN/OUT truth values).

Note the direction split: this method flows tags **down** the derivation graph (antecedents → dependents); `trace_access_tags` flows **up** (live backward query).

## 2. Contract

**Preconditions**
- `changed_id` must exist in `self.nodes`. There is no guard — the first loop iteration does `self.nodes[current_id]` and raises `KeyError` otherwise.
- The caller has **already** updated the seed's tags. This method never re-inherits the seed; it pushes the seed's *current* tags downstream. `add_justification` shows the required idiom: `_inherit_access_tags(node)` first, then `_propagate_access_tags(node_id)`.
- The `dependents` reverse index is consistent with the justifications graph. It's maintained incrementally by `add_node` / `add_justification` / `supersede` / `challenge` / `remove_justification` / `convert_to_premise`, rebuilt by `_rebuild_dependents`, and checkable via `verify_dependents`.

**Postconditions**
- Every node transitively reachable from `changed_id` through the dependents index has been re-inherited if examined; nodes on a change-path have cached tags ⊇ their antecedents' cached tags.

**Invariants**
- *Termination*: each enqueue corresponds to a strict growth of that node's tag list; `_inherit_access_tags` is union-only and the tag universe is finite.
- *Monotonicity*: tags only accumulate. Nothing on this path ever removes a tag.
- *Cycle safety*: the seed is pre-marked visited; changed nodes are marked visited.

**Assumptions not enforced by the type system**
- `metadata["access_tags"]`, when present, is a **list of strings**. `_inherit_access_tags` does `set(...)` and `sorted(...)` over it — a bare string would be exploded into characters.
- The early-freeze optimization (see Algorithm) is sound only under the standing invariant "every derived node's cached tags ⊇ its antecedents' cached tags." That invariant can be broken by dangling antecedent references (a justification naming a node that doesn't exist yet — inherit skips it, and a later `add_node` of that node neither re-inherits the dependent nor back-fills the index) and by out-of-band metadata edits.
- Single-threaded execution; no locking anywhere in `Network`.

## 3. Parameters

`changed_id: str` — the node ID whose tag set just changed (or may have). The only parameter.

Edge cases:
- Unknown ID → `KeyError` on the first iteration.
- Node with no dependents → one loop iteration over an empty set; cheap no-op.
- Seed's tags didn't actually change (empty delta) → direct dependents still get one re-inherit each (a no-op if the cache is consistent), nothing gets enqueued. Also cheap.
- The seed may be a premise; its tags still propagate to its dependents.

## 4. Return Value

`None`. Silent in every sense: no list of changed node IDs (contrast `_propagate` → `list[str]`), and no entries in `self.log` (contrast `_propagate`'s `"propagate"` events). If a caller needs the blast radius, it must diff tags itself or call `trace_access_tags`. No exception means success — including "nothing changed."

## 5. Algorithm

Worked example:

```
P1 {tags: ["confidential"]}    P2 {tags: ["internal"]}
        └── antecedent ──┐
                        X ──antecedent──► Y ──► Z
```

`add_justification(X, [P2])` → X's tags become `["confidential", "internal"]` → `_propagate_access_tags("X")`:

1. Seed the BFS: `queue = deque(["X"])`, `visited = {"X"}`.
2. Pop `X`; iterate `X.dependents` (here `{Y}`).
3. For each `dep_id`:
   - Skip if `dep_id in visited` or dangling (`dep_id not in self.nodes` — silently; `_propagate` logs a `"warn"` in the equivalent branch, this does not).
   - Snapshot `old_tags` (defaults to `[]`).
   - `self._inherit_access_tags(dep)` — recomputes the dependent's tags as the union of its own current tags and **all** its justifications' antecedents' current tags (outlist ignored; missing antecedent IDs skipped; written back sorted, only if non-empty).
   - Snapshot `new_tags`. If the lists differ, the dependent gained tags → mark visited, enqueue it so *its* dependents are re-inherited. If unchanged → **not** marked visited, not enqueued, but it can be re-examined later via another parent (idempotent, just redundant work).
4. Repeat until the queue drains. Here: Y gains both tags, is enqueued; Z inherits from Y; and so on.

Three mechanics worth understanding:

- **Change-gated wavefront.** Enqueue-on-change means the BFS only follows edges where the delta actually flows. Under the consistency invariant this is also why freezing a node on first change loses nothing: all growth originates at the seed, the seed delivers its *entire* current tag set to every dependent that has it as an antecedent, and by induction any node whose tags change absorbs the full delta in that change. If the invariant is broken (dangling refs, external edits), a frozen node can miss later catch-up growth via deeper paths.
- **`visited` is a "changed" set, not a "seen" set.** Only the seed is unconditionally visited. An unchanged node can therefore be re-inherited multiple times via different parents — harmless because inherit is idempotent, but it's redundant work bounded by the number of incoming dependents edges.
- **Outlist edges are traversed but donate no tags.** The dependents index includes outlist references (challenge targets, superseded nodes register as dependents of the challenger/superseder). The BFS happily re-inherits those nodes, but `_inherit_access_tags` reads only antecedents — so w.r.t. the current node it's a no-op. Those nodes still act as relay points: their re-inherit pulls their *other* antecedents, which may have grown.

Cost: roughly O(edges traversed × inherit cost), where inherit cost is the node's total antecedent count across justifications. Fine in practice.

## 6. Side Effects

- Mutates `metadata["access_tags"]` on zero or more dependent nodes (transitively), via `_inherit_access_tags`, in canonical sorted-list form.
- Does **not**: write to `self.log`, bump `updated_at` on affected nodes, change truth values or `supporting_justification`, touch the dependents index, or perform any I/O.
- Not thread-safe — mutates shared state with no locking.

## 7. Error Handling

- No deliberate exceptions. The only failure mode: `KeyError` if `changed_id` isn't in `self.nodes`.
- Dangling dependents are silently skipped (no warn log, unlike `_propagate`).
- Malformed `access_tags` metadata (non-iterable, non-hashable elements) raises `TypeError` from inside `_inherit_access_tags` (`set(...)` / `sorted(...)`), not from this method — errors surface on the dependent, unwrapped.

## 8. Usage Patterns

The only in-file caller is `add_justification`, which demonstrates the required idiom:

```python
self._inherit_access_tags(node)        # pull antecedent tags into the node
self._propagate_access_tags(node_id)   # push the node's tags downstream
```

Caller obligations:

- Re-inherit the seed yourself first; this method won't.
- Follow the mutate-seed-then-propagate pattern for any out-of-band tag edits (importers, CLI tag commands presumably do the same — this file only shows `add_justification`).
- Don't expect cleanup: `remove_justification` and `convert_to_premise` leave stale inherited tags in place, and this method will never remove them (union-only). In those cases the cached tags become a **superset** of what `trace_access_tags` computes; after dangling-reference resolution they can be a **subset**. `trace_access_tags` is the live, authoritative query.
- `add_node` deliberately does *not* call this — a fresh node's `dependents` is empty, and pre-existing dangling references to the new ID are not back-filled into the index, so dependent nodes that referenced the ID before it existed keep deficient tags until something re-inherits them.

## 9. Dependencies

- `collections.deque` (module-level import, shared with `_propagate`).
- Instance state: `self.nodes`, each node's `dependents` set, `metadata` dict, `justifications` list.
- `_inherit_access_tags` — the per-node merge primitive (reads `Justification.antecedents`, guards missing IDs).
- `Node` / `Justification` come from the package's `__init__` via relative import. No I/O, no external services, no Merkle hashing.

## Topics to Explore

- [function] `reasons/network.py:_inherit_access_tags` — The union-only merge primitive; understanding its monotone semantics explains why tag removals never propagate and when the cache goes stale.
- [function] `reasons/network.py:trace_access_tags` — The live backward recomputation; compare its result against cached `metadata["access_tags"]` to detect staleness after `remove_justification` / `convert_to_premise`.
- [function] `reasons/network.py:_propagate` — The truth-value twin; diff the gating (`_retracted` skip), audit logging, and return-value conventions against this method.
- [function] `reasons/network.py:verify_dependents` — Consistency checker for the reverse index this BFS relies on; pair with `_rebuild_dependents` to understand how the index drifts (dangling refs, `add_node` non-backfill).
- [file] `tests/test_network_cache.py` — Presumably pins the cached-tags vs `trace_access_tags` equivalence and the propagation behavior; the best executable spec of the invariants described above.

## Beliefs

- `propagation-is-change-gated-bfs` — `_propagate_access_tags` runs a BFS over the dependents reverse index (which includes both antecedent and outlist edges) and enqueues a node only when its `access_tags` list actually changes.
- `inherit-is-union-only` — `_inherit_access_tags` unions antecedent tags into a node's existing tags and never removes entries, so removing a justification or shrinking a node's tags never propagates a tag deletion.
- `outlist-edges-donate-no-tags` — Outlist references create dependents edges that this BFS traverses, but tags are inherited exclusively from justification antecedents.
- `propagate-access-tags-is-silent` — Unlike `_propagate`, this method returns `None`, writes nothing to `Network.log`, and does not skip nodes marked `_retracted`.
- `dangling-antecedent-defers-tag-inheritance` — A justification may reference a node not yet in `self.nodes`; `_inherit_access_tags` skips it, and a later `add_node` of that node neither triggers re-inheritance of the dependent nor back-fills `dependents`, leaving the dependent's cached tags deficient.
