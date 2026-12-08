---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Design a deletion routine that scans all justifications, cleans `dependents`, recomputes truth values, and handles `nogoods`/metadata.

# Designing the justification-deletion routine

## What the codebase gives us

| Concern | Location in observations |
| --- | --- |
| Node model with a `dependents` set (reverse index) | `reasons/__init__.py:38` |
| Canonical reverse-index rebuild | `reasons/network.py:27 _rebuild_dependents` |
| Dependents integrity checker | `reasons/network.py:44 verify_dependents` |
| In-memory deletion (signature only) | `reasons/network.py:704 remove_justification` |
| Public API wrapper | `reasons/api.py:1201 remove_justification` |
| CLI command | `reasons/cli.py:93 cmd_remove_justification` |
| Postgres mirror | `reasons/pg.py:1440 remove_justification` |
| Persistence (full rewrite on save) | `reasons/storage.py Storage.save` |
| Nogood storage & checks | `reasons/storage.py` (`nogoods` table), `reasons/contradictions.py:141,147,206,212` |
| Behavior spec | `tests/test_remove_justification.py` (188 lines) |
| Dependents invariants | `tests/test_dependents_integrity.py` (377 lines) |

**Caveat:** the observations give us the *signature* of `Network.remove_justification` (`reasons/network.py:704`) and of `api.remove_justification` (`reasons/api.py:1201`), plus the tests, but **not the function bodies**. Everything below is a design that must satisfy those tests and reuse the primitives that *are* visible (`_rebuild_dependents`, `verify_dependents`, `recompute_all`, `save`).

---

## The design, step by step

### 1. Validate the request

`remove_justification(node_id, index)` must reject:

- **Missing node** → `KeyError` ("not found"), per `tests/test_remove_justification.py::test_error_on_missing_node`.
- **Premises** → `ValueError` matching `"premise"`, per `test_error_on_premise`. Premises derive nothing, so they have nothing to delete.
- **Nodes with only one justification** → `ValueError` matching `"only one justification"`, per `test_error_on_single_justification`. A node with no justification is effectively a premise, which the API forbids via this path (use `convert_to_premise` instead).
- **Out-of-range index** → `IndexError` matching `"out of range"`, per `test_error_on_bad_index`.

These are cheap checks; do them before mutating any state.

### 2. Capture the "before" state and remove the justification

The tests inspect the return dict for `removed["label"]`, `remaining`, `old_truth_value`, `new_truth_value`, and `changed` (`tests/test_remove_justification.py::test_remove_one_of_two`, `::test_remove_causes_out`, `::test_remove_propagates_cascade`). So:

- Snapshot the justification being removed (needed for the `removed` key).
- Snapshot `old_truth_value = node.truth_value`.
- `node.justifications.pop(index)`.
- `remaining = len(node.justifications)`.

### 3. Clean `dependents` — two valid strategies

`Node.dependents` is a **reverse index** (`reasons/__init__.py:38`): for each antecedent (and each outlist entry), a set of nodes that cite it. When a justification is removed, the antecedent may still be cited by *another* justification on the same node — `test_remove_keeps_shared_dependent` explicitly tests that:

```python
justifications=[
    Justification(type="SL", antecedents=["a", "b"]),
    Justification(type="SL", antecedents=["a"]),   # still cites "a"
]
net.remove_justification("c", 0)
assert "c" in net.nodes["a"].dependents   # must survive
```

You have two correct approaches:

**Approach A — surgical clean (fast, matches the test's intent).**

For each `ant_id` in the removed justification's `antecedents` and for each `out_id` in its `outlist` (see `reasons/network.py:39` and `reasons/network.py:42` for the corresponding *add* site):

```python
still_referenced = any(
    ant_id in j.antecedents or ant_id in j.outlist
    for j in node.justifications
)
if not still_referenced:
    self.nodes[ant_id].dependents.discard(node.id)
```

`test_remove_outlist_cleans_dependents` proves `outlist` must get the same treatment as `antecedents`.

**Approach B — reuse `_rebuild_dependents()`.**

`reasons/network.py:27` walks every node's justifications and re-registers (visible at lines 39 and 42), clearing first (tested by `test_rebuild_clears_stale_entries`). `test_rebuild_idempotent` proves it's safe to call repeatedly, and `tests/test_dependents_integrity.py::TestMutationPathIntegrity` lists it as the canonical repair for every mutation path.

```python
self._rebuild_dependents()
```

Either passes the tests. **Prefer A** for the hot path (one node's justifications, not the whole graph); **fall back to B** if `verify_dependents()` returns errors, or run B in a debug/test build. `verify_dependents()` (`reasons/network.py:44`) is read-only (tested by `test_does_not_modify_state`) and produces error strings like `"extra dependents ..."` (`reasons/network.py:66`), so you can log them without changing state.

### 4. Recompute truth values (cascade)

Removing a justification can flip a node OUT (`test_remove_causes_out`) or cascade to its dependents (`test_remove_propagates_cascade`, where node `d` depends on `c`). The rest of the codebase uses `network.recompute_all()` for exactly this — see `reasons/import_agent.py:317` and `reasons/import_agent.py:489`:

```python
propagated = len(network.recompute_all())
```

That `len(...)` implies `recompute_all()` returns a collection; the `"changed"` key in the deletion result is almost certainly derived from it. So:

```python
changed = self.recompute_all()
new_truth_value = node.truth_value
```

The `"d" in result["changed"]` assertion in `test_remove_propagates_cascade` confirms the collection contains every node whose truth value flipped — not just the target.

The module docstring at `reasons/network.py:6-7` states the invariant explicitly: *"when a node goes OUT, dependents are recomputed"* — the deletion routine should honour that by delegating to the same cascade primitive used everywhere else (`import_agent.py:316`, `import_agent.py:481` call `_fixup_dependents` right before `recompute_all`, which is exactly the order you want here).

### 5. Handle `nogoods`

Nogoods describe sets of node IDs that must not all be `IN`. Concretely:

- `contradictions.py:141,147,206,212` filter candidate sets by `truth_value == "IN"`. That is: nogood validity is *evaluated at query time* against current truth values.
- The persisted schema (`reasons/storage.py` — `nogoods(id, nodes_json, ...)`) stores only node IDs, not justification indices.
- `import_agent.py:239 _import_nogoods` de-duplicates by `n.id` (`import_agent.py:242`) — again, node IDs only.

**Therefore no stored nogood needs to be mutated when a justification is removed.** The `truth_value` cascade from step 4 changes which nogoods are *triggered*, and `contradictions.py` picks that up automatically. Do **not** try to rewrite nogood entries here; that leads to stale-ID bugs and duplicates the logic in `contradictions.py`.

If you want to surface newly-violated nogoods to the caller, invoke the same parser used elsewhere (`reasons/contradictions.py:82` produces a `nogood_id` from matches) and attach the result to the return dict — but keep it out of the persisted state.

### 6. Metadata / persistence

Two distinct layers:

**Node-level metadata** (persisted columns, `reasons/storage.py::SCHEMA`): `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`, and `supporting_justification`. The routine should:

- Bump `node.updated_at` to the current UTC timestamp (mirrors the pattern in `Storage._init_schema` line ~"now = datetime.now(timezone.utc)…").
- If `node.supporting_justification` pointed at the removed justification's row, it must be re-pointed (to another surviving justification) or nulled. **The observations do not show how this field is maintained today** — flag this as a gap and confirm against the real body at `reasons/network.py:704`.
- `truth_value` is already handled by the cascade in step 4.

**Justification-level metadata** (`reasons/storage.py::SCHEMA` — `justifications.content_hash`, `label`): nothing to recompute on *removal*; the surviving rows keep their hashes.

**Persistence** does not need per-row SQL: `Storage.save()` (`reasons/storage.py`) already **clears and rewrites** `justifications`, `nogoods`, `nodes`, `nodes_fts`, `repos`, `propagation_log`, and `network_meta` on every call. So the API layer (`reasons/api.py:1201 remove_justification`) just calls `net.remove_justification(...)` and then `Storage.save(net)`. The Postgres mirror (`reasons/pg.py:1440 remove_justification`) must replicate the same three steps (validate → mutate → recompute) against its own schema.

### 7. Return contract

The tests require these keys in the returned dict:

| Key | Source |
| --- | --- |
| `removed` | the popped `Justification` (test asserts `result["removed"]["label"] == "first"`) |
| `remaining` | `len(node.justifications)` after pop |
| `old_truth_value` | captured before the cascade |
| `new_truth_value` | `node.truth_value` after `recompute_all()` |
| `changed` | the collection returned by `recompute_all()` (contains `"d"` in the cascade test) |

Keep this dict stable — the CLI wrapper (`reasons/cli.py:93 cmd_remove_justification`) prints `"Removed justification 0"` (per `test_cli_remove_justification`), and the API test (`test_api_remove_justification`) asserts `result["remaining"] == 1`, so the schema is effectively a public contract.

---

## Putting it together (pseudocode)

```python
def remove_justification(self, node_id: str, index: int) -> dict:
    if node_id not in self.nodes:
        raise KeyError(f"node {node_id} not found")
    node = self.nodes[node_id]
    if not node.justifications:
        raise ValueError(f"{node_id} is a premise")
    if len(node.justifications) == 1:
        raise ValueError("only one justification remains; convert to premise instead")
    if not (0 <= index < len(node.justifications)):
        raise IndexError(f"justification index {index} out of range")

    old_tv = node.truth_value
    removed = node.justifications.pop(index)

    # 3. clean dependents
    self._clean_dependents_for(node, removed)   # or self._rebuild_dependents()

    # 4. cascade
    changed = self.recompute_all()

    # 5. nogoods: nothing stored to rewrite (see contradictions.py)
    # 6. metadata
    node.updated_at = now_utc()

    return {
        "removed": removed,
        "remaining": len(node.justifications),
        "old_truth_value": old_tv,
        "new_truth_value": node.truth_value,
        "changed": changed,
    }
```

`api.remove_justification` (`reasons/api.py:1201`) wraps this: load network → call method → `Storage.save(net)` → return result. `cli.cmd_remove_justification` (`reasons/cli.py:93`) just prints from the result dict.

---

## What's missing from the observations

- The **function body** of `Network.remove_justification` (`reasons/network.py:704`) — you'll want to diff the above design against it before refactoring.
- The **body** of `api.remove_justification` (`reasons/api.py:1201`) — specifically whether it calls `save()` unconditionally or only on success.
- The **signature and return type** of `Network.recompute_all()` — the `len(...)` usages imply a list-like result, but the exact contents matter for the `"changed"` key.
- Whether `node.supporting_justification` is maintained in-memory or only in the SQLite column — affects step 6.
- The exact behaviour of `reasons/pg.py:1440 remove_justification` — the Postgres mirror must be kept in lockstep or the two backends will diverge.

## Topics to Explore

- [function] `reasons/network.py:remove_justification` — Read the actual implementation at line 704 and confirm which of the two dependents-cleanup strategies it uses.
- [function] `reasons/network.py:_rebuild_dependents` — The canonical reverse-index rebuild at line 27; the fall-back repair for any dependents drift.
- [file] `tests/test_remove_justification.py` — The behaviour spec for every error path and return key, worth reading in full before changing the routine.
- [file] `reasons/contradictions.py` — Shows how nogoods are parsed and tested against current `truth_value` (lines 141, 147, 206, 212), confirming no stored nogood needs mutation on removal.
- [function] `reasons/pg.py:remove_justification` — The Postgres mirror at line 1440; must stay behaviourally identical to the SQLite/Network path.

## Beliefs

- `justification-removal-requires-multiple-justifications` — `remove_justification` raises `ValueError` on premises and on nodes with only one justification (tests `test_error_on_premise`, `test_error_on_single_justification`).
- `dependents-is-a-reverse-index` — `Node.dependents` (`reasons/__init__.py:38`) mirrors antecedents and outlists of every justification, so every mutation must leave it consistent with `verify_dependents()` returning `[]`.
- `remove-justification-triggers-recompute-cascade` — The deletion result contains `old_truth_value`, `new_truth_value`, and a `changed` collection produced by `recompute_all()` (`reasons/import_agent.py:317,489`); cascaded dependents appear in `changed` (test `test_remove_propagates_cascade`).
- `dependents-survive-shared-references` — An antecedent stays in a node's `dependents` if *any* remaining justification still references it, in either `antecedents` or `outlist` (tests `test_remove_keeps_shared_dependent`, `test_remove_outlist_cleans_dependents`).
- `justification-removal-does-not-rewrite-nogoods` — Nogood entries store node IDs and are validated against live `truth_value` at query time (`reasons/contradictions.py:141,147`), so no persisted nogood needs mutation when a justification is deleted; only the truth-value cascade changes which nogoods trigger.
- `storage-save-rewrites-whole-network` — `Storage.save()` deletes and re-inserts `nodes`, `justifications`, `nogoods`, `nodes_fts`, and related tables, so the deletion routine only needs to mutate the in-memory `Network` and call `save()` once.
