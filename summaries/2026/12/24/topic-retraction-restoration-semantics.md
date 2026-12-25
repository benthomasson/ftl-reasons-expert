---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Explore how OUT nodes persist in the network and later become IN again without rederivation.

# How OUT Nodes Persist and Come Back IN Without Rederivation

## The core separation: durable structure vs. computed status

The whole mechanism rests on a separation the codebase makes explicit in `CLAUDE.md`:

- **Durable structure** — node ID, text, and justifications (antecedent lists + outlists). Written once (by you via `add`, or by `reasons/derive.py` via the LLM) and never destroyed by retraction.
- **Computed status** — `truth_value` (IN or OUT), recalculated by propagation from the structure.

`CLAUDE.md` states it as a design decision (~line 95): *"Retracted nodes stay in DB (Doyle's insight: enables restoration without rederivation)."* The recompute rule is in Key Concepts (~line 12): an SL justification is valid when **all antecedents are IN AND all outlist entries are OUT**, and (~line 15): *"Restoration: When a retracted node comes back IN, dependents are automatically recomputed"* via BFS propagation (~line 96).

That's the trick. Because justification records survive retraction, "restoring" a node is just re-running a cheap validity check over stored data — the expensive work (deciding *what follows from what*, i.e., `derive.py`'s LLM call) is never repeated.

## Retraction is an UPDATE, not a DELETE — evidence from the retrieval layer

The two captured test files demonstrate persistence end-to-end, even though they're ostensibly about *hiding* OUT nodes (issue #243, "hiding OUT beliefs from model-facing retrieval," `tests/test_hide_out.py:0`):

1. **Retracted nodes remain queryable.** `_setup_mixed_db` (`tests/test_hide_out.py:5`) calls `api.retract_node("premise-out")` (line 11). Afterwards, `api.search("retraction", include_out=True)` still returns it (`test_include_out_shows_all`, ~line 25), and `api.compact(include_out=True)` renders a dedicated **"OUT (retracted)"** section (`TestCompactHidesOut.test_include_out_shows_out_section`, ~lines 95–105). A deleted node can't have a section.

2. **Justifications outlive retraction.** `test_out_neighbors_not_expanded` (~line 47) creates `derived-out` with `sl="root"` and then retracts it. The edge to `root` still exists — search just declines to expand it. The support-list wasn't torn down; only the truth value flipped.

3. **Hiding is a post-match filter, and the system tells you so.** In `tests/test_lookup_id_and_hidden_out.py`, `test_out_id_match_stays_hidden` (~line 54) shows lookup still *matches* a retracted ID, then filters it. The CLI hints on stderr — `HINT = "2 matching nodes are OUT; add --show-out"` (line 73) — and the API exposes filtered IDs via an `out_hidden` out-param (`test_api_reports_hidden_ids`). The smoking gun is `TestHiddenCountMatchesShowOut._out_ids_with_show_out` (~line 150): it builds its expected set from `api.list_nodes(db_path=db)["nodes"]` filtered by `node["truth_value"] == "OUT"` — i.e., `list_nodes` returns OUT nodes as ordinary rows carrying a status field.

So #243's model-facing hiding is a presentation-layer concern layered on top of a network that deliberately keeps everything.

## The paths back to IN

All restoration routes end in the same propagation pass; none re-invoke derivation:

- **`assert NODE`** — "mark IN + cascade" (`CLAUDE.md` ~line 61), mirroring `retract NODE` "mark OUT + cascade". Re-asserting a premise makes its dependents' justifications valid again; BFS recomputes them.
- **Outlist flips (non-monotonic restoration).** `reasons/derive.py`'s `DERIVE_PROMPT` spells out the semantics (~lines 33–34): a gated conclusion "is OUT while the outlist node is IN, and **flips IN when it goes OUT**." Retracting a *blocker* automatically restores what it suppressed. The blocker set is stored inside the justification as the GATE block's `Unless:` list (~lines 81–86).
- **`defend TARGET CHALLENGE "reason"`** — "neutralise challenge" (~line 68). Since `challenge` pushes its target OUT (~line 67), defend is the dialectical route back. (Whether defense edits justifications isn't visible in the observations.)
- **`propagate`** — "recompute all truth values" (~line 81). Truth values are a pure function of premises + stored justifications, so a global recompute can never lose a node.
- **Disjunctive support.** "A node is IN if ANY justification is valid" (~line 20). Note how `derive.py`'s ALL/ANY classification (~lines 61–67) likely maps onto this: an ANY-mode conclusion ("survives as long as at least one antecedent holds") presumably becomes multiple justifications, so restoring *one* supporting chain restores the node — this is inferred, not shown.

## Why no rederivation is needed

`reasons/derive.py` is where the LLM *creates* justification records (`### DERIVE` / `### GATE` output, ~lines 73–86). Propagation only *re-evaluates* them. The expensive artifact of derivation — the antecedents, the `Unless:` list, the rationale label — is exactly what retraction preserves. The Merkle machinery (`check-integrity`, "verify per-justification hashes ... detect text mutations", `CLAUDE.md` ~line 79) reinforces the split: durable content is hash-protected; status flips don't mutate it.

## What the observations don't show

The implementation surface is missing. All four code-level greps (`^def `, `\bOUT\b`, reinstatement terms, "hidden") returned **zero matches** — which can't be literally true, since the captured `derive.py` excerpt is full of `OUT` and defines functions. The searches evidently never covered the implementation files. Missing:

- **`reasons/network.py`** (per `CLAUDE.md` ~line 28: "Network class — dependency graph + propagation + dialectical") — the actual cascade algorithm.
- **`reasons/api.py`** — `retract_node`, the assert counterpart, and the `include_out`/`out_hidden` filtering.
- **`reasons/storage.py`** — confirmation that retraction is an `UPDATE` on a `truth_value` column, and the ACID transaction boundaries during cascades.
- **`tests/test_network.py` / `tests/test_outlist.py`** — the direct retract→assert→IN and blocker-retraction round-trips.
- **`reasons log`** ("propagation history", ~line 82) — whether OUT→IN transitions are journaled.

One semantic question the captured tests raise but can't answer: `test_out_neighbors_not_expanded` explicitly retracts `derived-out` whose justification (`sl="root"`, `root` IN) is still *valid*. Does that explicit retraction survive a later `propagate`, or does propagation resurrect the node? Also note that neither captured test file performs an actual restoration round-trip — they retract and check hiding, but never assert back. Restoration behavior is documented in `CLAUDE.md`, not demonstrated in these tests.

## Topics to Explore

- [file] `reasons/network.py` — The Network class holding the BFS propagation and restoration algorithm; answers whether explicitly retracting a node with a still-valid justification survives `propagate`, and how ALL/ANY justification modes are represented.
- [function] `reasons/api.py:retract_node` — What retraction actually writes (truth_value update, event log entry), how it triggers propagation, and how its assert counterpart reinstates; also where `include_out`/`out_hidden` filtering happens.
- [file] `tests/test_outlist.py` — Direct tests of non-monotonic justifications: the retract-blocker → gate-flips-IN round trip that the captured tests only describe.
- [file] `reasons/storage.py` — SQLite schema and transaction boundaries; confirm retraction is an UPDATE not a DELETE, and how `reasons log` propagation history is persisted.
- [general] `challenge-defend-restoration` — How the dialectical layer integrates with persistence: does `challenge` add an outlist entry, making `defend` a justification-structure change that propagation reverses?

## Beliefs

- `retraction-updates-truth-value-not-structure` — `retract_node` flips a node's `truth_value` to OUT while its row, text, and SL justifications remain in SQLite; retracted nodes stay queryable via `include_out=True`, appear in `list_nodes` with `truth_value == "OUT"`, and get a dedicated "OUT (retracted)" section in `compact`.
- `out-hiding-is-post-match-filter` — search/lookup/compact still match OUT nodes but filter them from model-facing output by default (#243); filtered matches are reported via the "N matching nodes are OUT; add --show-out" stderr hint and the `out_hidden` out-param.
- `persistence-enables-restoration-without-rederivation` — A node returns to IN solely by re-evaluating its stored justifications during BFS propagation (assert + cascade, outlist flip, or defend); the LLM pipeline in `derive.py` is never re-invoked.
- `blocker-retraction-causes-gate-flip` — An outlist-gated (GATE) conclusion is OUT while its `Unless:` node is IN and automatically flips IN when that node is retracted.
- `any-valid-justification-yields-in` — A node with multiple justifications is IN if at least one has all antecedents IN and all outlist entries OUT, so restoring one supporting chain restores the node even if others remain broken.
