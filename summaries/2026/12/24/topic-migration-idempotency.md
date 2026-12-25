---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Design rerun/repair behavior around deterministic defeater IDs and outlist membership checks.

# Rerun/Repair Behavior: Deterministic Defeater IDs and Outlist Membership Checks

## Terminology mapping first

Nothing in the retrieved material uses the word "defeater." The concept decomposes into two mechanisms in this Doyle-style TMS:

1. **Outlist members** — per-justification defeaters. An SL justification is valid only while every node in its `outlist` is OUT ("believe X unless Y"). Membership is re-checked on every propagation pass.
2. **Nogoods** — recorded contradiction sets ("a set of nodes that cannot all be IN simultaneously," per `CLAUDE.md`). These carry the deterministic IDs.

So "deterministic defeater IDs" = nogood ID generation, and "outlist membership checks" = SL validity evaluation plus the filtering that `repair_smuggled_beliefs` performs. (A third defeat mechanism — `challenge`, which forces a target OUT — exists per `CLAUDE.md`, but no ID scheme for it appears in the observations.)

## Deterministic nogood IDs

The scheme is documented in the `tests/test_nogood_id.py` docstring (lines 0–5) and pinned by tests:

- **Content-addressed:** `add_nogood(["b", "a"])` → `"nogood-a-b"` — node IDs are sorted and joined with `-` under a `nogood-` prefix (`TestContentBasedIds.test_id_from_sorted_nodes`). Order-insensitivity means a rerun that enumerates the same contradiction in a different order lands on the same base ID.
- **Explicit duplicates:** re-adding the same set yields `nogood-a-b` then `nogood-a-b-2` (`test_duplicate_gets_suffix`). Reruns neither fail nor silently merge — the duplicate becomes a visible, predictably named record.
- **IDs are persisted data, not derived on read:** `TestPersistence.test_id_survives_save_load` round-trips through SQLite and the ID is unchanged. A reload-and-rerun cannot renumber anything.
- **Legacy IDs coexist:** `TestImportJson.test_import_preserves_old_format_ids` imports a nogood with ID `nogood-005` over nodes `a, b`; a subsequent `api.add_nogood(["a", "b"])` still returns `"nogood-a-b"` — the deterministic scheme doesn't collide with the old sequential namespace. `TestImportBeliefs.test_import_nogoods_preserves_old_format_ids` shows the same for markdown import (`### nogood-010: a, b`). Caveat: the suffix was *not* triggered, so a legacy record and a generated record describing the same contradiction can coexist — dedup appears keyed on the ID string, not the node set.

**Rerun consequence:** any pipeline that records contradictions is convergent. Same inputs → same canonical ID → duplicates become explicit suffixes rather than silent divergence.

## Outlist membership checks

The core rule (`CLAUDE.md`): *SL = all antecedents must be IN AND all outlist must be OUT.* `tests/test_outlist.py` (docstring, lines 0–4) pins the edge cases:

- **Absence = OUT:** `test_outlist_node_not_in_network` — an outlist entry naming a nonexistent node does not defeat the justification ("absent = not believed"). Propagation reruns are safe even before defeater nodes exist.
- **All-members rule:** `test_multiple_outlist_nodes` — with `outlist=["y", "z"]`, asserting *either* defeats; both must be OUT.
- **Any-justification escape:** `test_alternate_justification_survives_outlist` — defeaters are per-justification, not per-node; a second justification without the outlist keeps the node IN (a node is IN if *any* justification is valid).
- **Cascades are the rerun mechanism:** `test_assert_outlist_node_retracts_dependent` and `test_retract_outlist_node_restores_dependent` show that flipping an outlist member's status recomputes dependents via BFS propagation. Retracted nodes stay in the DB so restoration needs no rederivation (a `CLAUDE.md` design decision); the explicit rerun command is `reasons propagate`.
- **Explain surfaces the check result:** `steps[0]["outlist"]` when valid, `steps[0]["violated_outlist"]` when defeated (`TestOutlistExplain`).
- **Persistence:** `TestOutlistPersistence.test_round_trip` — outlist survives save/load and post-load assertion of the blocker still retracts the dependent.
- **API surface:** the `unless` kwarg maps to outlist (`api.add_node("x", ..., unless="y")`, `TestOutlistAPI`) — the same kwarg repair uses below.

## Repair: membership checks that make it rerun-safe

The implementation lives in `reasons/repair.py`; `reasons_lib/repair.py` is a 3-line re-export shim (`from reasons.repair import *`, lines 0–2), and `reasons_lib/repair_premises.py` similarly shims `reasons.repair_premises`. Legacy import paths cannot drift from the real code.

`repair_smuggled_beliefs(review_results, nodes, db_path, dry_run, search_fn)` fixes review-flagged beliefs by finding the smuggled premise and linking it as an antecedent. `tests/test_repair.py` reveals four membership checks:

1. **Existing-antecedent filter:** search hits already in the target's antecedent list are dropped — `test_skips_existing_antecedents` returns `premise-b` (already an antecedent of `derived-boil` in `_make_repair_nodes`, ≈lines 36–61) and the status is `no_candidates`. This is the key rerun-safety mechanism: after a successful repair links `premise-a`, a rerun finding `premise-a` again filters it out instead of double-linking.
2. **Premise-only filter:** derived beliefs (nodes with justifications) are excluded from candidates (`test_skips_derived_beliefs_in_candidates`) — repairs may only cite premises.
3. **Matched-ID validation:** `parse_match_response(resp, valid_ids)` intersects the LLM's `matched_ids` with the candidate set (`test_filters_invalid_ids` drops `"nonexistent"`), so hallucinated or stale IDs cannot enter a justification.
4. **Outlist preservation:** `test_preserves_outlist` sets the fixture justification's outlist to `["blocker-x"]` and asserts `mock_add.call_args[1]["unless"] == "blocker-x"` on the patched `reasons.api.add_justification`. Repair changes the *support* structure (the new antecedent goes in via the `sl` kwarg, per `test_full_repair_flow`) while preserving the *defeat* structure — a repaired belief stays defeasible by the same blockers.

The status vocabulary — `repaired`, `no_candidates`, `no_match`, `extraction_failed`, `error` (with "not found" for a node missing from the network, `test_belief_not_in_network`) — gives a rerun orchestrator distinct retry signals. `dry_run=True` computes the same `repaired` status without calling `add_justification` (`test_dry_run_no_apply`), so a dry run exactly predicts a subsequent real run.

## What the observations don't establish

- **The implementation is inferred from tests only.** Both code searches came back empty: `find_outlist_membership_checks` (pattern `outlist`) and `find_defeater_id_generation` (pattern `defeat(er)?_id|nogood`) each returned `total_count: 0` — despite the retrieved test files containing those strings dozens of times. The search corpus evidently excluded `reasons/` and `tests/` (likely only the `reasons_lib/` shims, which contain neither string). `Network.add_nogood`, the SL validity check, and `repair_smuggled_beliefs` themselves were never read.
- **`reasons/repair_premises.py` is a black box** — its shim proves it exists; nothing shows its relationship to `reasons/repair.py`.
- **`tests/test_repair.py` was truncated at line 400 of 542.** The `run_cli` helper (≈lines 20–33) implies CLI-level repair tests in the missing tail — presumably how `--dry-run` and rerun surface at the command line.
- **Add-vs-replace semantics.** Tests read `justifications[0]`, but the patched function is `add_justification` — does repair append a second justification or rewrite the first? Does the antecedent filter check all justifications or only `[0]`? And does the new justification carry the original antecedents alongside the linked premise (the `"premise-a" in ...["sl"]` substring assertion can't distinguish)? This determines exactly what a rerun sees.
- **Backtracking interaction.** `CLAUDE.md` says nogoods trigger backtracking with entrenchment scoring, but `tests/test_backtracking.py` wasn't retrieved — how deterministic nogood IDs feed retraction decisions is unverified.

## Topics to Explore

- [function] `reasons/network.py:add_nogood` — Where the content-based ID scheme and the `-2` suffix logic actually live; confirm whether dedup keys on the ID string or the node set (the legacy-coexistence question).
- [file] `reasons/repair.py` — The real repair pipeline behind the shim: candidate filtering, outlist preservation, and whether `add_justification` appends or rewrites.
- [function] `reasons/api.py:add_justification` — The `sl`/`unless` kwarg contract that repairs depend on; how outlist members are written and propagated.
- [file] `reasons/repair_premises.py` — The second repair module; its scope and whether it shares the same membership filters are unknown.
- [file] `tests/test_backtracking.py` — How nogoods (deterministic defeater sets) drive backtracking and entrenchment-based retraction after a repair.

## Beliefs

- `nogood-id-derives-from-sorted-node-ids` — `add_nogood(["b", "a"])` produces ID `nogood-a-b`; IDs are `nogood-` plus sorted node IDs joined by `-`, and re-adding the same set appends `-2`.
- `sl-validity-requires-all-outlist-out` — An SL justification holds only while every antecedent is IN and every outlist member is OUT; an outlist node absent from the network counts as OUT.
- `repair-preserves-outlist-via-unless` — `repair_smuggled_beliefs` forwards the original justification's outlist to `api.add_justification` as the `unless` kwarg, so repairs retain the original defeaters.
- `repair-excludes-existing-antecedents` — Search results already listed as antecedents of the target node are filtered from candidates, so rerunning repair after a successful link yields `no_candidates` rather than duplicating the antecedent.
- `legacy-nogood-ids-survive-import` — `import_json` and `import_beliefs` preserve old-format nogood IDs verbatim, and a later `add_nogood` over the same nodes generates the new-style ID without collision.
