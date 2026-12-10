---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Topic: Determine whether the broader `Network` class has any transactional cleanup for partially applied mutations.

## Determination

Based on the observations, the `Network` class does **not** appear to have transactional cleanup for partially applied in-memory mutations.

The class is defined at `reasons/network.py:17` as `class Network:`. Its visible mutation methods are:

- `add_node(...)`
- `retract(...)`
- `assert_node(...)`

These methods mutate `Network` state directly and immediately, then propagate changes. In the observed portion of `reasons/network.py`, there is no `try/except/finally`, snapshot restoration, rollback, undo log, or compensating cleanup around those mutations.

Key evidence:

- `add_node(...)` constructs the node, mutates existing nodes’ `dependents` sets, inserts into `self.nodes[id]`, computes hashes/tags/truth, and logs. There is no visible rollback if a later step fails.
- `retract(...)` sets `node.truth_value = "OUT"`, writes metadata, logs, and calls `_propagate(node_id)`. If propagation fails midway, the node remains retracted.
- `assert_node(...)` similarly sets `truth_value = "IN"`, updates metadata, logs, and propagates. There is no visible compensating action.
- `_rebuild_dependents()` and `verify_dependents()` are consistency utilities: one rebuilds the reverse index; the other reports mismatches. They are **not** transactional rollback mechanisms.
- `reasons/network.py` imports only `deque`, `datetime`, `timezone`, and local model classes. No transaction/snapshot/rollback framework is imported.
- `reasons_lib/network.py` only re-exports `reasons.network`, so it adds no cleanup behavior.

Transaction-related matches elsewhere do not establish `Network`-level cleanup:

- `reasons/api.py` has several `conn.commit()` calls, e.g. lines `1025`, `1052`, `1098`, `2361`, `6000`, `6089`, `6173`, `6251`, `6317`. These appear to be database persistence commits, not rollback of in-memory `Network` mutations.
- `reasons/pubsub.py` documents before/after snapshots around write transactions, e.g. lines `4`, `8`, `21`, `24`, `43`, `94`, but this is event/diff behavior, not `Network` rollback.
- `reasons/mcp_server.py:471` references proposal snapshots, not `Network` mutation cleanup.

**Caveat:** `reasons/network.py` has `1002` total lines, but only the first `300` were returned. The full class cannot be conclusively audited from the observations alone. We should inspect the remaining lines and mutation call sites to confirm there is no later `save`, `load`, `restore`, `undo`, or transaction-wrapper method. The search results are also truncated: `total_count` is `219`, but only a subset of matches is shown.

So the best-supported conclusion is: **the observed `Network` mutation path is non-transactional; cleanup/rollback, if it exists, would have to live outside the `Network` class or in unobserved later lines.**

## Topics to Explore

- [file] `reasons/network.py` — Review the remaining ~700 lines for any later snapshot/restore/rollback methods or transaction wrappers.
- [function] `reasons/network.py:add_node` — Inspect exact mutation order and potential exceptions before and after `self.nodes[id] = node`.
- [function] `reasons/network.py:retract` — Check whether exceptions during `_propagate` can leave a node partially retracted.
- [file] `reasons/api.py` — Determine whether `conn.commit()` sites wrap `Network` mutations or only persist database records.
- [general] `in-memory-network-mutation-boundaries` — Identify callers that mutate `Network` and whether they reconstruct the network on failure.

## Beliefs

- `network-mutations-are-in-place` — `add_node`, `retract`, and `assert_node` directly mutate `Network.nodes`, node truth values, metadata, and propagation state without visible rollback.
- `network-has-no-transaction-imports` — `reasons/network.py` imports only `collections`, `datetime`, and local model classes, not transaction/snapshot infrastructure.
- `verify-dependents-detects-inconsistency-not-rollback` — `verify_dependents` returns error strings comparing live and expected dependents; it does not undo mutations.
- `reasons-lib-network-is-reexport-only` — `reasons_lib/network.py` is a wildcard re-export of `reasons.network`.
- `api-conn-commit-is-persistence-layer` — `conn.commit()` calls in `reasons/api.py` commit database writes and are not evidence of `Network`-level transactional cleanup.
