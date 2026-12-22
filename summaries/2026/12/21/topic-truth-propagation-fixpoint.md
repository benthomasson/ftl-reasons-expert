---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Find the actual `IN`/`OUT` recomputation routine (likely `reasons/derive.py` or a sibling of `api.add_node`/`api.retract_node`); this is where a real ATMS would need to introduce environment-union and label-pruning.

# Where the `IN`/`OUT` Recomputation Actually Lives

## Short Answer

The premise needs one correction: **`reasons/derive.py` is conclusively *not* the recomputation routine.** Every function it exposes — `build_prompt`, `parse_proposals`, `validate_proposals`, `apply_proposals`, `write_proposals_file`, `find_similar_out` (see the import list at `tests/test_derive.py:5-17`) — is LLM-prompt plumbing. It renders the network into a prompt, parses `DERIVE`/`GATE` proposals out of the model's response, validates them, and delegates application back to `api`. It *reads* truth values (`reasons/derive.py:208`) but never assigns them.

The recomputation routine lives one layer down, in code the observations did not reach: the **`Network` class in `reasons/network.py`** (imported at `reasons/api.py:22`, `from .network import Network`), reached through the bodies of `api.add_node` / `api.retract_node` in the unobserved ~6,450 lines of `reasons/api.py` (only lines 1–250 of 6,702 were read).

## What `reasons/derive.py` Actually Does

- **Lines 21–111**: the `DERIVE_PROMPT` template. It *describes* the RMS to the LLM — three node kinds (lines 27–35), outlist/GATE semantics (lines 33–35, "the conclusion is OUT while the outlist node is IN, and flips IN when it goes OUT"), and the cascade claim at line 37 ("When a base premise is retracted, all derived conclusions that depend on it cascade OUT automatically"). This is documentation-of-behavior, not implementation-of-behavior.
- **Lines 114–136**: `_get_depth` — a read-only traversal that follows `node_data.get("supporting_justification")`, an integer index into the node's `justifications` list (≈ lines 127–131), with a cycle guard at ≈ line 126.
- **Lines 184–349**: `_build_beliefs_section`, which filters `v.get("truth_value") == "IN"` (line 208) — a *consumer* of computed status.
- **Lines 351+**: `_build_derived_section`, `parse_proposals` (the `DERIVE` vs `GATE` decision at line 423), `build_prompt` (line 444), and the validate/apply helpers in the unread tail (~lines 450–697).

(`reasons_lib/derive.py` is a 3-line re-export shim — `from reasons.derive import *` — so there's no second implementation hiding there.)

## Evidence Trail for Where the Recompute Lives

1. **`tests/test_derive.py:40`**: `api.add_node("derived-ab", ..., sl="fact-a,fact-b", label="test", ...)` — a *single* call admits a node plus an SL justification, and `test_build_prompt_basic` immediately asserts `total_in == 4`. Propagation is synchronous inside `add_node`.
2. **`_with_network` (`reasons/api.py` ≈ lines 120–174)**: `__enter__` snapshots `{nid: n.truth_value}` when pubsub subscribers exist; `__exit__` re-reads and calls `pubsub.compute_changes(self._before, after, db_path)`. A before/after truth-value diff only makes sense if **write calls mutate truth values between enter and save** — the cascade runs inside the `with` block.
3. **`ensure_namespace` (≈ lines 226–250)** calls `net.add_node(id=..., text=..., metadata=...)` directly on the `Network` object — `Network` owns node mutation; `api` functions are load → mutate → save → publish wrappers.
4. **`supporting_justification` is the recompute's fingerprint.** Whichever routine computes and stores that index is the routine you're looking for. Its presence means the system is doing Doyle-style *support selection* (a node is IN iff it has one valid supporting justification: antecedents IN, outlist nodes OUT) — not ATMS label maintenance.
5. `from . import Justification` (`reasons/api.py:19`) — justifications are first-class records defined in the package root (`reasons/__init__.py`, unobserved).

## Where ATMS Environment-Union and Label-Pruning Would Hook In

- **Admission path** — `api.add_node(sl=..., unless=...)` → `Network`'s justification-add method. Today this presumably validates antecedents, sets `supporting_justification`, and cascades dependents. The ATMS version performs **environment-union** here: the node's label becomes the cross-product of antecedent environments combined with "out-assumptions" derived from the `unless` nodes' environments, filtered against nogoods.
- **Retraction path** — `api.retract_node`. Today, an eager cascade (as advertised at `derive.py:37`). The ATMS version records a nogood and performs **label-pruning**: drop environments containing the retracted premise, drop non-minimal (subsumed) environments, flip nodes whose label becomes empty. No cascade needed — labels persist.
- **The field to replace**: `supporting_justification` (an `int`) is the single-justification analogue of an ATMS label. Swapping it for a set of environments + a nogood database is the core refactor.
- **`ANY` mode is where label-union matters most**: the prompt (≈ lines 63–70) distinguishes ALL (conjunctive support) from ANY (each antecedent independently sufficient). `apply_proposals` in the unread tail presumably encodes ANY as multiple justifications; in an ATMS this falls out for free as the union over justification labels.
- **Two backends must change**: `_pg_dispatch` (≈ lines 188–196) forwards every call to `PgApi` in `reasons/pg.py`, so the semantics are implemented twice.
- **Contract to preserve**: `pubsub.compute_changes` consumes before/after `truth_value` maps; the event stream must keep firing identically after any ATMS rewrite.
- **Speculative lead**: `reasons/api.py:16` imports `itertools.combinations` — in a TMS codebase, that's the signature of pairwise nogood/conflict enumeration somewhere in the unread region (or it's just tag filtering).

## Reliability Caveat: The Zero-Match Greps Are Not Evidence

All three pattern searches returned 0 matches, and all three are contradicted by content we can literally see:

- `(environment|nogood|label)` → 0 matches, yet "Label:" appears verbatim in `DERIVE_PROMPT` (≈ line 78) and `label=` kwargs appear throughout the tests. (Note the naming collision: "Label" in this codebase means *LLM rationale text*, not an ATMS label.)
- `["'](IN|OUT)["']` → 0 matches, yet `derive.py:208` contains `"IN"` literally.
- `def (add_node|...)` → 0 matches, yet `api.add_node` demonstrably exists (tests call it).

The regex-with-alternation searches are broken or scoped; symbol search works fine (679 hits for "derive" across `cluster.py`, `compact.py`, `derive.py`). So we **cannot** conclude from these greps that environment/nogood machinery is absent — we can only say nothing *observed* shows it, and everything observed behaves as an eager, Doyle-style RMS.

## What's Missing

The observations are insufficient to name the exact function. Needed: (1) `reasons/network.py` in full — the prime suspect; (2) `reasons/api.py` lines 250–6702, specifically `add_node`, `retract_node`, `export_network`; (3) `reasons/__init__.py` (where `Justification` is defined); (4) `reasons/pg.py` and `reasons/pubsub.py`; (5) a *working* regex grep for `truth_value`, `supporting_justification`, `recompute`, `propagate`, `cascade`.

---

## Topics to Explore

- [file] `reasons/network.py` — The `Network` class owns node mutation (`net.add_node` is called directly in `ensure_namespace`); the IN/OUT propagation and `supporting_justification` selection almost certainly live here.
- [function] `reasons/api.py:add_node` — The single entry point that admits nodes with `sl=`/`unless=` justifications and must trigger synchronous propagation before `_with_network` saves; read the unobserved lines 250–6702.
- [function] `reasons/api.py:retract_node` — The cascade trigger; the pubsub before/after diff proves truth values flip during this call.
- [file] `reasons/pg.py` — The `PgApi` backend that `_pg_dispatch` forwards to; check whether truth-maintenance semantics are duplicated and where ATMS changes would need mirroring.
- [general] `atms-label-migration` — Sketch how replacing the `supporting_justification` index with environment sets plus a nogood database would change add/retract paths, and where label-pruning hooks in.

## Beliefs

- `derive-py-produces-proposals-not-truth-values` — `reasons/derive.py` contains only prompt-building, parsing, validation, and application helpers; it reads `truth_value` (line 208) but never recomputes or writes IN/OUT status.
- `network-class-owns-truth-propagation` — `api.ensure_namespace` mutates the graph via `net.add_node` directly (≈ line 244) and `api.py` imports `Network` from `reasons.network` (line 22), placing justification admission and IN/OUT propagation in `reasons/network.py`, not `derive.py`.
- `recompute-runs-synchronously-per-write-call` — `_with_network` snapshots `truth_value` on entry and diffs it via `pubsub.compute_changes` on exit (≈ lines 120–174), proving IN/OUT status is recomputed inside each write call before save, not lazily on read.
- `node-tracks-supporting-justification-index` — Derived nodes store `supporting_justification` as an integer index into their `justifications` list (`derive.py:127–131`), indicating Doyle-style RMS support selection with no environment/nogood structures in any observed code.
- `pg-backend-duplicates-truth-maintenance-semantics` — `api._pg_dispatch` forwards every public call to `PgApi` in `reasons/pg.py` (≈ lines 188–196), so IN/OUT semantics exist in two backends and any ATMS environment/label machinery must be implemented in both.
