---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Compare `write=True` call sites at `reasons/api.py:230`, `:336`, and `:1562` against `write=False` sites at `:253`, `:527`, and `:594`.

## Comparison of `write=True` vs `write=False` call sites

The distinction is functional: `write=True` sites are used by API operations that permanently mutate the network and need those changes saved. `write=False` sites are used by read-only queries and dry-run simulations. The exact implementation of `_with_network` is **not present** in the observations — the greps for helper definitions returned no matches — so locking, cache behavior, and save-on-exit semantics are inferred from call-site usage rather than confirmed from the helper body.

### `write=True` call sites

1. **`reasons/api.py:230` — `ensure_namespace`**
   - The function enters `_with_network(db_path, write=True)` before checking whether `{namespace}:active` exists.
   - If missing, it calls `net.add_node(...)` and sets `created = True`.
   - This must be a writable context because it may create and persist the namespace premise node.

2. **`reasons/api.py:336` — `add_node`**
   - `add_node` builds `Justification` objects and then enters `_with_network(db_path, write=True)`.
   - Inside that context it may resolve the node ID into a namespace, create the `{namespace}:active` premise, prepend it to justifications, and add the new belief.
   - This is a persistent mutation path: new nodes and justifications must be saved.

3. **`reasons/api.py:1562` — defeater/scope-defeat operation**
   - The observed snippet does not show the `_with_network` line itself, but it shows multiple persistent mutations:
     - `net.add_node(...)` for scope belief nodes,
     - `net.add_node(...)` for the defeater,
     - `justification.outlist.append(defeater_id)`,
     - `defeater.dependents.add(node_id)`.
   - These changes are clearly not a simulation; they modify the actual network and must be written back.

### `write=False` call sites

1. **`reasons/api.py:253` — `list_namespaces`**
   - The observed code uses `with _with_network(db_path) as net:` without an explicit `write=` argument, relying on the default read-only path.
   - It only reads `net.nodes`, node metadata, truth values, and computes counts.
   - No mutation is performed, so a read-only context is appropriate.

2. **`reasons/api.py:527` — `what_if_retract`**
   - Explicitly enters `_with_network(db_path, write=False)`.
   - After loading the network, it deep-copies it before calling `net.retract(node_id)`.
   - The comment says “Perform retraction in memory (not saved),” so this is intentionally a dry run: the mutation happens only on the copy.

3. **`reasons/api.py:594` — `what_if_assert`**
   - Also explicitly enters `_with_network(db_path, write=False)`.
   - It deep-copies the network and calls `net.assert_node(node_id)` on the copy.
   - Like `what_if_retract`, this is a simulation path and must not persist changes.

### Key contrast

- `write=True` is for **real API mutations**: namespace creation, belief insertion, and defeater/scope-defeat insertion.
- `write=False` is for **read-only listing and dry-run simulation**. Even though `what_if_retract` and `what_if_assert` call mutation methods (`retract`, `assert_node`), they do so only after `net = copy.deepcopy(net)`, so the read-only loaded network is not modified or saved.
- The `before = {nid: n.truth_value ...}` snapshot appears in both mutation and simulation paths, but its purpose differs: in `write=True` sites it supports persistent changes; in `what_if_*` sites it supports reporting simulated effects.

### Missing information

- The definition and behavior of `_with_network` are not shown. We cannot confirm whether `write=True` takes a lock, whether `write=False` rejects mutations, or whether save happens on context exit.
- The exact function name for the `:1562` defeater/scope-defeat call site is not visible in the snippet.
- The observed line numbers may be slightly offset from the snippets; for example, the `ensure_namespace` `_with_network(..., write=True)` line appears near line 229 in the snippet even though the prompt identifies the site as `:230`.

## Topics to Explore

- [function] `reasons/api.py:_with_network` — Inspect the context manager to confirm how `write=True`/`write=False` affect locking, caching, and persistence on exit.
- [function] `reasons/api.py:what_if_retract` — Verify that deep-copying before `net.retract` is the only guard preventing a dry-run from being persisted.
- [function] `reasons/api.py:what_if_assert` — Compare the assertion simulation path with `what_if_retract` for consistency.
- [function] `reasons/api.py:add_node` — Trace how `write=True`, namespace resolution, and `net.add_node` interact when inserting beliefs.
- [general] `storage-cache-invalidation` — Explore how read-only and writable network loads interact with any cached network state.

## Beliefs

- `write-true-enables-persistence` — `write=True` sites are used by operations that mutate and persist network state, including namespace creation, node insertion, and defeater insertion.
- `write-false-prevents-persistence` — `write=False` sites load the network read-only; the `what_if_*` simulations mutate only a `copy.deepcopy(net)`.
- `list-namespaces-is-read-only` — `list_namespaces` at `reasons/api.py:253` only reads node metadata, truth values, and counts.
- `what-if-retract-is-a-dry-run` — `what_if_retract` at `reasons/api.py:527` calls `net.retract` only on a deep copy, not on the read-only loaded network.
- `what-if-assert-is-a-dry-run` — `what_if_assert` at `reasons/api.py:594` calls `net.assert_node` only on a deep copy.
