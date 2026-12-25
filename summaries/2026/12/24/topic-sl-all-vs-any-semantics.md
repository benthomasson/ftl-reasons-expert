---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: The underlying TMS modeling distinction: why `--any` produces multiple single-antecedent SL justifications rather than a disjunctive SL rule, and how MIXED cases must be manually split.

# Why `--any` fans out instead of creating a disjunctive rule

## The two-level logic of the TMS

Doyle's 1979 TMS — as summarized in `CLAUDE.md` ("Key Concepts") — enforces a strict separation of where conjunction and disjunction live:

- **Inside a justification (conjunction):** an SL justification is valid iff **all** antecedents are IN **and** all outlist members are OUT. There is exactly one validity predicate and it is purely conjunctive.
- **Across justifications (disjunction):** "Multiple justifications: A node is IN if ANY justification is valid."

There is no disjunctive justification *type*. The `Justification` dataclass (in `reasons/__init__.py` per the CLAUDE.md project map) carries a `type` field whose observed values are only `"SL"` and `"CP"` (see `tests/test_add_justification.py::test_add_cp_justification`) plus a flat `antecedents` list and `outlist` — and that flat list is always read conjunctively. Justification types classify *inference patterns* (support-logic, conditional-proof), not propositional connectives. "A ∨ B" is not a kind of justification; it is the *consequence* of a node owning two justifications.

This is why `--any` cannot create a "disjunctive SL": a disjunctive SL would duplicate the node-level aggregation rule at the justification level, forking the validity predicate through propagation (`reasons/network.py`), `explain`/`trace`, backtracking, storage round-trips, and Merkle hashing — for zero gain in expressive power.

## What `--any` actually does: a per-premise fan-out

`--any` (`any_mode=True` in the API) is syntactic sugar at the command layer. It changes the meaning of the comma in `--sl a,b,c` from AND to OR by looping over premises and creating one single-antecedent SL each. The tests pin the structure down precisely:

| Test (`tests/test_any_mode.py`) | What it proves |
|---|---|
| `test_any_creates_separate_justifications` | `sl="a,b,c", any_mode=True` → **3 justifications, 1 antecedent each** |
| `test_without_any_single_justification` | Same call without `any_mode` → **1 justification, 3 antecedents** |
| `test_any_with_single_premise_no_expansion` | One premise → one justification (the loop degenerates to a no-op) |
| `test_any_preserves_outlist` | Each fanned-out justification gets the **full outlist** duplicated |
| `test_any_survives_single_retraction` / `test_any_goes_out_when_all_retracted` | Truth behavior is genuinely disjunctive: IN while *any* premise survives, OUT only when *all* fail |
| `test_any_expands_add_justification` + `test_any_add_justification_restores_out_node` | Same fan-out on `add_justification`; appending disjunctive support flips an OUT node back IN |

Note that plain `add_justification` already delivers OR semantics without any flag — `tests/test_add_justification.py::test_added_justification_keeps_node_in_after_retract` shows a node with SL(a) and SL(c) surviving retraction of `a`. `--any` adds no capability; it compresses N commands into one.

Because the output is structurally identical to hand-built multiple justifications, downstream features treat `--any` nodes uniformly and mostly *transparently*:

- `test_add_any_returns_low_premise_count`: `premise_count` is **1** (per-justification), so the #19 "3+ premises is brittle" warning never fires for `--any` adds.
- `test_hint_with_any_flag_no_false_alarm`: restoration hints (#21) only trigger for *conjunctive* multi-premise SLs (contrast `test_hint_when_multi_premise_cascades`), so all-1-premise `--any` nodes never produce hints.

## Why the fan-out is only correct for flat disjunctions — and where MIXED breaks it

The fan-out is meaning-preserving exactly when each disjunct is a single antecedent sharing a common outlist: "a ∨ b ∨ c, unless enemy" ≡ {SL(a, out=[enemy]), SL(b, out=[enemy]), SL(c, out=[enemy])} — which is what `test_any_preserves_outlist` shows.

Now consider the MIXED case "(a ∧ b) ∨ c":

- `--sl a,b,c` → SL(a,b,c) — **too strong** (all three required; c alone won't justify).
- `--sl a,b,c --any` → SL(a), SL(b), SL(c) — **too weak** (a *alone* now justifies the node, which was never asserted).

`--any`'s expansion is fixed at one justification per premise — it cannot emit a mix of one conjunctive core plus single alternatives. So the disjunction-of-conjunctions form must be **manually decomposed**: `add x --sl a,b` followed by `add-justification x --sl c`.

The codebase acknowledges this boundary in `reasons/review_justifications.py`:

- Line 33 defines **MIXED** as "Some antecedents are required together (a core group), while…" (truncated in the retrieved excerpt — presumably "…others are individually sufficient").
- Line 52: `classification` must be one of `"ALL"`, `"ANY"`, `"MIXED"`.
- Line 55: "For MIXED: split antecedents into the two lists. `required_antecedents` are those…" — i.e., the *user* must supply the partition, because the stored flat list `[a, b, c]` is semantically underdetermined (it could mean a∧b∧c, a∨b∨c, (a∧b)∨c, …). The TMS always stores it as the conjunction — recovering a different intended reading requires information the network doesn't have.

The mechanical rewrite is then handled downstream: `reasons/cli.py:2873` (`if cls in ("ANY", "MIXED"):`) and `reasons/cli.py:2882` (`elif cls == "MIXED":`) branch on the classification, and `reasons/api.py:5035` tallies `convert_mixed` conversions among results. So "manual" here means the *grouping judgment* is user-supplied; the system automates the rewrite once `required_antecedents` is known.

## Gaps in the observations

Two caveats about completeness:

1. **The expansion implementation is missing.** Both pattern searches returned 0 matches — `find_any_flag_usage` for `any_mode` and `find_disjunction_and_antecedent_language` for `antecedent` — yet `any_mode=True` and `antecedents=[...]` appear throughout the retrieved test files. Those searches are provably unreliable (mis-scoped or broken). Consequently, the actual fan-out loop inside `reasons/api.py`'s `add_node`/`add_justification` was not captured, so I'm inferring its shape purely from test behavior.
2. **MIXED handling is inferred from grep lines only.** The full text of `reasons/review_justifications.py`, the CLI command around `reasons/cli.py:2873–2882`, and the `Justification` dataclass definition in `reasons/__init__.py` (field list, allowed `type` values) were not retrieved. The exact MIXED rewrite semantics (does it produce one conjunctive SL plus per-alternative SLs? does it preserve outlists?) should be verified against the source.

---

## Topics to Explore

- [file] `reasons/review_justifications.py` — The full ALL/ANY/MIXED classification heuristics and the `required_antecedents` split protocol (lines 33–55 are only partially visible); this defines when the TMS flags a flat antecedent list as hiding grouped disjunction.
- [function] `reasons/api.py:add_node` — Where `any_mode=True` presumably loops over the `sl` premise list to fan out single-antecedent SLs; its `add_justification` counterpart handles the append-then-restore path.
- [file] `reasons/cli.py` — Lines 2873–2882 branch on classification ANY/MIXED; reading this command shows how the user-supplied split is mechanically applied to justifications.
- [function] `reasons/network.py:Network` — The propagation engine implementing "node is IN iff any justification is valid"; confirms disjunction is free at the node level and needs no justification-type support.
- [general] `doyle-1979-tms-justification-semantics` — The original paper's justification model ((in-list, out-list) patterns, single supporting justification per IN node), which explains why OR is a node-level aggregation rule rather than a justification type.

## Beliefs

- `any-mode-produces-one-single-antecedent-justification-per-premise` — `api.add_node(..., sl="a,b,c", any_mode=True)` yields exactly three SL justifications, each with one antecedent, verifiable via `show_node` (tests/test_any_mode.py).
- `node-disjunction-emerges-from-multiple-justifications` — A node is IN iff at least one justification is valid, so two sequential plain `add_justification` calls achieve OR semantics without any `--any` flag (tests/test_add_justification.py).
- `any-expansion-duplicates-outlist-per-justification` — When `unless=enemy` is combined with `any_mode=True`, every fanned-out justification independently carries the full outlist (tests/test_any_mode.py::test_any_preserves_outlist).
- `mixed-classification-requires-user-supplied-antecedent-split` — For MIXED justifications, `reasons/review_justifications.py` requires the caller to partition antecedents into `required_antecedents` (the conjunctive core) versus alternatives, because the stored flat antecedent list cannot encode grouping.
- `any-mode-nodes-bypass-restoration-hints` — Retraction cascades emit `restoration_hints` only for multi-premise conjunctive SLs, so nodes created with `--any` (all one-premise justifications) never generate hints (tests/test_any_mode.py::test_hint_with_any_flag_no_false_alarm).
