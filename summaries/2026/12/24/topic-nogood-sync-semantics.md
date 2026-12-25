---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Explore whether additive-only nogood import is sufficient, especially for removed or changed remote nogoods.

# Is Additive-Only Nogood Import Sufficient?

**Short verdict: no — not for removed or changed remote nogoods.** The codebase already establishes full "remote wins" sync semantics for *beliefs*, but the nogood path only ever adds. Whether that asymmetry is a defect or a deliberate monotonicity choice depends on a few things the observations can't fully confirm, which I'll flag.

## What the code establishes

### Nogood import is additive by construction

`_import_nogoods` (`reasons/import_agent.py:239–243`) opens with:

```python
existing_ids = {n.id for n in network.nogoods}
for ng in nogoods:
```

That's a skip-if-exists dedupe keyed on ID, followed by iteration over *incoming* nogoods only. The visible prefix strongly implies there is no second pass over `network.nogoods` to remove or tombstone entries absent from the remote snapshot. Both ingest paths share this behavior — `_normalize_nogoods_markdown` (:167) and `_normalize_nogoods_json` (:178) both funnel into this one function. (Note: `reasons_lib/import_agent.py` is just a 3-line re-export shim; the real code is in `reasons/import_agent.py`.)

### Belief sync is *not* additive — that's the asymmetry

`tests/test_sync_agent.py` exercises the full remote-wins lifecycle for beliefs:

- **Removal**: `TestSyncRemovedBeliefs` asserts `result["beliefs_removed"] == 1` and the node goes OUT.
- **Updates**: text changes, dependency rewiring, and IN↔OUT truth-value flips (`TestSyncTruthValueChanges`).
- **Local-override clearing**: `TestSyncRetractedCleared` — a locally retracted belief comes back IN when the remote says IN.

Nothing in the shown 200 of 636 lines exercises nogood sync, the module docstring scopes itself to "updating beliefs," and a scoped search for `tombstone|retract|invalidate|delete|remove` returned **zero matches** — weak but suggestive evidence that no nogood-removal logic exists anywhere in the implementation. (Treat that zero-match result cautiously: "retract" visibly occurs in the test files shown, so the search was evidently scoped to exclude them.)

### ID semantics decide *how* staleness manifests

`tests/test_nogood_id.py` establishes two coexisting ID schemes:

- **Content-derived**: `add_nogood(["b", "a"])` → `"nogood-a-b"` (sorted node IDs), duplicates get order-dependent suffixes (`nogood-a-b-2`).
- **Preserved remote IDs**: importing `nogood-005` for {a, b} and then calling `add_nogood(["a", "b"])` yields a *second, distinct* nogood `nogood-a-b` (`TestImportJson`, `TestImportBeliefs`). So the same contradiction can legitimately coexist under two IDs.

## Failure modes of additive-only

1. **Removed remote nogoods persist.** Remote resolves a contradiction and drops `nogood-001` from its snapshot; local sync re-imports beliefs with remote-wins, but the nogood stays. The network keeps asserting "these can't coexist" after the remote retracted that claim — inverting the principle the belief sync tests codify.

2. **Changed nogoods are lost or duplicated, depending on which ID scheme the remote uses.**
   - *Content-derived IDs*: changing the affected node set changes the ID ({a,b} → {a,c} means `nogood-a-b` → `nogood-a-c`). Additive import adds the new one and keeps the stale one — the contradiction set grows monotonically and can never shrink.
   - *Preserved remote IDs*: same ID, different Affects list → the `existing_ids` skip drops the change on the floor. Local state silently diverges.
   
   Both schemes are live in this codebase, so one of these two failure modes applies to *any* changed nogood.

3. **Duplicate accumulation across syncs.** Because import preserves remote IDs while local generation is content-based, ID-format drift between remote snapshots makes the same contradiction re-importable under a fresh ID. The `-2` suffix mechanism is allocation-order-dependent, so independently-suffixed IDs on each side won't match, defeating dedupe-by-ID.

4. **Dangling references.** `nogood-001` affects `gamma-stale`; the remote deletes `gamma-stale`; sync retracts the belief but the nogood still points at an OUT node.

5. **Severity is higher than it looks.** `reasons/compact.py` explicitly prioritizes nogoods when compacting state into LLM context. A stale nogood doesn't just pollute internal state — it propagates into the compacted context downstream agents reason over.

## The case that additive-only is deliberate

- **Monotonicity**: nogoods only *exclude* interpretations; a stale nogood errs toward over-caution, not inconsistency.
- **Partial-snapshot safety**: `import_agent` supports `only_in=True` (`test_import_agent_only_in`). Absence-based deletion against a partial export would destroy valid local nogoods. Additive-only is the safe default when "absent" is ambiguous between "removed" and "file is partial."
- **Locally-detected nogoods**: `reasons/contradictions.py` generates nogoods from contradiction detection. Absence-based removal on sync would clobber locally-derived nogoods that remain re-derivable.
- **Idempotency for the common case**: unchanged nogoods re-sync cleanly via the ID skip.

But "safe default" ≠ "sufficient." If nogood snapshots are authoritative full-state (as belief snapshots already are under remote-wins), the minimal fix is to diff on canonical identity — the prefixed, sorted node set rather than display ID — and report `nogoods_removed` alongside `beliefs_removed`.

## What the observations can't answer

- The body of `_import_nogoods` past line 243: skip vs. upsert, whether Affects nodes get prefix-remapped, whether nogood IDs are agent-namespaced (if remote IDs are preserved verbatim, two agents both exporting `nogood-001` would collide in `existing_ids` — `test_import_multiple_agents` asserts node counts only, never nogoods).
- `tests/test_sync_agent.py` lines 200–636 and `tests/test_import_agent.py` lines 200–499: the import fixture writes a `nogoods.md` that no shown test ever asserts against.
- Whether `sync_agent` even calls `_import_nogoods`, and what counters its result dict carries.
- Whether any nogood removal/resolution API exists at all.
- Whether nogoods gate truth evaluation or are advisory records — this decides whether staleness is a correctness bug or hygiene debt.

## Topics to Explore

- [function] `reasons/import_agent.py:_import_nogoods` — Read the full body past line 243 to confirm skip-vs-upsert semantics, prefix remapping of Affects nodes, and whether nogood IDs are agent-namespaced
- [file] `tests/test_sync_agent.py` — Lines 200–636 may contain nogood sync tests absent from the shown portion; determines whether removal handling exists but is untested-in-view
- [function] `reasons/api.py:sync_agent` — Confirm whether sync invokes `_import_nogoods` and whether its result dict reports any `nogoods_*` counters
- [function] `reasons/network.py:add_nogood` — Whether dedupe is by ID or by node set, and how numeric suffixes are allocated; determines duplicate-accumulation risk
- [general] `nogood-evaluation-semantics` — Whether nogoods constrain truth propagation or are advisory annotations; decides whether staleness is a correctness bug or hygiene debt

## Beliefs

- `nogood-import-is-additive-only` — `_import_nogoods` (reasons/import_agent.py:239–243) dedupes incoming nogoods against existing IDs and performs no removal or update of local nogoods missing from or changed in the snapshot
- `belief-sync-implements-remote-wins-removal` — `sync_agent` retracts beliefs absent from the remote file and clears local retractions when the remote marks a belief IN (tests/test_sync_agent.py), while the shown tests never exercise nogood removal
- `nogood-ids-derive-from-sorted-node-ids` — `add_nogood` generates content-based IDs like `nogood-a-b` from sorted contradicting node IDs, with order-dependent numeric suffixes for duplicates (tests/test_nogood_id.py)
- `import-preserves-remote-nogood-ids` — Both JSON and markdown import keep old-format remote IDs (e.g., `nogood-005`), so the same {a,b} contradiction can coexist under an imported ID and a later content-derived ID
- `changed-nogood-node-set-produces-new-id` — Because IDs are content-derived, changing a nogood's affected nodes changes its ID, so additive import adds the new nogood without retiring the stale one
