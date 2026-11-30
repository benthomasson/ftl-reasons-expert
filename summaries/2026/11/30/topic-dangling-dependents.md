---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: The forward-reference problem Class (`tests/test_dangling_dependents.py`, `tests/test_dependents_integrity.py`); why `add_node` cannot be the only way to populate the dependents index.

## The forward-reference problem and why `add_node` cannot be the sole writer of `dependents`

### What "forward reference" means in this codebase

A node's `justifications` contain `antecedents` and `outlist` entries (see `tests/test_dependents_integrity.py::TestRebuildDependents::test_both_antecedent_and_outlist`). For the reverse index `node.dependents` to be correct, every node `x` that appears in `y.justification.{antecedents,outlist}` must be registered in `net.nodes[x].dependents`.

A **forward reference** is a justification that names a node ID that is not (yet) present in `net.nodes` — either because it has not been created yet during an import / derivation, or because it was removed while some record still points at it. The reverse link then becomes **dangling**: `net.nodes[x].dependents` contains an ID that cannot be resolved through `net.nodes[that_id]`. That is precisely the scenario the tests inject: `net.nodes["a"].dependents.add("nonexistent")` / `add("ghost")` in `tests/test_dangling_dependents.py`.

The docstring of `tests/test_dangling_dependents.py` calls the fix a **"dangling dependent guard in `_propagate` (issue #22)"** — propagation over the dependents set must *warn and skip* an unresolvable ID instead of raising `KeyError`.

### The two test files, side by side

- `tests/test_dangling_dependents.py` — runtime behavior when `_propagate` (reached through `retract`, `assert_node`, `challenge`, `add_justification`) hits a dangling entry:
  - `TestDanglingDependentNoCrash` — a single or multiple "ghost" IDs must not crash, and valid dependents still propagate (`test_dangling_ref_alongside_valid_dependent`).
  - `TestDanglingDependentWarningLogs` — one `action == "warn"` log per ghost, with `target` = ghost ID and a `value` that contains `"dangling"` and the parent node ID; a `timestamp` must be present.
  - `TestDanglingDependentPropagationContinues` — cascade still reaches valid nodes (`test_chain_with_dangling_in_middle`, `test_diamond_with_dangling`), and the ghost ID must **not** appear in the `changed` list (`test_dangling_not_in_changed_list`).
  - `TestDanglingDependentEdgeCases` — `challenge` and `add_justification` also go through `_propagate`, so the guard must be applied on those paths too.
- `tests/test_dependents_integrity.py` — the index itself must be *maintainable* and *auditable*:
  - `TestRebuildDependents` — `_rebuild_dependents()` is "the canonical rebuild": it clears every `node.dependents` and re-derives from justifications, including `outlist` and combined cases, and clears injected phantoms (`test_rebuild_clears_stale_entries`).
  - `TestVerifyDependents` — `verify_dependents()` is read-only and returns a list of strings containing `"extra"` / `"missing"` (e.g. `"extra ghost"`, `"missing b"`), so it can detect both dangling additions and dropped edges without mutating state (`test_does_not_modify_state`).
  - `TestMutationPathIntegrity` — every mutation in `Network` must leave the index clean: `add_node` (with justification), `retract`/`assert_node`, `add_justification`, `supersede`, `challenge`, `defend`, `convert_to_premise`, `add_nogood`.

### Why `add_node` cannot be the only mechanism

The natural first instinct is: "`add_node` knows the new node's justifications, so it can walk `antecedents`/`outlist` and push the new ID into each target's `dependents` set." That works for the happy path only. Several observed facts show it cannot be the *only* writer:

1. **Forward references make registration impossible at creation time.**
   `reasons/import_agent.py:35` explicitly states:
   > `so add_node couldn't register the dependency at creation time.`
   If `b` is added with a justification naming `a`, but `a` does not exist yet in `net.nodes`, then `add_node` has no `net.nodes["a"].dependents` set to mutate. Even if it deferred the edge, it would need some later pass (or `_rebuild_dependents()`) to complete it — and if `a` never arrives, the residual entry is exactly the dangling ID that `test_dangling_dependents.py` exercises. This is the core of the "forward-reference problem": `add_node` can only populate a reverse edge when the target already exists.

2. **Other mutation paths add and remove edges after creation.**
   `tests/test_dependents_integrity.py::TestMutationPathIntegrity` requires the index to stay clean across:
   - `test_after_add_justification` — `net.add_justification("c", Justification(type="SL", antecedents=["b"]))` must add `"c"` to `net.nodes["b"].dependents`, even though `c` already exists and `add_node` has long since returned.
   - `test_after_retract_and_restore` — `retract` / `assert_node` must not corrupt it.
   - `test_after_supersede` — `supersede("old", "new")` produces `"old" in net.nodes["new"].dependents`.
   - `test_after_challenge` and `test_after_challenge_and_defend` — `challenge` creates a new node whose dependents set holds the target; `defend` must keep the picture consistent.
   - `test_after_convert_to_premise` — `convert_to_premise("b")` **removes** `"b"` from `net.nodes["a"].dependents`.
   - `test_after_add_nogood` — nogood construction cascades into the index.
   None of these go through `add_node` — so a per-creation writer is structurally insufficient.

3. **Persistence deliberately bypasses `add_node`.**
   `reasons/storage.py:407` contains the comment:
   > `# Build nodes directly (bypass add_node to preserve exact state)`
   When rehydrating a saved network, the loader reconstructs nodes with whatever `dependents` (and truth state) was persisted. Calling `add_node` would both re-run truth derivation and *drop or rewrite* the reverse edges. The dependents index on load must therefore be restored by a non-`add_node` path (directly, or by `_rebuild_dependents()`).

4. **The PG branch already has explicit raw-add entry points.**
   `reasons/pg.py` defines both `add_node` (`reasons/pg.py:215`) and `_add_node_raw` (`reasons/pg.py:167`), and `_add_node_raw` is invoked from many distinct call sites (`reasons/pg.py` lines `2285, 2307, 2468, 2553, 2607, 2683, 2868`). This confirms the design: `add_node` is only one of several code paths that materialize a node and attach reverse edges; the raw helper and the `_rebuild_dependents()` pass exist so edge bookkeeping isn't owned solely by `add_node`.

5. **Verification and rebuild exist as first-class APIs.**
   `verify_dependents()` and `_rebuild_dependents()` would be pointless if `add_node` always maintained the index perfectly. Their presence (with `"extra"`/`"missing"` diagnostics in `TestVerifyDependents`) proves the index can legitimately drift — via imports, forward references, direct persistence, or interrupted multi-step mutations — and needs a from-scratch canonical reconstruction. `add_node` is *incremental*; `_rebuild_dependents()` is the *authoritative* rebuild and is required because forward references prevent `add_node` from ever having fully described the graph.

6. **Propagation must therefore be defensive.**
   Because the guard is inside `_propagate` and not inside `add_node`, the system is built to tolerate dangling entries wherever they came from — import, derive, storage load, direct `.dependents.add(...)` injection — with a warning (`action == "warn"`, `target` = ghost ID, `value` naming the parent) and continued cascade. That behavior is what `tests/test_dangling_dependents.py` locks in.

### What the observations do not contain

- `grep_dependents_index_storage` and `grep_forward_reference` returned zero matches, which is almost certainly a scoping artifact (the same terms appear throughout the test files shown), so we lack direct source for `_propagate`, `add_node`'s body, `_rebuild_dependents`, and `verify_dependents`.
- We can't see the bodies of `add_justification`, `supersede`, `challenge`, `defend`, `convert_to_premise`, or `add_nogood`, so we infer their index effects only from `tests/test_dependents_integrity.py::TestMutationPathIntegrity`.
- `find_class_definition` returned 0 hits for `"Class"`, which is expected (only test class names use that token) and uninformative here.

## Topics to Explore

- [file] `reasons/network.py` — Contains `add_node` (line 71) and, per the tests, `_propagate`, `_rebuild_dependents`, `verify_dependents`, and every mutation path whose integrity is asserted
- [function] `reasons/network.py:_propagate` — Where the dangling-dependent guard (`action == "warn"`, `target` = ghost ID, `value` mentions `"dangling"` and parent node) is implemented; drives `TestDanglingDependentWarningLogs`
- [file] `reasons/import_agent.py` — Line 35 ("add_node couldn't register the dependency at creation time") is the forward-reference rationale; see how imports then install reverse edges
- [file] `reasons/storage.py` — Line 407 ("bypass add_node to preserve exact state") shows persistence must restore `dependents` independently of `add_node`
- [general] `issue-22-dangling-dependent-design` — Why `_propagate` is tolerant rather than strict, and how forward references are expected to arise at runtime

## Beliefs

- `propagate-requires-dangling-guard` — `_propagate` must skip and warn on any `dependents` entry whose ID is absent from `net.nodes` and continue the cascade, rather than raising `KeyError`.
- `verify-dependents-is-read-only` — `verify_dependents()` returns `"extra"` / `"missing"` diagnostic strings without mutating any `dependents` set or network state.
- `rebuild-dependents-produces-canonical-index` — `_rebuild_dependents()` clears all `dependents` sets and reconstructs them from each node's `Justification.antecedents` and `Justification.outlist`.
- `add-node-requires-existing-target-to-register-edge` — `add_node` can only add a reverse edge to `net.nodes[antecedent].dependents` when that antecedent already exists in `net.nodes`.
- `storage-load-bypasses-add-node-for-exact-state` — Persisted networks are loaded with `add_node` bypassed (`reasons/storage.py:407`) so the exact saved `dependents`/truth state is preserved.
- `dangling-dependents-not-in-changed-list` — Propagated changes over dangling references are not reported in the `changed` list returned by `retract` / `assert_node` (`test_dangling_not_in_changed_list`).
