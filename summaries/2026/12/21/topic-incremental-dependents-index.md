---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Design a batch/deferred rebuild strategy that avoids repeated full index rebuilds during large imports.

# Designing a Batch/Deferred Rebuild Strategy for Large Imports

## What "the index" is here

The hot index is the **dependents reverse index**: each `Node.dependents` set, mapping "who depends on me." It's rebuilt by `Network._rebuild_dependents()` (`reasons/network.py:27`), which the docstring at `reasons/network.py:30` declares "the single canonical implementation."

Two things about this method matter for the design:

1. **It's a full rebuild.** It clears *every* node's `dependents` set, then walks *every* justification of *every* node, re-adding reverse edges for antecedents and outlists. Cost per call is Θ(V + E), where V = node count and E = total justification edges — linear in the whole graph, not in the change.
2. **The index is pure derived state.** `verify_dependents()` recomputes the expected index from justifications alone, with no reference to the live index. That's the property that makes deferral safe: the index can always be discarded and recomputed, and consistency is always checkable.

## Where full rebuilds happen today

| Call site | When | Legitimate? |
|---|---|---|
| `reasons/import_agent.py:37` | during import | **No — this is the one to eliminate** |
| `reasons/import_agent.py:84` | during import | **No** |
| `reasons/storage.py:467` | after loading a network from SQLite | Yes — one-time rebuild at load; the index isn't persisted |
| `tests/test_dependents_integrity.py` (lines 33, 79, 219, 241) | testing canonical-ness, stale-clearing, detect-then-repair, idempotence | Yes — these are the invariants to preserve |

If `import_agent.py` rebuilds per record (or per chunk), an N-record import costs Θ(N·(V+E)) — quadratic-ish behavior. Collapsed to one flush at the end, it's Θ(V+E) once.

## What the codebase already gives you

The design is mostly *removing* work, because incremental maintenance already exists:

- **`add_node` maintains the index incrementally.** When a node is added, it registers itself in each antecedent's and outlist node's `dependents` set (the "Register as dependent" loop in `add_node`). An in-order import needs *zero* rebuilds.
- **`import_beliefs.py` proves it.** `import_into_network` topologically sorts claims so antecedents are inserted before dependents, filters deps to those present in the same registry, and skips already-existing IDs. Note: `reasons/import_beliefs.py` appears **nowhere** in the rebuild grep — its imports complete with a consistent index and no rebuild call. The skip-existing behavior also makes interrupted imports naturally resumable.
- **`embeddings.py` is the template for the batch pattern.** `embed_texts` computes a `todo` list by comparing stored `text_hash` against current text ("a node is embedded again only when its text changes"), commits each batch as it arrives so interrupted runs keep progress, and reserves full-work operations (the fidelity check) for batch boundaries. The dependents strategy should mirror this: diff, batch, commit, and reserve the full rebuild for boundaries and repair.

The **one gap** in incremental maintenance: `add_node`'s registration is guarded by `if ant_id in self.nodes`. A forward reference (dependent added before its antecedent) silently drops the reverse edge, and nothing back-fills it later. That's almost certainly why `import_agent.py` compensates with rebuilds.

## The design

### 1. Make deferred state explicit — and close the forward-reference gap

```python
class Network:
    def __init__(self):
        ...
        self._dependents_dirty = False
        # missing antecedent id -> {dependent node ids that referenced it}
        self._pending_refs: dict[str, set[str]] = {}
```

In `add_node`'s registration loop, replace the `if ant_id in self.nodes` guard with: register normally if the antecedent exists, otherwise record it in `_pending_refs`. Then, immediately after `self.nodes[id] = node`, drain the pending list:

```python
for dep_id in self._pending_refs.pop(id, ()):
    node.dependents.add(dep_id)
    # these dependents were derived while this node was missing —
    # enqueue them for truth repropagation (see caveat below)
```

With this, the index stays correct under **arbitrary insertion order**, so imports don't need to be topologically sorted and `_dependents_dirty` stays `False`. The dirty flag remains as a safety net for mutation paths that bypass `add_node` (direct justification edits, bulk deserialization, test-injected corruption).

### 2. One guarded flush point

```python
def ensure_dependents(self) -> None:
    """Flush deferred dependents-index work. O(1) when clean."""
    if self._dependents_dirty:
        self._rebuild_dependents()   # canonical, idempotent
        self._dependents_dirty = False
```

Keep `_rebuild_dependents()` exactly as-is — it's load-bearing (`tests/test_dependents_integrity.py:33` asserts it's the canonical rebuild, and its clear-then-rebuild behavior is what makes it the repair primitive). `ensure_dependents()` is the only thing import/reader code should call.

### 3. Guard every reader of `dependents`

A deferred index is only safe if a stale one is never *observed*. Within the code we've seen, the readers are:

- `_propagate` — used by `retract()`/`assert_node()`. This is the critical one: `import_beliefs.py` retracts STALE/OUT claims *mid-import* (`network.retract(claim["id"])`), so propagation runs during imports.
- `_propagate_access_tags` and `_entrenchment` / `find_culprits` (both read `node.dependents` directly for traversal or `len()`).
- `verify_dependents`.

Each gets an `ensure_dependents()` call at entry. With the pending-refs back-fill in place, the guard is a no-op O(1) check; it exists for the day something sets the dirty flag.

### 4. Batch policy for the import itself

- **One flush per import, not per record.** In `import_agent.py`, the two rebuild calls (lines 37, 84) collapse to a single `ensure_dependents()` + `verify_dependents()` at the end of the batch. Verification at the *boundary* is cheap insurance; per-record verification is Θ(V+E) each and defeats the purpose.
- **Checkpoint for resumability.** Every K records: flush, save, commit — the `embeddings.py` pattern ("each batch is committed as it arrives, so an interrupted run keeps what it computed"). A checkpointed save bumps the DB mtime, which correctly invalidates `_network_cache` (per `test_external_modification_invalidates_cache`).
- **Run inside one `_with_network(db, write=True)` context per chunk.** The api cache semantics already give you crash safety: writes load fresh (`test_write_loads_fresh`), update the cache only on success (`test_write_updates_cache`), and a write context that raises never poisons the cache (`test_write_exception_does_not_poison_cache`). Flush *before* exiting the context so the cached network is consistent.

### 5. The other indexes: FTS and embeddings

- **`nodes_fts`**: use incremental FTS5 inserts inside the import transaction. The full-rebuild primitives — the drop/recreate/repopulate in `Storage._init_schema` (tokenizer migration) and the `INSERT INTO ...(... ) VALUES('rebuild')` command seen in `tests/test_ask.py:367` — should stay reserved for migration and repair. Note `save()` snapshots external tags/sources "before clearing," suggesting it rewrites tables wholesale; that argues for one save per checkpoint rather than per record.
- **Embeddings**: call `embed_texts` **once after the import**, never per record. Its hash-diff `todo` list means a re-import after interruption re-embeds only new/changed nodes. (Batching embeddings is constrained separately — `DEFAULT_BATCH_SIZE = 1` with a fidelity gate for larger batches — so don't couple embedding batch size to index batch size.)

### 6. Failure semantics

- Exception mid-import → the write context is discarded; the DB and cache keep the last checkpoint. No torn index is ever observable.
- Explicit repair path stays exactly as tested: detect with `verify_dependents()`, repair with `_rebuild_dependents()` (`tests/test_dependents_integrity.py:219`), idempotent per `test_rebuild_idempotent` (line 241).

**One caveat the index design doesn't solve:** truth values. `add_node` computes a node's truth *at insert time*; if an antecedent arrives later, the dependent's cached truth value is stale even after the index is back-filled. `import_beliefs.py` sidesteps this via topological order. For unordered imports, the back-fill must also enqueue affected dependents for repropagation — or the import ends with a topological "settle" pass over non-premise nodes.

## Gaps in the observations

- **`reasons/import_agent.py` contents were never read** — only the grep hits at lines 37 and 84. The loop shape, rebuild frequency, and *why* it rebuilds twice are unknown. This is the biggest gap; flush-point placement is necessarily conditional.
- **`reasons/storage.py` lines 250–516** weren't shown — `save()`'s body, `load()`, and the context of the line-467 rebuild are inferred, not observed.
- **`reasons/api.py`** was never read; cache behavior is reconstructed from `tests/test_network_cache.py` only.
- **Two greps returned zero matches implausibly**: the `batch` grep found nothing despite `embeddings.py` being full of `batch_size`, and the `cache` grep found nothing despite `tests/test_network_cache.py`. Those greps were evidently scoped to a subset of files, so "no existing deferred/batch infrastructure" holds only for the dependents-index path, not the codebase.
- **`reasons/network.py` lines 400+** (`_propagate`, any edit/justify mutation paths) are unseen — the reader-guard list may be incomplete.

## Topics to Explore

- [file] `reasons/import_agent.py` — Contains both mid-import rebuild call sites (lines 37, 84); its loop structure determines where flush points belong and whether rebuilds compensate for out-of-order references.
- [function] `reasons/network.py:_propagate` — The retraction/restoration cascade and the most safety-critical reader of `node.dependents`; every deferred-flush guard must front this function.
- [file] `reasons/storage.py` — Lines 250–516 contain `save()`/`load()` and the rebuild at line 467; you need to know whether `save()` rewrites tables wholesale and how `nodes_fts` is maintained during writes.
- [function] `reasons/api.py:_with_network` — Cache/write-context semantics (fresh load on write, cache update on success, discard on exception) that any batch-import entry point must integrate with.
- [file] `tests/test_dependents_integrity.py` — Existing invariants (canonical rebuild, stale-entry clearing, idempotence, detect-then-repair) that a deferred strategy must preserve and extend.

## Beliefs

- `dependents-index-derives-from-justifications` — Every node's `dependents` set is a pure function of all nodes' justifications (antecedents plus outlists); `verify_dependents` recomputes the expected index from justifications alone, which is what makes defer-then-rebuild safe.
- `add-node-maintains-dependents-incrementally` — `Network.add_node` registers the new node in each existing antecedent's and outlist node's `dependents` set at insert time, so topologically ordered imports never need a rebuild call.
- `storage-load-requires-rebuild` — Storage invokes `network._rebuild_dependents()` (`reasons/storage.py:467`) after materializing a network from SQLite because the dependents index is derived state that is not persisted.
- `import-beliefs-orders-claims-topologically` — `import_into_network` sorts claims so dependencies are inserted before dependents (and drops dependencies absent from the registry), keeping the dependents index consistent with zero rebuilds.
- `embed-texts-skips-unchanged-nodes` — `embed_texts` re-embeds only nodes whose stored `text_hash` differs from the current text, so repeated or resumed imports never redo embedding work for unchanged nodes.
