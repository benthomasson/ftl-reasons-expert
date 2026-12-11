---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-11
---

# Topic: Trace where an accepted proposal updates `proposals.status` and applies the corresponding network mutation and propagation cascade.

## Trace: accepted proposal → `proposals.status` → network mutation → propagation cascade

### 1. Entry points

There are two observed `accept_proposal` definitions:

- `reasons/api.py:6438` — `def accept_proposal(...)`
- `reasons/mcp_server.py:484` — `def accept_proposal(proposal_id: str, voter: str = "") -> str:`

The MCP version is a separate entry point/wrapper, but its body is not included in the observations, so the exact delegation path into `reasons/api.py:accept_proposal` cannot be confirmed from the provided excerpt.

The proposal-generation flow in `reasons/propose_update.py` only produces proposal dicts and markdown commands. It does **not** update `proposals.status`; that happens later in the acceptance path.

### 2. Where `proposals.status` becomes `'accepted'`

The observed SQL write for acceptance is:

- `reasons/api.py:6592`

```sql
UPDATE proposals SET status = 'accepted', updated_at = ?, ...
```

This is the only observed match that sets `proposals.status` to `'accepted'`.

Nearby status writes in the same file are:

- `reasons/api.py:6486` — sets status to `'stale'`
- `reasons/api.py:6592` — sets status to `'accepted'`
- `reasons/api.py:6635` — sets status to `'rejected'`
- `reasons/api.py:6678` — sets status to `'withdrawn'`

Because `accept_proposal` begins at line 6438 and the accepted-status SQL is at line 6592, the acceptance path appears to perform some validation/staleness handling before the final status update. However, the exact branch logic and ordering are not visible because the body of `reasons/api.py:accept_proposal` is not included.

The proposals table is indexed on status:

- `reasons/storage.py:142`

```sql
CREATE INDEX IF NOT EXISTS idx_proposals_status ON proposals (status);
```

### 3. Where the network mutation and propagation cascade occur

The exact network mutation call made by `accept_proposal` is **not visible** in the supplied observations. The observations do not include the `reasons/api.py` body between the function definition at line 6438 and the accepted-status update at line 6592, so we cannot directly see whether acceptance calls `network.retract`, `network.supersede`, `network.add_node`, `network.add_justification`, or another mutation method.

What is visible is the core mutation machinery in `reasons/network.py`:

- `Network.retract(node_id, reason)` marks a node `OUT`, stores retraction metadata, logs the retraction, then calls:
  ```python
  changed.extend(self._propagate(node_id))
  ```
- `Network.assert_node(node_id)` marks a node `IN`, clears retraction metadata, logs the assertion, then calls:
  ```python
  changed.extend(self._propagate(node_id))
  ```
- `Network.supersede(old_id, new_id, transitive=False)` adds the new node to the old node’s outlist, recomputes truth, and calls `_propagate(target_id)` when the truth value changes.
- `Network.add_justification(...)` is another mutation path that updates justifications and is expected to propagate, though the excerpt is truncated at the start of that method.

The propagation cascade depends on `node.dependents`, the reverse dependency index. That index is built from justifications:

- `Network._rebuild_dependents()` resets `node.dependents` and rebuilds it from every justification’s `antecedents` and `outlist`.
- `Network.add_node(...)` also registers new dependencies when adding a node.

So the cascade shape is:

```text
accepted proposal
  -> proposal-specific network mutation
  -> affected node's truth value changes
  -> Network._propagate(changed_node_id)
  -> walk node.dependents reverse index
  -> recompute dependent truth values
  -> repeat until no more changes
```

However, `_propagate` itself is not included in the observed `network.py` excerpt. The provided `network.py` content stops at line 500, while `_propagate`, `_compute_truth`, and later mutation methods are beyond that range.

### 4. What is missing to complete the trace exactly

To trace the exact accepted-proposal path end-to-end, the following missing pieces are needed:

- `reasons/api.py:accept_proposal` body, especially lines 6438–6600, to see the order of:
  - proposal validation
  - stale handling
  - network mutation call
  - `UPDATE proposals SET status = 'accepted'`
  - transaction commit/rollback behavior
- `reasons/network.py:_propagate`, beyond line 500, to see the queue traversal and truth-value recomputation.
- `reasons/network.py:_compute_truth`, to see how justifications and outlists determine IN/OUT.
- `reasons/mcp_server.py:accept_proposal` body, to see how the MCP wrapper delegates to the API layer.
- Any repository/DB layer that persists the in-memory `Network` after mutation.

## Topics to Explore

- [function] `reasons/api.py:accept_proposal` — Inspect the exact ordering of stale checks, network mutation, and the accepted-status SQL update.
- [function] `reasons/network.py:_propagate` — Understand how the dependents reverse index drives the cascade and which nodes are recomputed.
- [function] `reasons/network.py:supersede` — Determine whether accepted update proposals replace old beliefs via the outlist/supersession mechanism.
- [file] `reasons/mcp_server.py` — Verify how the MCP `accept_proposal` wrapper calls into the API layer.
- [general] `proposal-transaction-boundaries` — Determine whether the `proposals.status` update and network mutation are atomic or can diverge on failure.

## Beliefs

- `accepted-status-write-is-in-api-py-line-6592` — Among the observed matches, the only SQL setting `proposals.status` to `'accepted'` is at `reasons/api.py:6592`.
- `accept-proposal-has-two-definitions` — `accept_proposal` is defined in both `reasons/api.py` and `reasons/mcp_server.py`.
- `network-retract-calls-propagate` — `Network.retract` sets a node to `OUT` and then calls `_propagate(node_id)` to cascade to dependents.
- `network-supersede-propagates-when-truth-changes` — `Network.supersede` calls `_propagate(target_id)` only when the target node’s computed truth value changes.
- `dependents-index-includes-outlist-nodes` — `Network._rebuild_dependents` registers a node as a dependent of both its justification antecedents and its outlist nodes.
