---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: `.forge/proposed-entries.json` lists `topic-outlist-semantics.md` and `topic-doyle-1979-tms.md`; these are the source concepts for the IN/OUT/STALE model.

## Explanation

### What the observations can and cannot confirm

The premise of the question has two halves that split cleanly along what the observations verify.

**Unverifiable from these observations:** The specific claim that `.forge/proposed-entries.json` enumerates `topic-outlist-semantics.md` and `topic-doyle-1979-tms.md`. The first two observations both error out:

```
"list_forge_directory": { "error": "Directory not found: .forge" }
"read_proposed_entries":  { "error": "File not found: .forge/proposed-entries.json" }
```

So the codebase snapshot does not contain `.forge/` at all — the proposed-entries manifest (a FORGE artifact) is absent, and neither `topic-outlist-semantics.md` nor `topic-doyle-1979-tms.md` shows up anywhere in the reference search. Whatever content drives the IN/OUT/STALE model at runtime, it is not visible in this snapshot.

**Verifiable and strongly supported:** The conceptual linkage between Doyle's 1979 TMS and the IN/OUT model — and the outlist semantics — is woven directly into the code and docs.

### IN / OUT: grounded in Doyle's 1979 TMS

The codebase is unambiguous about its theoretical lineage:

- `reasons/__init__.py:1` opens with: *"Reason Maintenance System — data model based on Doyle (1979)."*
- `CLAUDE.md:5` restates it: *"a belief tracking system based on Doyle's 1979 Truth Maintenance System."*
- `tests/test_outlist.py:1-5` frames the whole test module: *"Doyle's key innovation: SL justifications have both an inlist (must be IN) and an outlist (must be OUT). 'Believe X unless Y is believed.'"*

The **IN** side is encoded in `Justification.antecedents` — a justification holds only when every antecedent is IN. The **OUT** side is `Justification.outlist`:

```
reasons/__init__.py:21   outlist: list[str] = field(default_factory=list)  # must be OUT
reasons/__init__.py:12   AND ALL outlist nodes are OUT
```

`CLAUDE.md:11` spells out the joint condition precisely: *"SL = all antecedents must be IN AND all outlist must be OUT."* `tests/test_outlist.py` exercises every edge case: outlist node absent treated as OUT (`test_outlist_node_not_in_network`), outlist triggering cascades (`TestOutlistCascading`), outlist persistence through SQLite (`test_round_trip`), and outlist via the CLI (`test_add_with_unless`). `reasons/derive.py:5` also documents that negative chains are realized *"via outlist semantics (GATE beliefs)."*

So `topic-outlist-semantics.md` and `topic-doyle-1979-tms.md` — if they exist in the FORGE corpus — are clearly the source concepts for the **IN/OUT** half of the model.

### STALE: an extension, not a Doyle concept

Here the claim is more nuanced. The **STALE** half is *not* part of Doyle's 1979 TMS. Doyle's model is purely a truth-maintenance algebra over IN/OUT. In this codebase, staleness is a separately computed view layered on top:

- `reasons/check_stale.py` (765 lines) detects it by hashing the source file and comparing against `node.source_hash` — full-file SHA-256, plus an optional `pinned_lines_hash` for line-pinned beliefs.
- `check_stale()` returns a **list of result dicts** — not a change to `node.truth_value`. The results carry `reason` values like `content_changed`, `source_deleted`, `lines_moved`, and `truncated_hash`.
- `check_stale()` skips nodes whose `truth_value != "IN"` (`test_skips_out_nodes`). So STALE is a property *of currently-IN beliefs whose sources have drifted*, not a fourth truth value.
- Downstream, `reasons/propose_update.py` folds staleness into the LLM-driven proposal taxonomy: `FAILURE_MODES` includes `"stale"`, and `BASES` includes `"source-divergence"` — the cheap-to-accept basis.

So the correct framing is: **IN/OUT comes from `topic-doyle-1979-tms.md` and `topic-outlist-semantics.md`; STALE is this implementation's own source-drift extension.** If `.forge/proposed-entries.json` groups all three under one concept, it's treating the Doyle lineage as the foundation and staleness as the maintenance layer built on top. The observations confirm the foundation, but cannot confirm the FORGE manifest itself.

### What's missing

To fully confirm the original claim you'd need:
1. The `.forge/proposed-entries.json` file itself (absent from the snapshot).
2. The two referenced `.md` files (`topic-outlist-semantics.md`, `topic-doyle-1979-tms.md`), which do not appear anywhere in the reference search.
3. If they live in another repo, the `repos` map used by `resolve_source_path` (`reasons/check_stale.py`) would show where.

## Topics to Explore

- [file] `reasons/__init__.py` — Declares the Doyle-attributed data model, including the `outlist` field and its "must be OUT" contract; the canonical source of the IN/OUT semantics claim
- [file] `reasons/check_stale.py` — Implements the STALE layer as a source-hash comparison producing a separate result list, demonstrating it is not a Doyle truth value
- [function] `reasons/check_stale.py:check_stale` — The central function deciding staleness verdicts (`content_changed`, `source_deleted`, `lines_moved`, `truncated_hash`) for IN nodes only
- [file] `tests/test_outlist.py` — Each class documents a Doyle-semantics invariant (basic outlist, cascading, multi-justification, persistence, API); a compact oracle for the IN/OUT model
- [general] `forge-proposed-entries-manifest` — Where `.forge/proposed-entries.json` lives at authoring time and how its entries map to belief nodes; not present in this snapshot

## Beliefs

- `forge-directory-missing` — The observed snapshot reports `.forge` as "Directory not found", so `.forge/proposed-entries.json` is not present and its manifest cannot be inspected
- `doyle-1979-grounds-in-out-model` — The codebase explicitly attributes its IN/OUT belief model to Doyle (1979) at `reasons/__init__.py:1`, `CLAUDE.md:5`, and `tests/test_outlist.py:3-5`
- `justification-holds-only-when-antecedents-in-and-outlist-out` — An SL justification is valid exactly when all `antecedents` are IN and all `outlist` nodes are OUT (`reasons/__init__.py:12,21`; `CLAUDE.md:11`)
- `stale-is-a-source-drift-check-not-a-truth-value` — `check_stale()` returns result dicts with `reason` fields and does not add a third truth value; it only evaluates nodes already `IN` (`reasons/check_stale.py`, `test_skips_out_nodes`)
- `propose-update-maps-stale-to-a-failure-mode` — `reasons/propose_update.py` treats staleness as an LLM-audit failure mode (`FAILURE_MODES` contains `"stale"`) with basis `"source-divergence"`, distinct from Doyle's truth-maintenance machinery
