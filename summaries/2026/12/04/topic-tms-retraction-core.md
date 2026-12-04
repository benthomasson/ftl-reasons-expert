---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Find the actual retract/OUT propagation implementation; it is not included in the observations.

# Where the retract/OUT propagation actually lives — and why it's missing here

## Short answer

The actual propagation code is **not** in the observations. What we have are:

- **Call sites / entry points** (`mcp_server.py:146`, `pg.py:357`, `network.py:148`) — only signatures and one stray body line.
- **Behavioral tests** that pin down what propagation *must* do (`tests/test_outlist.py`, `tests/test_remove_justification.py`).
- **Persistence plumbing** in `storage.py` that records propagation output but does not perform it.

The core algorithm — recomputing `truth_value` for a node and cascading to dependents — lives in `reasons/network.py`, in the bodies of `retract()` and `assert_node()` (and almost certainly a shared private helper such as `_propagate`), none of which are visible in the gathered lines.

## What we actually have

### 1. The public entry point

```python
# reasons/network.py:148
def retract(self, node_id: str, reason: str = "") -> list[str]:
```

The observations include **only the signature** plus one interior line:

```python
# reasons/network.py:173
node.metadata["retract_reason"] = reason
```

The `-> list[str]` return type is corroborated by the tests, which treat the return value as the set of IDs whose `truth_value` changed:

```python
changed = net.retract("y")
assert net.nodes["x"].truth_value == "IN"
assert "x" in changed                        # tests/test_outlist.py
```

So `retract()` returns the **changed set**, not just the node being retracted. That means the method must drive a cascade internally.

### 2. The sibling entry point

Tests call `net.assert_node("y")` and expect cascades in the *opposite direction* (outlist nodes becoming IN → dependents go OUT):

```python
# tests/test_outlist.py::test_assert_outlist_node_retracts_dependent
changed = net.assert_node("y")
assert net.nodes["x"].truth_value == "OUT"
assert "x" in changed
```

`assert_node` is **not** in the observations at all — not even a signature. It is the "flip to IN" half of the propagation algorithm.

### 3. The dependent-index maintenance

Two pieces of evidence identify the index that propagation walks:

- `network._rebuild_dependents()` is called after SQLite load (`storage.py` around the `load()` method).
- `tests/test_remove_justification.py::test_remove_cleans_dependents` asserts:
  ```python
  assert "c" in net.nodes["a"].dependents
  assert "c" in net.nodes["b"].dependents
  ```
  and the parallel outlist test:
  ```python
  assert "c" in net.nodes["blocker"].dependents
  ```

So each `Node` has a `.dependents` set, populated from the justifications' `antecedents` **and** `outlist`. The propagation algorithm reverse-walks this index. **The definition of `_rebuild_dependents()` is not in the observations.**

### 4. Other implementations of the same operation

- `PgBackend.retract_node()` — `reasons/pg.py:357` — likely a mirror of `Network.retract()` for a Postgres-backed backend. Only the signature and `metadata["retract_reason"] = reason` at line 375 are shown.
- `api.retract_node()` — called from `mcp_server.py:154`:
  ```python
  return json.dumps(api.retract_node(node_id, reason=reason, db_path=_get_db()), indent=2)
  ```
  Its body is **not** in the observations. Based on the pattern, it likely does: `load → net.retract(...) → save → return dict`.

### 5. Persistence of propagation results

The schema (`storage.py` `SCHEMA`) shows a `propagation_log` table:

```sql
CREATE TABLE IF NOT EXISTS propagation_log (
    rowid INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp TEXT NOT NULL,
    action TEXT NOT NULL,
    target TEXT NOT NULL,
    value TEXT NOT NULL
);
```

`Storage.save()` writes `network.log` entries into this table; `load()` reads them back into `network.log`. That means *the propagation code appends to `network.log` as it changes truth values* — `action`/`target`/`value` are almost certainly `"RETRACT" | "ASSERT" | "CASCADE"`, node id, and `"IN"/"OUT"`. But the code that produces those log entries is in `network.py`, not `storage.py`.

## Where to read the real implementation

To close the gap, open these specific regions:

| File | Range | What to look for |
|---|---|---|
| `reasons/network.py` | around `:148` | Body of `retract()` — expect it to set the new state, walk `node.dependents`, and call a shared recompute helper. |
| `reasons/network.py` | near `assert_node` definition | The "flip to IN" path; same cascade geometry with reversed polarity. |
| `reasons/network.py` | wherever `_propagate` / `_recompute` / `_evaluate` exists | The per-node predicate: `IN` iff **any** justification has all `antecedents` IN **and** all `outlist` nodes OUT (or absent from network — see `test_outlist_node_not_in_network`). |
| `reasons/network.py` | wherever `_rebuild_dependents` is defined | Builds `Node.dependents` from both `antecedents` and `outlist`. |
| `reasons/api.py` | `retract_node` | The thin `load → mutate → save` wrapper used by `mcp_server.py` and CLI. |
| `reasons/pg.py` | `:357` `retract_node` | The Postgres duplicate of the cascade — a good cross-check to confirm the algorithm. |

## Behavior the missing code must satisfy (from tests)

- **Outlist semantics**: `X` is `IN` iff some justification has all `antecedents` IN *and* all `outlist` IDs OUT *or absent* (`test_outlist_node_not_in_network`).
- **Bidirectional cascade**: asserting an outlist node retracts dependents (`test_assert_outlist_node_retracts_dependent`) and retracting it restores them (`test_retract_outlist_node_restores_dependent`).
- **Multi-justification survival**: a node with a surviving alternate justification stays `IN` even if one justification is defeated (`test_alternate_justification_survives_outlist`).
- **Cascade transitivity**: outlist → dependent → dependent's dependent all flip (`test_outlist_cascade_through_chain`).
- **`remove_justification` reuses the same cascade**: `test_remove_propagates_cascade` requires the dependent index to be cleaned and downstream nodes re-evaluated via the same mechanism.

Without the body of `network.py`, we know the *contract* but not the *mechanism* (BFS? fixpoint loop? single-leaf recompute?). That is the exact observation gap the prompt flags.

## Topics to Explore

- [file] `reasons/network.py` — Contains the real `retract`, `assert_node`, and the shared propagation helper; the observations only surface the signature at line 148.
- [function] `reasons/network.py:_rebuild_dependents` — Builds the `Node.dependents` index (from both `antecedents` and `outlist`) that all cascade logic walks; called after SQLite load.
- [function] `reasons/network.py:assert_node` — The complementary "flip to IN" propagation path; completely absent from the observations but exercised by every outlist cascading test.
- [function] `reasons/pg.py:retract_node` — Postgres-backend mirror of the same algorithm; cross-referencing it against `Network.retract` will reveal the canonical recompute predicate.
- [file] `reasons/api.py` — Houses the `retract_node` wrapper that `mcp_server.py:154` delegates to (`load → net.retract → save`).

## Beliefs

- `retract-returns-changed-set` — `Network.retract()` at `reasons/network.py:148` returns `list[str]` of node IDs whose `truth_value` changed during the cascade, not just the retracted node.
- `propagation-walks-node-dependents` — Cascade propagation uses each `Node.dependents` set, populated from both `antecedents` and `outlist` of every justification, as verified by `test_remove_cleans_dependents` and `test_remove_outlist_cleans_dependents`.
- `storage-does-not-propagate` — `reasons/storage.py` only persists the result of propagation (via `propagation_log` and `nodes.truth_value`); it never recomputes truth values itself.
- `api-retract-node-delegates-to-network` — `reasons/mcp_server.py:154` shows `api.retract_node(node_id, reason, db_path)` is the single API entry; the CLI/MCP both funnel through it into `Network.retract`.
- `outlist-violation-drives-retraction` — A node is `OUT` when any `outlist` ID is `IN`, and `IN` when all outlist IDs are `OUT` or absent (`test_outlist_node_not_in_network`); this predicate is the core of the missing recompute logic.
- `propagation-implementation-missing-from-observations` — The bodies of `Network.retract`, `Network.assert_node`, and `Network._rebuild_dependents` are not present in the gathered code; only their call contracts and behavioral tests are.
