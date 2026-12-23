---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Read the original TMS literature for formal `SL` / `CP` semantics; the code comments are only a summary.

# "Read the original TMS literature for formal SL/CP semantics" — What This Advice Means

**The short version:** *Reasons* is a re-implementation of a formal system from 1979. The in-repo comments describe that system in one-line English; the actual semantics of the two justification types — **SL (Support List)** and **CP (Conditional Proof)** — were defined by John Doyle in his 1979 paper, which this repo cites verbatim at `README.md:243`. The advice means: don't treat the comments as a specification. They are a paraphrase of a specification that lives elsewhere, and the paraphrase drops load-bearing details.

## The repo admits this everywhere

The codebase never pretends to be self-documenting on this point:

- `README.md:3` — "An implementation of Doyle's (1979) Truth Maintenance System."
- `README.md:243` — the full citation: *Doyle, J. (1979). A Truth Maintenance System. Artificial Intelligence, 12(3), 231–272.* **This is "the original TMS literature" the sentence points to.**
- `reasons/network.py:3` — the core module's docstring opens with "Implements Doyle's (1979) TMS algorithm:" — the module *is* a summary of the paper, by its own admission.
- `CLAUDE.md:5` and `CLAUDE.md:95` — one design decision is even attributed to "Doyle's insight" (retracted nodes stay in the DB so restoration needs no rederivation).

## What the comments summarize — and what they drop

| Concept | In-repo summary | What Doyle (1979) adds |
|---|---|---|
| **SL justification** | "Type SL (Support List) means the node is IN when all its antecedents are IN" (README, *Core Ideas*); "SL = all antecedents must be IN AND all outlist must be OUT" (CLAUDE.md, *Key Concepts*); `--sl a,b` → "(all antecedents must be IN)" (README, *Commands*) | The full form (SL *inlist* *outlist*); the monotone (empty outlist) vs. non-monotonic distinction; the fact that IN/OUT labels are defined **mutually recursively** with justification validity, and that support must be *well-founded* — no circular support. Cycles through non-monotonic justifications ("odd loops") are not handled by the label rule at all; they surface as contradictions. |
| **CP justification** | "`--cp a,b` — Add with CP justification (assumptions must be consistent)" (README, *Commands*). This parenthetical is the **entire** in-repo description; CLAUDE.md's *Key Concepts* never mentions CP. | The full form (CP *consequence* *inlist* *outlist*): the node is supported if its consequence is derivable under the hypothesis that the inlist is IN and the outlist is OUT. This is Doyle's mechanism for **assumptions** (default beliefs held tentatively). On contradiction it feeds nogood recording and backtracking; if the consequence later holds unconditionally, CP support is discharged into SL support. |
| **Nogood + backtracking** | "retract the responsible *premise* with minimal disruption — not an arbitrary node" (README, *Core Ideas*); "Entrenchment scoring protects evidence over speculation" (CLAUDE.md, *Design Decisions*) | Doyle's dependency-directed backtracking retracts **assumptions** — tentative, CP/non-monotonically supported nodes — not premises. |

## The second reason to read the paper: the code deviates

You can only *notice* the deviations against the original:

- **Backtracking target.** `reasons/mcp_server.py:226` tells LLM agents "The TMS will retract the weakest premise to resolve the contradiction." Premise-retraction ranked by entrenchment is a local extension; Doyle backtracks into assumptions. Whether it's an improvement is a design judgment — but you need the paper to know the difference exists.
- **Propagation mechanism.** CLAUDE.md's "BFS propagation ensures all dependents are recomputed" is a simplification of Doyle's dependency-directed label-update procedures.
- **Extensions with no 1979 counterpart.** Challenge/defend dialectics, summary nodes, staleness checking, the pub/sub event stream (`reasons/pubsub.py:1`), and the whole LLM layer (the dual TMS/FTS path at `reasons/ask.py:409–436`; audit prompts in `reasons/review.py:16`, `reasons/review_justifications.py:17`, `reasons/review_premises.py:17`, `reasons/propose_update.py:31`, `reasons/repair_premises.py:15`). The paper is the baseline for separating Doyle from local invention.
- `reasons/api.py:1407` ("TMS semantics rather than metadata strings") is a place where correctness *depends* on the formal semantics — a further reason to know them precisely.

## Caveats about the observations themselves

1. **The sentence you're asking about is not in the repo.** A literal search for "SL/CP" returns zero matches (`locate_exact_slcp_note`). It's guidance *about* the codebase — a reviewer's or onboarding note, not a code comment.
2. **The SL/CP token searches are unreliable.** `\bSL\b` and `\bCP\b` returned zero matches, yet the README excerpt in these same observations contains both tokens verbatim ("Type SL (Support List)…" and "--cp a,b | Add with CP justification (assumptions must be consistent)"). The "Doyle" search likewise missed `reasons/network.py:3` even though that line contains "Doyle". Treat the zero counts as search artifacts; don't conclude SL/CP are undocumented in Python.
3. **We haven't seen the implementation.** Only line 3 of `reasons/network.py`'s docstring was retrieved — not the propagation loop, the justification-validity predicate, or any CP handling. The `Justification` dataclass lives in `reasons/__init__.py` (per CLAUDE.md's tree) and the `--sl`/`--cp`/`--unless` parsing in `reasons/cli.py`; neither was read. The storage observation accidentally fetched the 3-line shim `reasons_lib/storage.py` instead of the real `reasons/storage.py`. So we cannot yet say how faithfully the code implements even the summarized semantics — or whether CP is implemented at all beyond the CLI table row.
4. **CLAUDE.md's project tree is stale.** TMS references appear in `reasons/mcp_server.py`, `reasons/ask.py`, `reasons/pubsub.py`, `reasons/review*.py`, `reasons/propose_update.py`, and `reasons/repair_premises.py` — none of which CLAUDE.md lists. One more instance of the general rule the advice encodes: docs drift; the paper is the stable reference.

## Topics to Explore

- [file] `reasons/network.py` — The core module; its docstring opens "Implements Doyle's (1979) TMS algorithm:" (line 3). Read the propagation loop and justification-validity predicate next to the paper's label-update procedures to see what the BFS simplification loses.
- [general] `doyle-1979-tms-paper` — Doyle, J. (1979), "A Truth Maintenance System," *Artificial Intelligence* 12(3), 231–272 (cited at `README.md:243`) — the primary source for formal SL/CP semantics, well-founded support, nogoods, and dependency-directed backtracking.
- [function] `reasons/network.py:find_culprits` — Named in CLAUDE.md's test inventory (test_backtracking.py covers "Trace, find_culprits, entrenchment"); likely the contradiction-analysis entry point — compare its premise-retraction policy against Doyle's assumption-targeted backtracking.
- [file] `reasons/cli.py` — Where `--sl`, `--cp`, and `--unless` flags are parsed into justification records; the only user-facing surface of the SL/CP distinction, and the place to confirm CP is truly implemented, not merely tabulated.
- [file] `tests/test_outlist.py` — The executable specification of non-monotonic SL semantics ("believe X unless Y"); each test case instantiates what the README compresses into one sentence.

## Beliefs

- `readme-cites-doyle-1979` — README.md:243 contains the full citation "Doyle, J. (1979). A Truth Maintenance System. *Artificial Intelligence*, 12(3), 231–272," which is the authoritative reference for the SL/CP semantics the code comments summarize.
- `sl-validity-requires-inlist-in-and-outlist-out` — The documented SL rule is: a justification is valid iff every inlist antecedent is IN and every outlist node is OUT; a node with multiple justifications is IN if any is valid (README *Core Ideas*; CLAUDE.md *Key Concepts*).
- `cp-semantics-documented-only-as-cli-table-row` — CP justification semantics appear in the repo solely as the README *Commands*-table row for `--cp` ("assumptions must be consistent"); CLAUDE.md's *Key Concepts* omits CP entirely.
- `backtracking-retracts-premise-via-entrenchment` — On nogood detection, backtracking retracts a responsible premise ranked by entrenchment ("the weakest premise" per `reasons/mcp_server.py:226`), departing from Doyle's assumption-targeted dependency-directed backtracking.
- `retracted-nodes-persist-for-restoration` — Retracted nodes remain in the SQLite database so dependents can be restored without rederivation (CLAUDE.md:95, attributed to "Doyle's insight").
