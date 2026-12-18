---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Distinguish the logical retraction propagation (`network.py:149`) from relational `ON DELETE CASCADE`, since both are called "cascade" in the codebase.

## Two different “cascades”

The word “cascade” is overloaded here. In `reasons/network.py` it means **logical truth-value propagation through a justification/dependency graph**. In `reasons/pg.py` it means **SQL referential action on row deletion**. They operate at different layers and are triggered by different operations.

### Logical retraction propagation: `network.py:149`

`Network.retract()` is documented at `reasons/network.py:149` as:

> “Mark a node OUT and propagate the retraction cascade.”

What it actually does:

1. Looks up the node in the in-memory `self.nodes` graph.
2. Sets the node’s logical truth state: `node.truth_value = "OUT"`.
3. Marks metadata and timestamps:
   - `node.metadata["_retracted"] = True`
   - `node.retracted_at = now`
   - `node.updated_at = now`
4. Optionally stores a `retract_reason`.
5. Calls `self._propagate(node_id)` and returns the list of changed node IDs.

This is a **semantic/belief-state operation**. It does **not delete the node or its justifications**. It changes the node’s truth value and then asks the network propagation logic to recompute dependent nodes that were registered when nodes were added.

The dependency graph is built in `add` logic around `reasons/network.py` when justifications are processed: for each justification, the node registers itself as a dependent of every `antecedent` and every `outlist` node. That is why retraction can affect derived conclusions: those derived nodes depend on the retracted node through their justifications.

The inverse operation is `assert_node()`, which marks a node `"IN"`, clears retraction metadata, and propagates restoration. The API docs also describe cascade impact as tracking both nodes going `OUT` and nodes going `IN` (`reasons/api.py:517-518`, `reasons/api.py:585`). So this “cascade” is really **truth-value recomputation over a dependency graph**, not deletion.

### Relational `ON DELETE CASCADE`: `pg.py:49`

The only observed SQL `ON DELETE CASCADE` is in `reasons/pg.py:49`, inside the `rms_justifications` table definition:

```sql
FOREIGN KEY (node_id, domain_id) REFERENCES rms_nodes(id, domain_id) ON DELETE CASCADE
```

This is a **database referential action**. It means:

- If a row in `rms_nodes` is deleted,
- then matching rows in `rms_justifications` are automatically deleted by PostgreSQL.

That is physical row cleanup. It has nothing to do with `IN`/`OUT` truth values. It also is not triggered by `Network.retract()`, because `retract()` updates a node’s truth state; it does not issue a SQL `DELETE` against `rms_nodes`.

Also note that the SQLite schema in `reasons/storage.py` declares foreign keys at lines `45`, `81`, and `89` without `ON DELETE CASCADE`. So the relational-cascade behavior is not uniformly present across storage backends in the observed schema.

### Why the naming is confusing

The codebase uses “cascade” overwhelmingly for the logical operation. The search results show `129` total `cascade` mentions, but only one `ON DELETE CASCADE`. Examples like:

- `reasons/mcp_server.py:180` — “Shows the cascade: which beliefs would change truth values.”
- `reasons/api.py:475` — “Retract a node and cascade.”
- `reasons/pubsub.py:5` — “intermediate cascade states — only the final stable state is visible.”

all refer to the logical truth-value propagation, not SQL deletion.

A useful rule of thumb:

- **“retraction cascade” / “cascade impact” / “cascade OUT”** → logical truth-value propagation through `justifications`, `antecedents`, `outlist`, and `dependents`.
- **`ON DELETE CASCADE`** → database row deletion behavior for foreign-key children.

The missing piece is the body of `Network._propagate()`: the observations show that `retract()` calls it, but the exact queueing/recomputation algorithm is not included. That is needed to understand precisely how multi-level logical propagation stabilizes.

## Topics to Explore

- [function] `reasons/network.py:_propagate` — The actual logical recomputation algorithm behind `retract()` and `assert_node()`; the snippet shows the call site but not the implementation.
- [file] `reasons/pg.py` — Full PostgreSQL schema context around `rms_justifications` and the `ON DELETE CASCADE` foreign key.
- [file] `reasons/storage.py` — Compare SQLite foreign-key declarations at lines 45, 81, and 89, which do not declare `ON DELETE CASCADE`.
- [file] `reasons/api.py` — API-level cascade impact reporting, including tracking nodes that go `OUT` versus `IN`.
- [general] `truth-value-semantics` — How `IN`/`OUT`, justifications, antecedents, and outlist entries define belief propagation.

## Beliefs

- `logical-retraction-is-not-row-deletion` — `Network.retract` changes `truth_value`, retraction metadata, and timestamps, but does not issue a SQL `DELETE`.
- `retract-invokes-logical-propagation` — `Network.retract` calls `_propagate(node_id)` and returns the root node plus propagated changed node IDs.
- `justification-dependencies-drive-propagation` — During node addition, antecedents and outlist nodes gain the new node as a dependent, enabling retraction propagation.
- `pg-justifications-fk-uses-on-delete-cascade` — `rms_justifications` declares a foreign key to `rms_nodes` with `ON DELETE CASCADE` at `reasons/pg.py:49`.
- `sqlite-foreign-keys-do-not-declare-cascade` — SQLite foreign keys in `reasons/storage.py` at lines 45, 81, and 89 do not specify `ON DELETE CASCADE`.
