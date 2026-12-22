---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: How `--auto-retract` transitions a node to `truth_value="OUT"` and whether dependents are cascaded; the tests here only cover the single-node case.

# How `--auto-retract` flips a node to `OUT` — and whether the cascade reaches dependents

## Short answer

1. **Dependents are cascaded — unambiguously.** At the library level, `Network.retract()` is not a single-node operation. It flips the target node, then propagates transitively through the `dependents` graph, and returns the list of affected node IDs. `tests/test_dangling_dependents.py` proves this on both chain (A→B→C) and diamond (A→B, A→C, B∧C→D) topologies.
2. **`--auto-retract` itself is invisible in these observations.** Every pattern search returned zero matches. Before concluding the flag doesn't exist, note that the searches are *demonstrably scope failures*: `tests/test_dangling_dependents.py:101` literally contains the word "cascade" and line 0 contains `_propagate`, yet the `cascade|propagate|rederiv|re-deriv` search reported 0 matches. Likewise `def \w*retract`, `truth_value`, and `dependents` all returned 0 despite being called/read throughout the fetched test file. The implementation — almost certainly `reasons/network.py`, per the import at `tests/test_dangling_dependents.py:7` — was never in scope. So we can say nothing about whether the flag exists; only that the searches didn't reach it.

Everything below about *mechanism* is reconstructed from the test file. Treat it as inference, not quotation.

## The transition path, reconstructed

```text
--auto-retract  (CLI flag)                      ← NOT FOUND in observations; wiring unknown
      │  presumed wrapper
      ▼
Network.retract(node_id)                        ← called at :17, :41, :52, :108, :137, :156, ...
      │
      ├─ target node → truth_value "OUT"        ← INFERRED: no test asserts the target's own value
      └─ _propagate(...)                        ← named at :0-4 ("dangling dependent guard in _propagate, issue #22")
             │
             ├─ for each id in node.dependents (a set of downstream node IDs)
             │     ├─ id not in net.nodes → log a "warn" entry, skip   (issue #22 guard)
             │     ├─ otherwise re-evaluate the dependent's truth_value
             │     └─ if it flipped → append to `changed`, recurse into its dependents
             └─ return `changed` (list of flipped node IDs)
```

The transition is **synchronous and in-memory**: in `test_dangling_ref_alongside_valid_dependent` (:32–42), `net.nodes["b"].truth_value` is already `"OUT"` on the statement immediately after `net.retract("a")` — no flush, no storage round-trip. Consistent with that, the storage-scoped searches for `truth_value` and `dependents` found nothing; there's no evidence any persistence layer participates.

Architecturally this is a classic reason-maintenance/TMS design. `Justification(type="SL", antecedents=[...])` (:37, :105, :133, ...) is a support-list justification in the Doyle sense; `Node.dependents` is a denormalized reverse-edge index over the antecedent graph, and `_propagate` walks it. Tellingly, `_propagate` treats that index as *untrusted* — the whole point of issue #22 — which implies the index can drift from node liveness (deletion apparently doesn't scrub dependents entries).

## Cascade evidence, mapped to tests

| Behavior | Evidence in `tests/test_dangling_dependents.py` |
|---|---|
| Direct dependents flip | `test_dangling_ref_alongside_valid_dependent` (:32–42): after `retract("a")`, `b` (SL on `a`) is `"OUT"` |
| Cascade is transitive | `test_chain_with_dangling_in_middle` (:126–140): retracting `a` puts both `b` **and** `c` in `changed`; `c` never depends on `a` directly |
| Convergent topologies work | `test_diamond_with_dangling` (:142–158): `d` ends `"OUT"` despite being reachable via two paths |
| `changed` is the audit trail | `test_valid_dependent_still_retracted` (:100–110): `"b" in changed`; `test_dangling_not_in_changed_list` (:178–184): `"ghost" not in changed` |
| Propagation is reversible | `test_valid_dependent_still_restored` (:112–124): `assert_node("a")` cascades `b` back to `"IN"` via the same `_propagate` |
| Every mutator triggers it | `retract`, `assert_node` (:76–86), `challenge` (:186–194), and `add_justification` (:196+) all route through `_propagate`, per test docstrings at :77, :187, :197 |

The chain test answers your question most directly: `c`'s only justification is on `b`, yet retracting `a` flips `c` and includes it in `changed`. Propagation continues *through* every node whose value actually flips — it does not stop at direct dependents.

Two details of the engine worth knowing:

- **Dangling guard contract**: each nonexistent dependent ID yields exactly one structured warn entry in `net.log` — a dict with `action="warn"`, `target=<ghost>`, `value` containing "dangling" *and the parent node ID*, plus `timestamp` (:48–56, :58–64, :88–94). Two ghosts → two warnings (:66–74). Warnings are emitted per (parent, ghost) pair at traversal time.
- **`changed` excludes ghosts** (:178–184), so it's built from successful state flips, not traversal visits.

## About "the tests here only cover the single-node case"

Two clarifications:

1. If you mean the `--auto-retract` CLI tests — they aren't in these observations at all, so I can't speak to their coverage.
2. If you mean `tests/test_dangling_dependents.py` — it actually covers multi-node topologies (chain :126–140, diamond :142–158, restore :112–124). What it *never* does, ironically, is assert the retracted node's **own** `truth_value`. Every assertion inspects dependents (`b`, `c`, `d`) — never `a`. The "retract sets the target to OUT" step is inference from the retract/assert symmetry at :19–24.

## What I can't tell you

- **The actual `truth_value = "OUT"` assignment.** `def \w*retract` matched nothing despite `net.retract(` appearing ~14 times in the captured lines; the implementation file wasn't searched. I can't show you the line that writes `"OUT"`.
- **Re-derivation vs. status-stamping.** Every cascade test uses single-justification nodes. No test gives a node two justifications (OR-support) to see whether it *stays* IN via an alternate antecedent. Both a real TMS recompute and a "copy parent status downward" implementation pass this entire suite.
- **Whether the retracted node itself appears in `changed`.** Never asserted either way.
- **Cycle/visited-set semantics.** The diamond converges, but nothing pins down dedup or termination on cyclic graphs.
- **The file tail.** Only lines 0–199 of 223 were captured — `test_add_justification_with_dangling` is cut off at :199, and anything after it is unseen.

## Bottom line

If `--auto-retract` is a thin CLI wrapper over `Network.retract` — the only hypothesis consistent with what we can see — then it flips the target to `"OUT"` synchronously and **cascades to the entire dependent subtree**, returning the affected node IDs and skipping (with a warning) any dangling references. But confirming that the flag *is* that wrapper requires the CLI module and `reasons/network.py`, neither of which these observations reached.

## Topics to Explore

- [file] `reasons/network.py` — Implementation home of `Network` (imported at `tests/test_dangling_dependents.py:7`); every implementation-level search returned zero matches, so this file sat outside the search scope — the actual `truth_value = "OUT"` assignment lives here.
- [function] `reasons/network.py:_propagate` — The cascade engine (issue #22); reading it settles the open questions: re-derivation from `Justification` vs. status-stamping, how `changed` is accumulated, and visited-set/cycle handling.
- [general] `cli-flag-wiring` — Find where `--auto-retract` is parsed (argparse/CLI entry module); the zero-match searches are scope failures, not proof of absence, so the flag likely lives in an unsearched file — confirm whether it's a thin wrapper over `Network.retract` or separate auto-trigger logic.
- [file] `tests/test_dangling_dependents.py` — Lines 200–223 weren't captured; read the tail to finish `test_add_justification_with_dangling` and check whether further edge cases pin down `changed`-list and warning semantics.
- [general] `multi-justification-semantics` — No test gives a node two justifications (OR-support); exploring whether a node stays `IN` via an alternate antecedent — and whether `changed` then excludes it — distinguishes true TMS re-derivation from blind status flipping.

## Beliefs

- `retract-cascades-to-all-dependents` — `Network.retract` transitively flips direct and indirect dependents to `truth_value="OUT"`, proven by chain (A→B→C) and diamond (B∧C→D) tests at `tests/test_dangling_dependents.py:126-158`.
- `retract-produces-changed-id-list` — `Network.retract` and `Network.assert_node` return a collection of node IDs whose truth values changed; dangling dependent IDs never appear in it (`tests/test_dangling_dependents.py:100-110, 178-184`).
- `propagate-skips-dangling-with-warning` — `_propagate` emits one structured `warn` log entry (keys `action`, `target`, `value`, `timestamp`) per nonexistent dependent and continues the cascade instead of raising `KeyError` (issue #22; `tests/test_dangling_dependents.py:48-94`).
- `network-mutators-share-propagate` — `retract`, `assert_node`, `challenge`, and `add_justification` all route through `_propagate`, so assertion restores dependents to `"IN"` via the same machinery retraction uses to push them `"OUT"`.
- `auto-retract-absent-from-searched-scope` — No occurrence of `auto-retract`/`auto_retract` was found in the searched code or docs (regex `auto.retract` matched zero locations), and since the searches provably missed files containing their own patterns, the CLI flag's wiring and its mapping to `Network.retract` remain unverified.
