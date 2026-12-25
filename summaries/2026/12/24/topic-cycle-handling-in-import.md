---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: How cyclic belief references are tolerated by fallback ordering and later dependency rebuilds.

# How Cyclic Belief References Are Tolerated

## The Short Version

This codebase contains **no cycle detection anywhere**. The grep for `cycl(e|ic|es)|circular` returns zero matches, and the grep for `topo|in_progress|visiting` — the vocabulary of topological sorts and DFS visit-marking — also returns zero matches. That absence *is* the answer: cycles are tolerated structurally, not handled explicitly, through three properties:

1. The dependents index is **derived data** rebuilt from justifications in an order-independent pass, so mutual references just become mutual set entries.
2. Truth values are **recomputed on change via BFS**, not maintained along a topological order, so no ordering step ever needs the graph to be acyclic.
3. Bulk operations (import, storage load) **defer index correctness to a later rebuild** rather than requiring references to resolve in insertion order.

## 1. The Dependents Index Is Derived, Not Authoritative

`reasons/network.py:27` defines `_rebuild_dependents()`, and line 30's docstring declares it "the single canonical implementation" — every other rebuild path delegates to it. The test suite in `tests/test_dependents_integrity.py` pins down its semantics:

- **Clear-then-repopulate** (`test_rebuild_clears_stale_entries`, line 79): the rebuild wipes all `dependents` sets before scanning justifications. Injected phantom entries disappear. Prior state — including any weird insertion order — is irrelevant.
- **Idempotent** (`test_rebuild_idempotent`, line 241): running it twice converges to the same index.
- **Uniform edge registration**: `test_outlist_dependency` shows an outlist entry ("believe B unless A") registers B in `nodes["a"].dependents` exactly like an antecedent does, and `test_both_antecedent_and_outlist` shows one justification can create both kinds of edges at once.

This is why cycles are trivially safe *for the index*: the rebuild is a forward scan over justifications, adding each node to its referenced nodes' `dependents` sets. If A's justification references B and B's references A, the rebuild simply writes A into `B.dependents` and B into `A.dependents`. No recursion into the dependents graph, no ordering constraint, nothing that could fail to terminate.

The invariant — verified read-only by `verify_dependents()` (`test_does_not_modify_state`) — is that every `dependents` set equals the exact reverse image of all justifications' antecedents and outlist entries. `test_detects_extra_dependent` and `test_detects_missing_dependent` show it reports "extra"/"missing" drift. Cyclic references don't violate this invariant, so they never surface as corruption.

## 2. "Later Dependency Rebuilds" — the Deferred Repair

The canonical rebuild is invoked after any bulk mutation that might leave references in an odd state:

- `reasons/import_agent.py:37` and `:84` — after import mutations
- `reasons/storage.py:467` — on load from SQLite
- The `reasons propagate` CLI ("recompute all truth values" per CLAUDE.md) is the global-recompute fallback

Meanwhile, `TestMutationPathIntegrity` in `tests/test_dependents_integrity.py` asserts the index stays consistent after every *incremental* mutation (add node, retract/assert, add justification, supersede, challenge, defend, convert-to-premise, nogood). So the rebuild is the repair path, not the only path. Note that supersede and challenge *manufacture* dependency edges (`test_after_supersede` puts "old" in `nodes["new"].dependents`; `test_after_challenge` puts the target in the challenge node's dependents) — dialectical structures are a natural source of reference cycles, and they flow through the same uniform edge registration.

## 3. The "Fallback" Part — a Removed Anti-Pattern

The only fallback tied to belief references is historical. `reasons/import_agent.py:10` reads "...an always-valid fallback defeating per-belief retraction). Instead," — the import path once attached an always-valid justification so beliefs with unresolvable or cyclic references came out IN regardless. That defeats the point of a TMS: `retract` couldn't cascade because the fallback kept dependents IN. `tests/test_import_agent.py:359` is the regression test pinning this. The current design instead registers references permissively during import and repairs the index with `network._rebuild_dependents()` at the end.

Don't confuse the other "fallback" matches — they're unrelated to reference cycles:
- `reasons/check_stale.py:155/419/565` — source-path resolution (reasons.db → repos dict → `~/git/`) and git-error → content-hash fallback for staleness
- `reasons/api.py:3626` — FTS5 search: OR+BM25 with AND fallback

So if "fallback ordering" was described to you as a cycle-tolerance mechanism, the accurate framing is: **ordering doesn't matter**. The rebuild is order-independent, so the import agent never needs to topologically sort cyclic beliefs — it inserts them in whatever order they arrive and lets the deferred rebuild produce the correct index. One genuine fallback effect survives in the *truth* layer: per CLAUDE.md, "A node is IN if ANY justification is valid," so a node entangled in a cyclic justification is unaffected if it also holds an acyclic one — cyclic support never has to be resolved for the node to be IN.

## 4. Propagation: Recompute Beats Topological Maintenance

CLAUDE.md's design decisions state: "BFS propagation ensures all dependents are recomputed when a node changes," with retracted nodes kept in the DB (Doyle's insight: restoration without rederivation). Because nothing ever computes a topological order, cyclic references can't stall propagation: a status change fans out through the dependents index, and each node's status is recomputed from its justifications (all antecedents IN *and* all outlist OUT for SL).

## What the Observations Cannot Confirm

1. **The body of `_rebuild_dependents()`** — the tests pin its semantics, but the implementation wasn't read. Also untested: what it does with a justification referencing a *nonexistent* node ID (dangling references — unlike cycles, they don't guarantee both endpoints exist).
2. **The propagation loop's termination on cycles** — change-driven BFS can oscillate in a cyclic graph (A supports B antecedently; B undermines A via outlist). Whether re-enqueues are gated on actual status flips, the queue is deduped, or iterations are capped is invisible here — and since `in_progress`/`visiting`/`topo` match nothing, whatever mechanism exists uses different vocabulary.
3. **Well-foundedness semantics** — whether a node whose only justification is circular counts as IN or OUT. Doyle's original TMS checks that support doesn't rest on itself; `reasons/derive.py` (the real module behind the `reasons_lib/derive.py` shim) is the likely home of that logic.
4. **True cycle test coverage** — CLAUDE.md lists "diamond dependencies" in `tests/test_network.py`, which is a DAG shape, not a cycle.

## Topics to Explore

- [file] `reasons/import_agent.py` — The full import pipeline: what "Instead" (line 10) actually does in place of the always-valid fallback, and how forward/cyclic references are staged before the rebuild calls at lines 37 and 84.
- [function] `reasons/network.py:_rebuild_dependents` — The canonical rebuild implementation; confirm clear-then-scan semantics and how dangling references (nonexistent node IDs) are handled.
- [file] `reasons/network.py` — The BFS propagation engine; find how the recompute loop terminates (or doesn't) on cyclic dependencies, since no topo/visit markers exist.
- [file] `tests/test_network.py` — Check whether any test exercises true mutual SL references or self-reference, and what truth values are expected for cyclic justifications.
- [file] `reasons/derive.py` — The real module behind the `reasons_lib/derive.py` compatibility shim; likely contains the truth-derivation logic that decides whether cyclic support is well-founded.

## Beliefs

- `no-cycle-detection-exists` — The codebase contains no explicit cycle detection or topological ordering of beliefs; greps for `cycl(e|ic|es)|circular` and `topo|in_progress|visiting` both return zero matches.
- `dependents-index-maps-to-justifications` — Every node's `dependents` set must exactly equal the reverse image of all justifications' antecedents and outlist entries; `verify_dependents()` detects extra/missing entries without mutating state, and cycles never violate this invariant.
- `rebuild-dependents-is-idempotent` — `_rebuild_dependents()` (`reasons/network.py:27`) is the single canonical rebuild; it clears all dependents entries before repopulating from justifications, making it idempotent (`tests/test_dependents_integrity.py:241`) and insertion-order-independent.
- `import-agent-replaces-fallback-with-rebuild` — The import agent no longer attaches an always-valid fallback justification (it defeated per-belief retraction, per `reasons/import_agent.py:10` and `tests/test_import_agent.py:359`); instead it calls `network._rebuild_dependents()` after import mutations (`reasons/import_agent.py:37, 84`).
- `bfs-propagation-enables-cycle-tolerance` — Truth values are recomputed via BFS over dependents on every status change (CLAUDE.md design decisions) rather than maintained along a topological order, so cyclic references never block propagation ordering — the unverified risk is loop termination on oscillating cycles.
