---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: `Justification.type` accepts `"CP"` (line 19) and `api.add_justification(..., cp=...)` appears in `tests/test_add_justification.py`, but the CP semantics are not visible in these excerpts; worth understanding how CP differs from SL before designing gated variants.

# CP vs SL: what the excerpts establish — and what they can't

**Short answer:** Nothing in these excerpts shows CP behaving differently from SL *at propagation time*. The one place the network consults `type` — `reasons/network.py:982`, `if j.type in ("SL", "CP"):` — routes both through the same branch. Every visible CP-vs-SL difference lives in **creation** (who builds one, what shape it gets) and **consumption** (which downstream code acknowledges it). The actual CP semantics — hinted only by `README.md:167`'s "assumptions must be consistent" — are *not* in these excerpts and need follow-up reading, most promisingly in `reasons/pg.py` and the unread bodies of the API functions.

## 1. The data model gives CP no special structure

`Justification` (`reasons/__init__.py:7`) is a single dataclass with a free-form `type: str` field (line 19, commented `"SL" or "CP"`). Every constructor call in the observations uses the same fields regardless of type — `type`, `antecedents`, `outlist`, `label`. Compare:

- Multi-antecedent SL: `Justification(type="SL", antecedents=antecedents, outlist=outlist, label=label)` — `reasons/api.py:328`
- CP: `Justification(type="CP", antecedents=antecedents, outlist=outlist, label=label)` — `reasons/api.py:331`

Structurally identical. There is **no consequent slot, no contradiction marker** — which is what a full Doyle-style conditional-proof justification would carry (see §5). So whatever distinguishes CP must live in code that *reads* `type`, not in the data itself.

## 2. CP has exactly three producers

1. **`api.add_node(..., cp=...)`** — the construction block at `reasons/api.py:326-334` (single-antecedent SL at 326, multi at 328, CP at 331, `unless=`-only SL with empty antecedents at 334). The CLI surface is `reasons add ID "text" --cp a,b` (`README.md:167`) — note CP takes a comma-separated antecedent list.
2. **`api.add_justification(..., cp=...)`** — sets `jtype = "CP"` at `reasons/api.py:444` (the `sl=`/`unless=` paths set `"SL"` at 441/447). This is what `test_add_cp_justification` exercises.
3. **`reasons/pg.py:3685`** — the only producer outside the API, and the most interesting lead: it sits 8 lines below an `"SL"` record at `pg.py:3677`, which looks like a single branch choosing between recording a direct support vs. a conditional proof. Everything else that builds justifications internally — `network.py:472/588/795`, the importers (`import_agent.py:62/115/232`, `import_beliefs.py:239`), and pg.py's six other SL sites (253, 2456, 2559, 2597, 2689, 2738) — creates **SL only**.

## 3. Propagation treats CP exactly like SL

`reasons/network.py:982` is the only type-check in `network.py` visible in these observations, and it admits both. Both are evaluated by the support-list rule demonstrated in the tests: antecedents all IN **and** outlist all OUT ⇒ justification is valid (`test_add_justification_with_outlist` shows the outlist half; `test_add_justification_registers_dependents` shows outlist members register dependents just like antecedents).

The CP test confirms this behaviorally but tests nothing CP-specific: `test_add_cp_justification` (`tests/test_add_justification.py`, assertion at line 167) adds `cp="a"` to a node already IN via `sl="a"`, then asserts only (a) the node stays IN, (b) a second justification exists, (c) its type string is `"CP"`. Round-tripping the label is all that's verified — no consistency check, no contradiction handling, no distinct propagation.

## 4. Where CP and SL actually diverge (visible evidence)

| Aspect | SL | CP | Evidence |
|---|---|---|---|
| Network evaluation | support-list rule | same rule, same branch | `reasons/network.py:982` |
| `any_mode` splitting | multi-antecedent SL decomposed into per-antecedent justifications (OR-support) | never split — antecedents stay one conjunction | `reasons/api.py:457`, `:460` |
| Type-filtered consumers | matched | silently skipped by all three | `reasons/api.py:499`, `reasons/api.py:2535`, `reasons/review_justifications.py:189` |
| Deserialization default | assumed when `type` missing | must be persisted explicitly | `reasons/api.py:2640`, `reasons/import_agent.py:147` |
| Documented semantics | standard support | "assumptions must be consistent" | `README.md:167` |

The `any_mode` exclusion at `api.py:457` — `if any_mode and jtype == "SL" and len(antecedents) > 1:` — is the most semantically loaded difference visible: splitting converts AND-support into OR-support, and CP is exempt. That is consistent with CP's antecedents being a **joint set of assumptions** you can't decompose into independent supports.

## 5. Likely lineage: Doyle-style conditional proof (inference — verify before relying on it)

The SL/CP vocabulary and the README's "assumptions must be consistent" point at Doyle's 1979 truth maintenance system: SL = support-list justification (exactly what this codebase implements), CP = conditional-proof justification used for dependency-directed backtracking — a node is believed if derivable from a set of assumptions that remain *consistent* (no contradiction derivable). Doyle's CP carries a consequent node whose OUT-ness validates the justification. This codebase has no such field and evaluates CP like SL, so CP here looks like a **provenance label** for conditionally-derived support, with any consistency enforcement living at creation time (unread body of `add_justification`) or in proof reconstruction (`pg.py`) — not in propagation.

## 6. Gaps in the observations

- **Function bodies for `add_node`/`add_justification`** (`reasons/api.py` ~320-360, ~430-500): does `cp=` enforce a consistency check, and can `cp=` combine with `unless=`? Only grep lines are visible.
- **Context around `network.py:982`**: the enclosing function and the `else` branch — whether unknown types are ignored, and where a new type must register.
- **`pg.py:3685` context**: the branch condition selecting CP over SL — the single best lead for intended semantics.
- **`reasons/derive.py`**: only the re-export shim (`reasons_lib/derive.py`) is shown.
- The SL grep reports 237 total matches but lists only ~31, so additional type-filtering consumers could exist among the unlisted sites.

## 7. Implications for gated variants

"Gated" today means SL with an outlist: `api.add_node(..., sl=..., unless="blocker-x")` per the fixture in `tests/test_report_gated.py`, and `report_gated` walks blockers → gated nodes on that basis. Three consequences:

1. **A gated CP would already propagate correctly with zero network changes** — `network.py:982` treats it as SL, and `api.py:331` shows CP can carry an outlist. The work is not in propagation.
2. **Any new type must be added to the `network.py:982` tuple or it's inert**, and must persist `type` explicitly or it silently degrades to SL on load (`api.py:2640`).
3. **The SL-only filters will silently ignore new types**: whatever `api.py:2535` does, the post-check at `api.py:499`, and the review statistics at `review_justifications.py:189` all match `"SL"` literally. Decide per-path whether a gated variant belongs there — and whether the `any_mode` splitter at `api.py:457` should apply to it.

Read `pg.py` first: if it already builds CP records to express "this would hold under hypothetical assumptions," it may already be half of the gated-variant design.

## Topics to Explore

- [function] `reasons/api.py:add_justification` — Read the full body (around lines 430-500): how `sl=`/`cp=`/`unless=` select `jtype` (441/444/447), what `any_mode` splitting does (457-460), and what the SL-only check at 499 does; determine whether CP creation enforces the README's "assumptions must be consistent" rule and whether `cp=` combines with `unless=`.
- [file] `reasons/pg.py` — The SL/CP branch around lines 3677-3685 is the only non-API producer of CP records and likely reveals the intended conditional-proof semantics (e.g., hypothetical proofs for gated nodes); contrast with the six other SL construction sites (253, 2456, 2559, 2597, 2689, 2738).
- [file] `reasons/network.py` — The evaluation branch at line 982 (`if j.type in ("SL", "CP")`) is the propagation gate for justification types; find the enclosing function and its else branch to learn what happens to justifications of any other type and where a new gated variant would hook in.
- [file] `reasons/derive.py` — Only the re-export shim (`reasons_lib/derive.py`) is visible; the actual derivation engine may branch on justification type during proof search or belief re-derivation.
- [general] `doyle-tms-cp-semantics` — Background on Doyle's 1979 truth maintenance system: SL (support-list) vs CP (conditional-proof) justifications and dependency-directed backtracking, to ground what "assumptions must be consistent" (`README.md:167`) is meant to imply and what a fuller CP implementation would entail.

## Beliefs

- `cp-and-sl-share-network-evaluation` — `reasons/network.py:982` evaluates both `"SL"` and `"CP"` justifications with the same support-list rule, so a CP justification produces identical IN/OUT propagation to an SL justification with the same antecedents and outlist.
- `cp-has-outlist` — CP justifications carry an outlist (`reasons/api.py:331` passes `outlist=outlist` to the CP constructor), so unless-style gating is representable on CP without any data-model changes.
- `any-mode-splitting-excludes-cp` — The `any_mode` splitter at `reasons/api.py:457` decomposes multi-antecedent SL justifications into per-antecedent ones (line 460) but never applies to CP; a CP justification's antecedent list always remains a single justification.
- `justification-type-defaults-to-sl` — Deserialization defaults a missing `type` field to `"SL"` (`reasons/api.py:2640`, `reasons/import_agent.py:147`), so any justification type beyond SL must persist `type` explicitly to survive a save/load round trip.
- `sl-only-filters-ignore-cp` — `reasons/api.py:2535`, `reasons/api.py:499`, and `reasons/review_justifications.py:189` all branch on `type == "SL"`, so CP justifications are invisible to those code paths (including review statistics).
