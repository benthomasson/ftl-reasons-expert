---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Identify callers that mutate `Network` and whether they reconstruct the network on failure.

# Callers That Mutate `Network` — and What Happens on Failure

## Short answer

**The external callers cannot be identified from these observations** — the caller searches came back empty and provably did not cover the right files. What we *can* establish: (a) the mutating surface of `Network` itself, (b) its failure semantics, and (c) that the architecture is explicitly designed **not** to reconstruct the network on failure — it retracts in place, with one targeted "rebuild" hook for the dependents index.

## Where `Network` actually lives

- `reasons/network.py:17` — the single definition (confirmed by `locate_network_class_definitions`).
- `reasons_lib/network.py` — a 3-line shim: `from reasons.network import *`. Same for `reasons_lib/ask.py` and `reasons_lib/derive.py`, which shim `reasons.ask` and `reasons.derive`.

Practical consequence: caller analysis must target the `reasons/` package (and its importers), not `reasons_lib/`. The shims contain zero logic and zero call sites.

## The mutating surface we can see (lines 1–200 of 1,002)

| Method | ~Line | Mutations | Precondition failure |
|---|---|---|---|
| `add_node` | ~71 | `self.nodes`, antecedent/outlist `dependents` sets, hashes, truth value, `self.log` | `ValueError` on duplicate id — **raised before any mutation** (~line 92) |
| `retract` | ~148 | truth value → OUT, `_retracted` metadata, timestamps, cascade via `_propagate` | `KeyError` on unknown id — before mutation |
| `assert_node` | ~181 | truth value → IN, clears retraction metadata, restoration propagation | `KeyError` on unknown id — before mutation |
| `_rebuild_dependents` | ~27 | resets and repopulates `node.dependents` for every node | none visible |

Two semantics worth internalizing:

1. **Fail-fast precondition checks.** All three mutators validate before touching state. On the `ValueError`/`KeyError` paths the network is untouched — a caller needs no rollback or reconstruction, just a corrected input.
2. **`add_node` is not atomic.** The node is registered in antecedents' `dependents` sets (~lines 118–124) and inserted into `self.nodes` (~line 126) *before* Merkle hashing (~128–134, which lazily imports `reasons.merkle`) and truth-value computation (~139–143). An exception in those later steps leaves a partially initialized node with no `_log` entry and no rollback. Note also the idempotency asymmetry: retracting an already-OUT node still stamps metadata; asserting an already-IN node writes nothing.

## Does anything reconstruct on failure? The design says no

The module docstring (lines 3–8) states the contract: *"Retracted nodes stay in the network (enables restoration without rederivation)."* This is Doyle's TMS — failure (retraction/contradiction) is a soft, in-place state flip plus propagation: `retract` cascades OUT, `assert_node` cascades back IN. **Reconstructing the network on failure would destroy the restoration property**, so the architecture deliberately avoids it.

The only rebuild machinery in view is **index-level, not network-level**:

- `verify_dependents` (~line 44) returns error strings comparing the live `dependents` index against what justifications imply — a consistency detector.
- `_rebuild_dependents` (~line 27) recomputes that index, and its docstring says: *"This is the single canonical implementation. All other rebuild call sites should delegate here."*

That sentence is the strongest clue in the observations: **the authors acknowledge other rebuild call sites exist**, outside the 200 lines shown. A load/deserialize path is the natural suspect — `add_node` silently skips forward references (antecedents not yet in `self.nodes`), so bulk-loading nodes in non-topological order leaves the dependents index incomplete. The likely pattern is *mutate → verify → rebuild the index if inconsistent* — reconstruction of a derived index, never of the network itself.

## Why we can't name the callers — the searches are provably mis-scoped

All three caller searches returned **0 matches**, and two are contradicted by the file contents we directly read:

- `find_reconstruction_and_mutation_language` (`reconstruct|rebuild|reload|refresh|mutat`) → 0 matches. Yet "rebuild" appears in `reasons/network.py` itself (`_rebuild_dependents`, ~line 27). The search cannot have covered `reasons/network.py`.
- `find_mutating_method_call_sites` (`...|add_node|...`) → 0 matches. Yet `def add_node(` is in that same file. Same conclusion.
- `find_network_constructor_calls` (`Network\(`) → 0 matches. This one *could* be legitimate (nothing constructs `Network` in covered files), but given the other two searches demonstrably missed the real package, coverage is the likely explanation.

The searches evidently ran against the `reasons_lib/` shims — the only other files with content — which contain nothing but re-exports. Meanwhile the two prime caller candidates, **`reasons/ask.py` and `reasons/derive.py`, were never read** (only their shims were), and the remaining ~800 lines of `reasons/network.py` — which must contain `_propagate`, `_compute_truth`, `_inherit_access_tags`, `_log`, and likely justification/nogood mutators (`deque` and `Nogood` are imported but unused in the shown code) — are also unread.

**Bottom line:** the only mutating "caller" confirmed is `Network` itself. The reconstruction question has a clear architectural answer — in-place retraction/restoration replaces reconstruct-on-failure, with a verify/rebuild pair for index repair — but naming the external callers requires re-running the searches against the `reasons/` package and reading the unobserved implementation files.

## Topics to Explore

- [file] `reasons/network.py` — The unobserved lines 200–1002 contain `_propagate`, `_compute_truth`, `_inherit_access_tags`, and likely justification/nogood mutators where mid-mutation failure handling would live.
- [file] `reasons/ask.py` — The real implementation behind the `reasons_lib/ask.py` shim; prime candidate for contradiction handling/backtracking that calls `retract`/`assert_node`.
- [file] `reasons/derive.py` — The real implementation behind the `reasons_lib/derive.py` shim; prime candidate for the `add_node` call site that attaches justifications.
- [function] `reasons/network.py:_rebuild_dependents` — Its docstring says all other rebuild call sites should delegate here; locating those call sites reveals the verify→rebuild repair path and its failure triggers.
- [general] `caller-search-coverage` — Re-run the mutating-method, constructor, and rebuild searches across the `reasons/` package, CLI, persistence, and tests; the zero-match results provably missed `reasons/network.py`.

## Beliefs

- `reasons-lib-shims-reasons-package` — Every `reasons_lib/` module observed (`network.py`, `ask.py`, `derive.py`) is a 3-line wildcard re-export of the corresponding `reasons/` module and contains no logic or call sites.
- `network-mutators-fail-fast-before-mutation` — `add_node`, `retract`, and `assert_node` raise `ValueError`/`KeyError` on precondition violations before touching any state, so those failure paths cannot leave the network partially mutated.
- `soft-retraction-enables-restoration` — `retract` marks a node OUT but keeps it in `self.nodes`, so `assert_node` can restore it by re-propagation without rederiving or reconstructing the network.
- `rebuild-dependents-is-canonical` — `_rebuild_dependents` is the single canonical rebuild of the dependents reverse index, and its docstring implies rebuild call sites exist outside the observed 200 lines of `reasons/network.py`.
- `add-node-is-not-atomic` — `add_node` inserts the node into `self.nodes` and updates antecedent/outlist `dependents` sets before computing Merkle hashes and truth values, so an exception in those later steps leaves a partially initialized node with no rollback and no log entry.
