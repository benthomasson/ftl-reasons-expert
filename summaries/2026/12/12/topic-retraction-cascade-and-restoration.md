---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: The defining behavior: OUT cascades to invalid dependents; IN triggers incremental restoration without rederivation.

## Defining behavior

This codebase implements a Truth Maintenance System-style belief network: each node/belief has a `truth_value` of `IN` or `OUT`, zero or more justifications, and a reverse `dependents` set. The defining behavior is:

- **Retracting a node to `OUT` invalidates and cascades to dependent beliefs.**
- **Asserting a node back to `IN` incrementally restores dependents by re-evaluating their justifications, not by re-deriving them from scratch.**

### 1. The graph encodes justification dependencies

A node is `IN` if any of its justifications is valid (`reasons/__init__.py:30`). A premise with no justifications is `IN` by default (`reasons/__init__.py:31`).

For `SL` justifications:

- The node is `IN` only if **all antecedents** are `IN` (`reasons/__init__.py:11`, `reasons/__init__.py:20`).
- Any node in the `outlist` must be `OUT`; if an outlist node comes `IN`, the justification becomes invalid and the dependent goes `OUT` (`reasons/__init__.py:16-21`, `reasons/derive.py:35-37`).

This is important because dependency propagation is not just “positive support.” A node also depends on negative/outlist conditions. When a node changes status, both positive and negative dependents can be affected.

### 2. The `dependents` reverse index drives propagation

Each node has a `dependents` set (`reasons/__init__.py:38`). `_rebuild_dependents()` reconstructs that reverse index from all justifications, adding a dependent to both antecedent nodes and outlist nodes (`reasons/network.py:27-42`).

`verify_dependents()` checks the live `dependents` index against what the justifications imply (`reasons/network.py:44-66`). The tests exercise every mutation path to keep that index consistent, including retract/restore, add justification, challenge, defend, summarize, and storage round-trips (`tests/test_dependents_integrity.py`, especially `TestMutationPathIntegrity.test_after_retract_and_restore` and `TestStorageRoundTripDependents`).

So the reverse index is the mechanism that lets a status change propagate only to affected beliefs rather than scanning or rebuilding the whole network.

### 3. `OUT` cascades to invalid dependents

When a belief is retracted, it becomes `OUT`. The API contract is explicit: `retract_belief` “Retract a belief, cascading OUT to all dependents” (`reasons/mcp_server.py:147`). The network docs say retraction cascades: when a node goes `OUT`, dependents are recomputed (`reasons/network.py:6`).

The derived-belief documentation describes the same behavior: when a base premise is retracted, all derived conclusions that depend on it cascade `OUT` (`reasons/derive.py:37`).

Thus, when node `A` goes `OUT`:

1. `A.truth_value` becomes `OUT`.
2. Nodes reachable through `A.dependents` are inspected.
3. A dependent whose justification required `A` to be `IN` loses that justification.
4. If no other valid justification supports the dependent, it also goes `OUT`.
5. That new `OUT` can propagate further through the dependent graph.

There is also the inverse case for outlist dependencies: if `A` was an outlist condition, `A` going `OUT` can make a dependent justification valid again. The code explicitly notes this around challenge handling: the outlist makes the challenge go `OUT`, which restores something else (`reasons/network.py:626`). So “OUT cascades” means status changes propagate according to justification polarity, not that every dependent blindly becomes `OUT`.

### 4. `IN` restores incrementally without rederivation

When a retracted belief is asserted back to `IN`, the system propagates restoration. `assert_belief` is documented as “Assert a retracted belief back to IN, cascading restoration to dependents” (`reasons/mcp_server.py:161`). `assert_node` is described as “Mark a node IN and propagate restoration” (`reasons/network.py:182`).

The critical design point is in `reasons/network.py:8`: retracted nodes stay in the network, which “enables restoration without rederivation.”

That means:

- The node and its justifications are preserved while it is `OUT`.
- Restoring it does not create a new node or reconstruct its derivation.
- The system flips it back to `IN` and re-evaluates dependent justifications through the `dependents` index.
- Dependents whose justification conditions are satisfied again can be restored to `IN`.

The public API exposes this as incremental state changes: `reasons/api.py:482` documents return values of `{"changed", "went_out", "went_in", "restoration_hints"}`, and `reasons/api.py:509` returns exactly those fields. `reasons/propose_update.py:231-247` also reads and reports `restored` entries.

The excerpt does not include the full body of the cascade traversal, so the exact worklist/order is not visible here. But the contract, reverse-index construction, tests, and API surface all support the same model: **OUT invalidates dependents; IN re-validates and restores them using the retained graph.**

## Topics to Explore

- [file] `reasons/network.py` — Inspect `retract`, `assert_node`, and the propagation code to see the exact cascade worklist and ordering.
- [function] `reasons/network.py:_rebuild_dependents` — Confirms how antecedents and outlist entries become reverse dependents.
- [file] `tests/test_dependents_integrity.py` — Shows integrity invariants across retract/restore, add-justification, challenge/defend, and storage round-trips.
- [general] `restoration-hints` — Explore how `api.py` and `propose_update.py` expose `went_in`, `went_out`, and restored beliefs to callers.
- [file] `reasons/derive.py` — Read the outlist semantics to understand why a node going `OUT` can sometimes restore a dependent.

## Beliefs

- `out-cascade-uses-dependents-reverse-index` — Retraction propagation targets nodes recorded in each node’s `dependents` set, which `_rebuild_dependents` builds from both antecedents and outlist entries.
- `retracted-nodes-remain-in-network` — Nodes marked `OUT` are retained in the network so they can later be restored without rederivation.
- `in-status-requires-valid-justification` — A node is `IN` only if at least one justification is valid; a premise with no justifications is `IN` by default.
- `outlist-inversion-can-restore-dependents` — A justification with an outlist entry is invalid when the outlist node is `IN`, so that outlist node going `OUT` can restore the dependent.
- `retract-restore-keeps-dependents-consistent` — The test suite retracts and restores a node and verifies the `dependents` index remains consistent.
