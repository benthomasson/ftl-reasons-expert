---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Design rule: `dependents` must always mirror the set of edges implied by `Justification.antecedents ∪ Justification.outlist`.

## Design rule: `dependents` mirrors `antecedents ∪ outlist`

### What the rule actually says

A **justification** on node `Y` declares two kinds of references to other nodes it depends on:

- `antecedents` — the "inlist": nodes that **must be `IN`** for the justification to be valid (`reasons/__init__.py:21` shows the sibling `outlist`; line 12 documents the inlist semantics).
- `outlist` — the "unless" set: nodes that **must be `OUT`** for the justification to be valid (`reasons/__init__.py:12`, `:15`, `:21`).

Both are preconditions that, when they change, can flip `Y`'s truth value. Hence **the dependency graph is undirected in edge‑meaning but directed in label**: for every justification `j ∈ Y.justifications`, every `a ∈ j.antecedents` and every `o ∈ j.outlist` is an "influence edge" `X → Y`. The design rule is that **`X.dependents` is exactly the set of `Y` reachable by any such edge**, for all `X`.

Concretely, `Node.dependents: set[str]` (`reasons/__init__.py:38`) is the **reverse index** of the justification graph. It must satisfy:

```
X.dependents  ==  { Y : ∃ j ∈ Y.justifications, X ∈ (j.antecedents ∪ j.outlist) }
```

…for **every** node `X`, at all times observable to callers.

### Why both `antecedents` **and** `outlist`?

Because SL's four propagation triggers all funnel through the same reverse index:

| Event | Effect on `Y` | Must be reachable via `Y ∈ X.dependents`? |
|---|---|---|
| Antecedent `X` retracted | `Y` may go `OUT` | yes — `tests/test_dependents_integrity.py::test_single_dependency` |
| Antecedent `X` asserted | `Y` may go `IN` | yes |
| Outlist `X` asserted | `Y` may go `OUT` | yes — `tests/test_outlist.py::test_assert_outlist_node_retracts_dependent` |
| Outlist `X` retracted | `Y` may go `IN` | yes — `tests/test_outlist.py::test_retract_outlist_node_restores_dependent` |

If `outlist` edges were omitted from `dependents`, the last two rows would silently break: asserting `Y` (`"Counter-evidence Y"`) would never visit `"Default X"` in `_propagate`, and X would remain stuck `IN`. That's why `tests/test_dependents_integrity.py::test_outlist_dependency` and `::test_both_antecedent_and_outlist` assert both unions are reflected.

### How the invariant is enforced

**1. Canonical rebuild — `Network._rebuild_dependents()`** (`reasons/network.py:27`)

The docstring (`:28`) says it directly: *"Rebuild the dependents reverse index from justifications."* Line `34` (`node.dependents = set()`) is the "clear everything" step, followed by re-scanning every `Justification`. The test `test_rebuild_clears_stale_entries` verifies that a phantom entry injected into `a.dependents` is wiped out by this pass, and `test_premises_only` / `test_single_dependency` / `test_outlist_dependency` / `test_both_antecedent_and_outlist` pin down the exact union semantics.

**2. Read-only detection — `Network.verify_dependents()`**

`tests/test_dependents_integrity.py::TestVerifyDependents` documents that `verify`:
- returns `[]` on a clean network,
- reports **extra** entries (`test_detects_extra_dependent`: `"ghost"`),
- reports **missing** entries (`test_detects_missing_dependent`: removing a valid edge),
- **must not mutate** state (`test_does_not_modify_state` keeps `"ghost"` after a verify).

So `verify` is the invariant *checker*, and `_rebuild_dependents` is the invariant *repairer*. That pairing is why you can build fast mutation paths and still have a safety net.

**3. Mutation-path coverage**

Every write path in `Network` must keep the index clean. `tests/test_dependents_integrity.py::TestMutationPathIntegrity` covers exactly the ones the rule depends on:

- `test_after_add_node_with_justification` — new node with multiple antecedents must add edges
- `test_after_add_justification` — `api.py:add_justification` (`reasons/api.py:406`) must add *new* edges, e.g. `c` moves into `b.dependents` when a second justification references `b`
- `test_after_retract_and_restore` — `_propagate` relies on `dependents` for cascade, but must not corrupt it
- `test_after_supersede` — assumes `new.dependents` contains `"old"` (i.e., supersede rewires the reverse index to reflect the new justification)
- `test_after_challenge` — the challenge node's `dependents` must contain `"target"` (challenge id sits in target's outlist)
- `test_after_convert_to_premise` — dropping all justifications must remove edges (`"b" not in net.nodes["a"].dependents`)

`reasons/api.py:remove_justification` (`:1201`) is the counterpart that prunes edges; you'll want to re-read its body to confirm it does an incremental update versus calling `_rebuild_dependents()`.

**4. Bulk-import repair — `reasons/import_agent.py:_fixup_dependents`**

Line `31`–`37` documents this explicitly: *"Re-register dependents for all nodes."* It calls `network._rebuild_dependents()` and is invoked at the end of both import paths (`:316`, `:481`). Import code that constructs `Justification` objects directly (`:62`, `:114`, `:149`, `:223`, `:227`) does **not** go through `add_justification`, so the reverse index would otherwise be stale — including the outlist entries added by `import_agent.py` for `agent:inactive` (`:11`, `:62`). `_fixup_dependents` is the rule-restoring step for that path.

**5. The defensive guard is a fallback, not a substitute**

`tests/test_dangling_dependents.py` exists because `_propagate` assumes the invariant holds. When it doesn't — e.g. someone mutates `dependents` directly, or a serialized store is stale — `_propagate` emits a `"warn"` log with `"dangling"` in the value and includes the *parent* node id (`test_warning_includes_parent_node_id`), then continues the cascade for other entries (`test_dangling_ref_alongside_valid_dependent`). Note this test *intentionally violates the rule* to exercise the fallback: the correct long-term remedy for a dangling entry is `verify_dependents()` (detect) followed by `_rebuild_dependents()` (repair).

### What "mirror" implies operationally

- **Never** mutate `node.dependents` outside `_rebuild_dependents` / `add_node` / `add_justification` / `remove_justification` / `supersede` / `challenge` / `defend` / `convert_to_premise`.
- **Always** apply the same edge for outlist and antecedents — they share the same reverse-index slot.
- **Treat `verify_dependents() == []`** as a post-condition of every mutator.
- **Call `_fixup_dependents()`** after bulk constructions that bypass the incremental mutators (imports from `import_agent.py`, `import_beliefs.py`).
- **Only widen the index by the union of union** — a set, so duplicates across multiple justifications collapse; `test_both_antecedent_and_outlist` uses a single node in both roles and gets one entry.

### What's missing / to confirm

- The body of `reasons/api.py:add_justification` (`:406`) and `remove_justification` (`:1201`) isn't in the observations — you should confirm they do incremental `dependents` add/discard rather than calling `_rebuild_dependents()`. If they call rebuild, the "constant-time mutation" claim in the docstrings of `reasons/network.py:4-7` is benign but the perf story differs.
- The exact wiring of `supersede`, `challenge`, and `convert_to_premise` isn't visible; the tests assert post-conditions but not how edges are constructed. Worth reading those methods in `network.py`.
- The `_propagate` source isn't in the observations — only that it iterates `dependents` and guards against `KeyError`. Reading it will confirm whether the traversal uses only `dependents` (implying a full rebuild after every `retract`/`assert_node` is not needed) or also re-derives edges.

## Topics to Explore

- [file] `reasons/network.py` — Read `_rebuild_dependents` (28), `verify_dependents`, and `_propagate` together; the invariant is defined by the first, checked by the second, and consumed by the third.
- [function] `reasons/api.py:add_justification` — The canonical incremental mutator; confirm it updates `dependents` for both `antecedents` and `outlist` without a full rebuild.
- [function] `reasons/api.py:remove_justification` — The pruning counterpart; check it discards edges that are no longer implied by any remaining justification.
- [file] `reasons/import_agent.py` — Study the `_fixup_dependents`-after-import pattern; it exists precisely because bulk `Justification` construction bypasses `add_justification`.
- [file] `tests/test_dependents_integrity.py` — Enumerates every mutation path against the invariant and shows the expected `verify` error messages ("extra", "missing"), which you can reuse in integration tests.

## Beliefs

- `dependents-mirrors-antecedents-plus-outlist` — For every node `X`, `X.dependents` equals the set of `Y` such that `X ∈ j.antecedents ∪ j.outlist` for some `j ∈ Y.justifications`.
- `rebuild-dependents-clears-then-reconstructs` — `Network._rebuild_dependents()` sets every `node.dependents` to `set()` before re-scanning justifications, so it repairs stale/phantom entries (tested by `test_rebuild_clears_stale_entries`).
- `verify-dependents-is-read-only` — `Network.verify_dependents()` returns `[]` when the invariant holds and reports both "extra" and "missing" entries without mutating state.
- `import-agent-requires-rebuild-dependents` — `reasons/import_agent.py:_fixup_dependents` calls `network._rebuild_dependents()` at the end of import paths (lines 316, 481) because bulk `Justification` construction bypasses `add_justification`.
- `propagation-iterates-dependents` — `Network._propagate` walks `dependents` to cascade truth-value changes, so any missing edge silently skips re-evaluation and any dangling edge is guarded by a `"warn"` log (tests/test_dangling_dependents.py).
