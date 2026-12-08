---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Why `_propagate` is tolerant rather than strict, and how forward references are expected to arise at runtime

## Why `_propagate` is tolerant rather than strict

`_propagate` is defined in `reasons/network.py:927` and is the common recomputation walk used after mutations such as `retract` / `assert_node` (`reasons/network.py:178`, `reasons/network.py:201`), and many other mutation paths (`reasons/network.py:485`, `:529`, `:608`, `:693`, `:749`). Its job is to walk the reverse dependency index (`Node.dependents`) and recompute affected nodes.

The tolerance is deliberate:

- The reverse index is a derived, best-effort index, not the source of truth. The source of truth is node justifications. `Network.verify_dependents` exists to detect inconsistency, while `_propagate` must keep working even if the live index is imperfect.
- `tests/test_dangling_dependents.py` is effectively the executable spec: dangling dependents must be skipped with a warning, not crash with `KeyError`.
  - `test_retract_with_single_dangling_dependent` and `test_assert_with_single_dangling_dependent` verify no crash.
  - `test_single_warning_logged` / `test_warning_includes_parent_node_id` verify a `warn` log entry is emitted, including the parent node id and `"dangling"` in the message.
  - `TestDanglingDependentPropagationContinues` verifies valid dependents still update past a dangling reference in retract, assert, chain, and diamond cases.
  - `test_dangling_not_in_changed_list` verifies ghost IDs never appear in the returned `changed` list.
  - `test_dangling_does_not_enter_visited` verifies a dangling ID is not treated as a processed real node, so it is not incorrectly skipped if it later becomes real.

So “strict” would mean indexing `self.nodes[dep_id]` unconditionally and aborting the cascade on a stale edge. “Tolerant” means: log the dangling reference, skip it, and continue updating every valid dependent reachable through the rest of the graph. This is appropriate because a missing node has no truth value to recompute; crashing would prevent unrelated valid nodes from being repaired.

Do not confuse this with the CLI `--strict` checks in `reasons/cli.py:1245` and `:3887`; those are citation/validation controls, not propagation semantics.

## How forward references arise at runtime

A forward reference here means an ID referenced by the graph before that node is present in `Network.nodes`. The code explicitly allows the graph representation to be temporarily incomplete:

- `Network.add_node` registers reverse dependencies only when the referenced antecedent/outlist node already exists:

  ```python
  if ant_id in self.nodes:
      self.nodes[ant_id].dependents.add(id)
  ```

  The same guard exists for `out_id`. Therefore, adding a node whose justification names a not-yet-loaded node does not create a reverse edge to a missing node.

- `_rebuild_dependents` similarly rebuilds reverse edges only when the endpoint exists in `self.nodes`. It does not require full referential integrity; it materializes only edges whose endpoints are currently known.

- The most explicit to-the-point test is `test_dangling_does_not_enter_visited` in `tests/test_dangling_dependents.py`: it manually makes `"ghost"` appear in `a.dependents`, propagates while `"ghost"` does not exist, then later adds `"ghost"` as a real node and verifies normal propagation works.

This is the expected runtime shape: during incremental loading/import/deserialization, or after a partial repair, a dependent ID may be present before the corresponding `Node` object is materialized. `_propagate` should treat that as “not available yet”, warn, skip it, and not let it corrupt the visited/changed sets.

Important caveat: the observations do not include the actual body of `_propagate` at `reasons/network.py:927`, nor the PG implementation at `reasons/pg.py:3017`, nor a concrete importer/loader that creates dangling `dependents` in production. The tests directly construct dangling dependents, and the visible `add_node` logic only guards against absent antecedents; it does not show a production path that inserts a reverse edge before the dependent node exists. So the exact loader path is inferred, not proven from the provided snippets. The missing pieces are the `_propagate` bodies and the import/persistence code that reconstructs `dependents`.

## Topics to Explore

- [function] `reasons/network.py:_propagate` — Inspect the actual body at line 927 to confirm warning, skip, visited-set, and queue behavior.
- [function] `reasons/pg.py:_propagate` — Compare the PostgreSQL backend implementation at line 3017 against the in-memory network behavior.
- [file] `reasons/import_agent.py` — Look around the propagation references, especially line 402, to find where import-time partial graph state may produce forward references.
- [function] `reasons/network.py:_rebuild_dependents` — Understand when reverse edges are reconstructed and when forward references are intentionally omitted.
- [file] `tests/test_dangling_dependents.py` — Use this as the authoritative behavioral spec for dangling dependents, warnings, continuation, and visited-set semantics.

## Beliefs

- `propagate-tolerates-missing-dependents` — `_propagate` at `reasons/network.py:927` is expected to skip dependent IDs not present in `Network.nodes` instead of raising `KeyError`.
- `propagation-logs-dangling-dependents` — Dangling dependents produce `warn` log entries containing the parent node id, target id, `"dangling"` text, and a timestamp.
- `dangling-dependents-not-returned` — Dangling dependent IDs must not appear in the `changed` list returned by propagation.
- `add-node-skips-absent-antecedents` — `Network.add_node` registers reverse dependency edges only when the antecedent or outlist node already exists in `self.nodes`.
- `rebuild-dependents-skips-absent-endpoints` — `_rebuild_dependents` rebuilds reverse edges only for endpoint IDs currently present in `self.nodes`.
