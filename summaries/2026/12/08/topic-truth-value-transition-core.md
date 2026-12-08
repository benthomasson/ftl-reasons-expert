---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Search for `truth_value`, `IN`, `OUT`, `retract`, `propagate`, and `backtrack` to find the actual TMS mutation logic.

## Where the TMS mutation logic actually lives

The search terms form a useful trail, but they do not all point to the same layer:

1. **`truth_value` is the state field.**
   - `reasons/__init__.py:35` defines `truth_value: str = "IN"  # IN or OUT`.
   - The surrounding TMS semantics are documented in `reasons/__init__.py:11-13` and `:30-31`: a node is `IN` if any justification is valid; a premise is `IN` by default; support lists require antecedents `IN` and outlist nodes `OUT`.
   - There is no strong evidence here of a centralized enum/constants module. The code appears to compare string literals like `"IN"` / `"OUT"` throughout.

2. **The core in-memory mutation logic is in `reasons/network.py`.**
   - `reasons/network.py:148` defines `retract(self, node_id: str, reason: str = "") -> list[str]`.
   - Inside that method, the important writer is:
     - `reasons/network.py:168` — `node.truth_value = "OUT"`
     - `reasons/network.py:178` — `changed.extend(self._propagate(node_id))`
   - The node-add/intake path also mutates truth state around:
     - `reasons/network.py:140` — `node.truth_value = self._compute_truth(node)`
     - `reasons/network.py:143` — `node.truth_value = "IN"`
     - `reasons/network.py:145` — `self._log("add", id, node.truth_value)`
   - The actual cascade helper is `reasons/network.py:927` — `def _propagate(self, changed_id: str) -> list[str]:`.
   - That helper is called from many mutation paths, e.g. `reasons/network.py:178`, `:201`, `:485`, `:529`, `:608`, `:693`, `:749`.

3. **`retract` is usually an entrypoint/wrapper, not the implementation.**
   - `reasons/mcp_server.py:146` defines an MCP-facing `retract(...)` wrapper.
   - `reasons/api.py:473` defines `retract_node(...)`.
   - `reasons/api.py:489` delegates to the core: `changed = net.retract(node_id, reason=reason)`.
   - `reasons/api.py:512` defines `what_if_retract(...)`, which also calls `net.retract(node_id)` at `reasons/api.py:548`.
   - So if you are looking for TMS mutation, `api.py` / `mcp_server.py` are orchestration layers; `network.py:148` and `network.py:927` are the likely core.

4. **`propagate` has both an in-memory and a Postgres/backend implementation.**
   - In-memory: `reasons/network.py:927` `_propagate(...)`.
   - API/CLI wrappers: `reasons/api.py:773` defines `propagate(...)`; `reasons/cli.py:872` defines `cmd_propagate(args)`.
   - Postgres backend: `reasons/pg.py:1592` defines `propagate(self)`.
   - `reasons/pg.py` also has many calls of the form `went_out, went_in = self._propagate(cur, node_id)`, e.g. `reasons/pg.py:343`, `:396`, `:431`, `:467`, `:512`, `:1496`, `:1567`, `:1716`, `:2116`. The sampled results do not show the `_propagate` definition in `pg.py`, but those call sites strongly indicate a parallel backend implementation.

5. **`backtrack` is not a production symbol in the sampled observations.**
   - The only matches are in `tests/test_backtracking.py:178`, `:204`, and `:302`.
   - `tests/test_backtracking.py:302` is named `test_nogood_reports_backtrack`, which suggests “backtracking” is expressed through nogood/contradiction handling rather than a method literally named `backtrack`.
   - The observations are **insufficient** to identify the exact backtracking implementation. The next search should pivot to `nogood`, `contradiction`, and the internals of `_propagate`.

6. **Watch for direct import-time writes.**
   - `reasons/import_agent.py` contains direct assignments such as `network.nodes[node_id].truth_value = "OUT"` at `:312`, `:468`, and `node.truth_value = "OUT"` at `:415`.
   - It also calls `network.retract(node_id)` at `:320`, `:475`, and `:496`.
   - Those direct writes may bypass or supplement normal `Network.retract` behavior, so they matter if import behavior differs from ordinary retraction.

7. **`reasons_lib/storage.py` is not relevant to TMS mutation.**
   - The sampled file is only a compatibility shim: it re-exports `reasons.storage`.

### Practical navigation summary

If you want the actual TMS mutation path, start here:

```text
api.retract_node            reasons/api.py:473
  -> net.retract(...)       reasons/api.py:489
     -> Network.retract     reasons/network.py:148
        -> truth_value OUT  reasons/network.py:168
        -> _propagate       reasons/network.py:178
           -> core cascade  reasons/network.py:927
```

For the Postgres-backed path, inspect:

```text
reasons/pg.py:1592  def propagate(self)
reasons/pg.py:343   self._propagate(cur, node_id)
reasons/pg.py:396   self._propagate(cur, node_id)
reasons/pg.py:431   self._propagate(cur, node_id)
```

The observations identify the main mutation surface, but they are not enough to fully reconstruct the propagation or backtracking algorithm. You need the full bodies of `reasons/network.py:148-201`, `reasons/network.py:927`, the relevant `reasons/pg.py` `_propagate` implementation, and nogood/contradiction handling.

## Topics to Explore

- [file] `reasons/network.py` — Contains the core in-memory TMS mutation logic: `retract` around line 148 and `_propagate` around line 927.
- [function] `reasons/network.py:_propagate` — Determines how a truth-value change cascades to dependent nodes and likely where nogood/backtracking behavior is triggered.
- [file] `reasons/pg.py` — Provides a parallel Postgres-backed TMS implementation with `propagate()` at line 1592 and many `_propagate(cur, node_id)` call sites.
- [file] `tests/test_backtracking.py` — Documents expected backtracking/nogood behavior even though no production `backtrack` symbol appears in the sampled results.
- [file] `reasons/contradictions.py` — Contains truth-value checks for nodes involved in contradictions/nogoods and is likely part of the backtracking story.

## Beliefs

- `truth-value-is-string-field` — Node truth state is stored as the string field `truth_value`, initialized to `"IN"` at `reasons/__init__.py:35`, with `"OUT"` representing retracted/inactive nodes.
- `network-retract-mutates-truth-value` — `Network.retract` at `reasons/network.py:148` sets `node.truth_value = "OUT"` at `reasons/network.py:168` before calling `_propagate` at `reasons/network.py:178`.
- `retract-requires-propagation` — `Network.retract` calls `Network._propagate` at `reasons/network.py:178`, so retraction is not complete until the propagation cascade runs.
- `api-retraction-delegates-to-network-retract` — `reasons/api.py:retract_node` delegates to `net.retract(node_id, reason=reason)` at `reasons/api.py:489` rather than implementing TMS mutation itself.
- `backtracking-has-no-production-symbol` — The sampled production code has no `backtrack` definition; `backtrack` appears only in `tests/test_backtracking.py` at lines 178, 204, and 302, while the test name `test_nogood_reports_backtrack` points to nogood/contradiction logic.
