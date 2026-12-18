---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Function: remove_justification in reasons/pg.py

## Purpose

`remove_justification` deletes a single justification row from a derived belief and then maintains consistency of the dependency network.

A node with no justifications is a premise and is always `IN`. A node with one or more justifications is derived; each justification is an alternative support path. This method lets a caller remove one alternative support without converting the node to a premise or retracting it outright. It enforces that a derived node keeps at least one justification, recomputes the node’s truth value after removal, propagates any truth change to dependents, logs the operation, and commits.

## Contract

**Preconditions**

- `self.conn` is an open PostgreSQL connection with the expected schema.
- `node_id` exists in `rms_nodes` for `self.domain_id`.
- The node has at least one justification. If it has none, it is a premise and removal is invalid.
- The node must have at least two justifications before removal, otherwise the method refuses to delete the only support.
- `index` must identify a justification in the list ordered by `rms_justifications.id` ascending.
- The caller has not mixed in unsupported concurrent writes for the same node’s justifications. See caveats below.

**Postconditions on success**

- Exactly one row from `rms_justifications` is intended to be deleted.
- The node’s `truth_value` is recomputed from the remaining justifications.
- If the node’s truth value changed, `rms_nodes.truth_value` is updated and dependents are propagated.
- A `remove-justification` entry is written to `rms_propagation_log`.
- The transaction is committed.
- A summary dictionary is returned.

**Invariants in the normal single-writer path**

- The node remains derived: removal is rejected if it would leave zero justifications.
- Only the selected justification is deleted; other justifications are untouched.
- The node’s truth is consistent with its remaining justifications after the call.
- Dependents are updated only when the node’s truth value changes.
- The method does not update node metadata, access tags, timestamps, nogoods, or retraction state.

## Parameters

- `node_id: str`
  - The belief ID to mutate.
  - Scoped by `self.domain_id` in the initial node and justification queries.
  - If no matching node exists in the domain, `KeyError` is raised.

- `index: int`
  - Zero-based index into the node’s justifications ordered by `rms_justifications.id`.
  - It indexes all justifications, not just currently valid ones. Removing an invalid justification may leave the truth value unchanged.
  - Negative or out-of-range indices raise `IndexError`.
  - The code does not type-check `index`. Passing a non-integer can raise `TypeError` during comparison or list indexing. `bool` behaves like `0`/`1`.
  - For a node with exactly one justification, an invalid index can raise `IndexError` before the one-justification guard is reached; a valid index raises `ValueError`.

## Return Value

On success, returns a dictionary:

```python
{
    "node_id": node_id,
    "old_truth_value": old_value,
    "new_truth_value": new_value,
    "removed": {
        "type": jtype,
        "antecedents": ants,
        "outlist": outs,
        "label": label or "",
    },
    "remaining": len(justs) - 1,
    "changed": changed,
}
```

Details:

- `old_truth_value`: the node’s `truth_value` read before deletion.
- `new_truth_value`: the value computed by `_compute_truth` after deletion.
- `removed.type`: `'SL'` or `'CP'` from the deleted justification.
- `removed.antecedents` / `removed.outlist`: parsed JSON arrays from the deleted row.
- `removed.label`: the label, or `""` if falsy/null.
- `remaining`: `len(justs) - 1` based on the pre-delete query, not a fresh `COUNT(*)` after deletion.
- `changed`: node IDs whose truth value changed. If the target node changed, it is first; then propagated `went_out` and `went_in` nodes are appended. Empty if no truth value changed.

The return value does not include the database ID of the removed justification.

## Algorithm

1. Set `pid = self.domain_id`.
2. Open a cursor.
3. Select the target node’s current `truth_value` by `(id, domain_id)`.
   - If no row exists, raise `KeyError`.
4. Select all justifications for the node/domain:

   ```sql
   SELECT id, type, antecedents, outlist, label
   FROM rms_justifications
   WHERE node_id = %s AND domain_id = %s
   ORDER BY id
   ```

5. If there are zero justifications, raise `ValueError` because the node is a premise.
6. Validate `index` against the fetched list length. Raise `IndexError` if negative or too large.
7. If there is exactly one justification, raise `ValueError` because removing it would leave a derived node with no support.
8. Select `target = justs[index]` and unpack `j_id, jtype, ants, outs, label`.
9. If `antecedents` or `outlist` came back as JSON strings, decode them with `json.loads`.
10. Delete the selected justification:

    ```sql
    DELETE FROM rms_justifications WHERE id = %s
    ```

    Note that the `DELETE` is by justification primary key only, not `(id, domain_id)`. This relies on `j_id` having come from the domain-scoped select above.

11. Recompute the node’s truth value via `self._compute_truth(cur, node_id)`.  
    `_compute_truth` treats the node as `IN` if any remaining justification has all antecedents `IN` and all outlist nodes `OUT`; otherwise it returns `OUT`. In the normal path there is at least one remaining justification. The type `SL`/`CP` is not used by `_compute_truth` in the shown code.

12. If `old_value != new_value`:
    - Update `rms_nodes.truth_value`.
    - Append `node_id` to `changed`.
    - Call `self._propagate(cur, node_id)`.
    - Extend `changed` with `went_out` and `went_in`.

13. Always write a propagation log entry via `self._log(cur, "remove-justification", node_id, new_value)`.
14. Exit the cursor context.
15. Commit the connection transaction with `self.conn.commit()`.
16. Return the summary dictionary.

## Side Effects

- Deletes one row from `rms_justifications`.
- May update `rms_nodes.truth_value` for the target node.
- May update `rms_nodes.truth_value` for downstream dependents through `_propagate`.
- Inserts one `remove-justification` row into `rms_propagation_log`.
- `_propagate` inserts `propagate` log rows for each dependent whose truth changes.
- Commits the transaction, making all changes durable.
- Leaves node metadata, access tags, `updated_at`, nogood state, and retraction metadata unchanged.

## Error Handling

Raised exceptions propagate to the caller:

- `KeyError`: node does not exist in the current domain.
- `ValueError`: node has no justifications and is a premise.
- `IndexError`: `index` is negative or greater than/equal to the justification count.
- `ValueError`: node has exactly one justification and a valid index was supplied.
- `TypeError`: `index` is not comparable/indexable as an integer in the expected way.
- `json.JSONDecodeError`: possible if a justification JSON field is returned as a malformed string; with proper `JSONB` data this should not occur.
- PostgreSQL/psycopg errors: missing tables, connection failures, constraint failures, transaction failures, commit failures, etc.

Important transaction caveat: this method does **not** explicitly roll back on exception. The `with self.conn.cursor() as cur` block closes the cursor but does not itself commit or roll back the connection. If an exception occurs after the `DELETE` but before `commit`, the transaction may remain open/uncommitted or aborted. If `PgApi` is used as a context manager, `PgApi.__exit__` rolls back when the exception escapes. If the caller catches the exception internally, the caller must explicitly roll back or otherwise avoid committing the partially applied transaction.

The `DELETE` row count is not checked. In normal single-writer use the row exists. Under concurrent deletion of the same justification, the `DELETE` could affect zero rows without raising.

## Usage Patterns

Typical caller flow:

1. Call `show_node(node_id)` or otherwise inspect the node’s justifications.
2. Confirm the node is derived and has multiple justifications.
3. Choose the zero-based justification index in `ORDER BY rms_justifications.id` order.
4. Call `remove_justification(node_id, index)`.
5. Handle `KeyError`, `ValueError`, and `IndexError` as user-facing validation errors.
6. Use `changed` to report which beliefs were retracted/restored by propagation.
7. If the call raises after starting the transaction, roll back unless the surrounding `PgApi` context manager handles it.

This method is not idempotent. Removing index `0` twice changes which justification is removed the first time and then usually fails or removes a different justification depending on the remaining count.

If the caller wants to remove the last justification, they should use `convert_to_premise` or `retract_node` instead, which the error message explicitly suggests.

Because this method commits internally, it is a transaction boundary. It cannot be composed with other `PgApi` mutations into a larger caller-managed transaction without changing the code.

## Assumptions and Caveats

- **No row locking.** The method does not use `SELECT ... FOR UPDATE`. The justification list and count are snapshot-based. Concurrent inserts/deletes for the same node can make `remaining` inaccurate and can even violate the “at least one justification remains” assumption.
- **`remaining` is snapshot-derived.** It is computed as `len(justs) - 1`, not re-queried after deletion.
- **No `_retracted` check.** The method does not inspect node metadata for `_retracted`. If called on a retracted node with justifications, `_compute_truth` can produce `IN` and update `truth_value` to `IN` without clearing `_retracted`.
- **No access-tag recomputation.** Removing a justification does not re-evaluate `access_tags` that may have been inherited from antecedents during creation.
- **No timestamp update.** It does not update `rms_nodes.updated_at` or other lifecycle timestamps.
- **Index ordering is serial-ID ordering.** If earlier justifications are deleted, later indices shift. Callers should not cache indices across mutations.
- **Deletion by justification ID only.** This is safe in normal use because `j_id` came from a domain-scoped query, but the `DELETE` itself does not include `domain_id`.

## Topics to Explore

- [file] `reasons/pg.py` — The full PostgreSQL backend, especially how mutations commit and how propagation is structured.
- [function] `reasons/pg.py:_compute_truth` — How remaining justifications are evaluated into `IN`/`OUT`, including antecedent/outlist semantics.
- [function] `reasons/pg.py:_propagate` — The BFS algorithm that updates dependent beliefs after a truth-value change.
- [function] `reasons/pg.py:show_node` — How justifications are ordered and displayed, which determines which `index` a caller should pass.
- [file] `tests/test_remove_justification.py` — Concrete expected behavior and edge cases for this operation.

## Beliefs

- `remove-justification-rejects-premises` — It raises `ValueError` when the target node has zero justifications.
- `remove-justification-preserves-derived-status` — In the normal single-writer path it raises `ValueError` rather than deleting a node’s only justification.
- `remove-justification-orders-by-serial-id` — The `index` parameter selects from justifications ordered by `rms_justifications.id`.
- `remove-justification-deletes-by-justification-id` — The SQL deletion targets the selected `rms_justifications.id` directly.
- `remove-justification-propagates-only-on-truth-change` — `_propagate` is invoked only when the node’s truth value changes.
