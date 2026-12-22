---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Locate the missing `recompute_all` definition and callers to determine when recompute runs after sync/import.

## TL;DR

`recompute_all` is **not actually missing** — the symbol-definition search returned zero results, but that's a false negative from the indexer. Plain grep locates the definition at `reasons/network.py:904` as a method on the `Network` class. In production code it runs at exactly two points in the agent flow — once at the end of import (`reasons/import_agent.py:317`) and once at the end of sync (`reasons/import_agent.py:489`) — plus four call sites in `reasons/api.py`. Notably, the plain beliefs importer (`reasons/import_beliefs.py:import_into_network`) never calls it at all.

## The definition isn't missing

`reasons/network.py:904`:

```python
def recompute_all(self) -> list[str]:
```

The `self` parameter confirms it's an instance method, which is almost certainly why the definition lookup whiffed — the tool appears to only resolve module-level symbols. Two behavioral data points from the surrounding evidence:

- It returns `list[str]`, and every caller either counts it (`propagated = len(network.recompute_all())` at `import_agent.py:317` and `:489`) or binds it to `changed` (`api.py:778`, `:1469`, `:1603`) — so the return value is (inferred) the IDs of nodes whose truth value changed during the pass.
- It logs each change via `self._log("recompute", nid, new)` at `reasons/network.py:921` — the same `"recompute"` event type the Postgres backend emits at `pg.py:1627`.

The `Network` module docstring (`network.py:6–7`) describes the incremental form of this propagation — dependents are recomputed when a node goes OUT (retraction cascade) or comes back IN (restoration). `recompute_all` is the batch/global version of that cascade logic.

## When recompute runs after import/sync

Of the 19 grep mentions, only 6 are production invocations: two in `import_agent.py`, four in `api.py` (the other 7 invocations are in tests). The agent flow:

| Operation | Call site | Pattern |
|---|---|---|
| agent import | `import_agent.py:317` | `propagated = len(network.recompute_all())` |
| agent sync | `import_agent.py:489` | `propagated = len(network.recompute_all())` |

We only have the first 200 of the file's 600 lines, so the enclosing function names aren't visible (the `def .*sync|def .*import` grep returning zero is clearly a tooling artifact — the module docstring documents `import-agent` and `sync-agent` CLI commands). But from the helpers we did see, the sequence is:

1. Normalize the source (markdown or JSON) into claim dicts (`_normalize_markdown` / `_normalize_json`).
2. Topo-sort claims by dependencies (`_topo_sort_claims`).
3. Create/update the namespaced `agent:belief-id` nodes.
4. **Rebuild dependency registrations** — `_fixup_dependents` and `_update_node_justifications` both call `network._rebuild_dependents()`, because outlist nodes may be added after the nodes that reference them. Recompute is only correct after this rebuild.
5. Run one global `recompute_all()` and count the changed nodes as `propagated`.

That count surfaces to the user as the CLI's "Propagated: N (truth values recomputed)" line via the `claims_propagated` / `beliefs_propagated` result keys (`reasons/cli.py:931`, `:964`).

## The API layer's four call sites

`reasons/api.py` calls `net.recompute_all()` at lines 778, 1469, and 1603 (`changed = net.recompute_all()`) and line 1719 (fire-and-forget, return unused). We can't map these to endpoints from the observations — that's the biggest gap. But one inference stands out: **`import_into_network` in `reasons/import_beliefs.py` contains zero recompute calls** (no grep hits in that file). It topo-sorts and adds nodes but never propagates. So for a plain beliefs.md import, recompute is the *caller's* job — presumably one of those four `api.py` sites. For agent import/sync, `import_agent.py` does it internally, so the `api.py` sites are either wrappers for other flows (plain import, a manual propagate endpoint) or a redundant second pass. Worth confirming either way.

## The contract recompute respects

Comments and tests pin down the semantics:

- `import_agent.py:403` — retracted nodes are skipped; the node "stays OUT until" the source re-establishes it.
- `import_agent.py:538` — retractions carry metadata "so recompute_all cannot resurrect them"; JSON imports preserve that metadata.
- `tests/test_network.py:147–149` — recompute respects pinned nodes.
- `tests/test_network.py:434–437` — recompute does not resurrect a retracted node *or* its dependents.
- `tests/test_import_agent.py:390–395` — after sync, "retractions must stick" through `net.recompute_all()`.

So the kill-switch design (retracting `agent:active` flips `agent:inactive` IN, which cascades the agent's beliefs OUT via outlist) is monotonic under recompute: propagation flows, but retractions are never undone.

## The Postgres parallel (and one red herring)

`reasons/pg.py:1627` logs the same `"recompute"` event type (`self._log(cur, "recompute", node_id, new_tv)`) but defines no `recompute_all` — the DB-backed store propagates through a differently-named method. If backend parity matters, that's the parallel implementation to compare. (`reasons/merkle.py:89` also says "recomputed," but it's about content-hash verification, not truth propagation — don't confuse the two.)

## What the observations don't tell us

- The body of `recompute_all` (from `network.py:904`): iteration order, fixpoint/cycle handling, exact contents of the returned list.
- Lines 200–600 of `import_agent.py`: actual import/sync function names and how `propagated` flows into the `claims_propagated` / `beliefs_propagated` result keys.
- `api.py` context for lines 778/1469/1603/1719: which endpoints own them, and whether any double-recompute with `import_agent`'s internal calls.

## Topics to Explore

- [function] `reasons/network.py:recompute_all` — Read the full body from line 904 to learn the iteration order (topological vs. repeated passes), how pins and retractions are respected, and what the returned `list[str]` actually contains.
- [file] `reasons/api.py` — Map the four `net.recompute_all()` call sites (lines 778, 1469, 1603, 1719) to their endpoints; confirm which one covers plain beliefs import and whether any overlap with `import_agent`'s internal calls.
- [file] `reasons/import_agent.py` — Read lines 200–600 to find the actual import/sync function names and trace how `propagated` becomes the `claims_propagated` / `beliefs_propagated` result keys.
- [file] `reasons/pg.py` — Locate the Postgres equivalent of `recompute_all` near the event log at line 1627 and compare its propagation semantics with the in-memory `Network`.
- [function] `reasons/network.py:_rebuild_dependents` — The dependents-index rebuild that import/sync run before recompute; understanding it explains why outlist-based kill switches propagate correctly.

## Beliefs

- `recompute-all-is-a-network-method` — `recompute_all` is defined at `reasons/network.py:904` as a method on the `Network` class returning `list[str]`; the symbol search's zero-definition result is an indexing false negative.
- `agent-import-and-sync-each-trigger-recompute-all` — The agent import path (`import_agent.py:317`) and sync path (`import_agent.py:489`) each call `network.recompute_all()` once after building/updating namespaced nodes, recording `len()` of the result as the propagated count.
- `import-into-network-omits-recompute-all` — `import_into_network` in `reasons/import_beliefs.py` never calls `recompute_all`; propagation for plain beliefs.md imports is delegated to its callers in the API layer.
- `retraction-metadata-prevents-recompute-resurrection` — Retracted imported nodes carry metadata so `recompute_all` leaves them OUT (`import_agent.py:403`, `:538`), a contract asserted in `tests/test_network.py:435–437` and `tests/test_import_agent.py:395`.
- `propagated-count-surfaces-in-cli-output` — The count of nodes changed by recompute after import/sync is reported to users as `claims_propagated` / `beliefs_propagated` ("truth values recomputed") at `reasons/cli.py:931` and `:964`.
