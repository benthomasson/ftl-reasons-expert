---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Search the derive loop and any CP-only tests to determine what `type="CP"` means beyond `type="SL"` (the CHANGELOG and SKILL.md don't say).

# What `type="CP"` Means Beyond `type="SL"`

## The short answer

**In the truth-propagation engine, CP behaves *identically* to SL.** The distinction is essentially a *nomenclature + feature-gating* distinction, not a semantic evaluation difference.

Look at `reasons/network.py:979-982`:

```python
# SL: all antecedents (inlist) must be IN AND all outlist must be OUT.
...
if j.type in ("SL", "CP"):
```

Both types go through the same branch. So a CP justification is IN iff all of its `antecedents` are IN **and** all of its `outlist` nodes are OUT — exactly like SL.

## Where the "different" meaning lives

The only place the semantics are spelled out is the docstring in `reasons/__init__.py:11-13`:

```
- SL (Support List): node is IN iff ALL antecedents (inlist) are IN
- CP (Conditional Proof): node is IN iff assumptions are consistent
```

So:
- **SL ("Support List")** — the node is *supported* by a set of positive antecedents. This is the classic conjunction-of-premises justification.
- **CP ("Conditional Proof")** — the node is *conditionally proven* under a set of assumptions (the `outlist`). It is contingent on those assumptions remaining consistent (i.e., staying OUT).

The words differ, but the evaluation rule is the same. CP is best thought of as *"SL whose epistemics are explicitly framed as conditional"* — the `outlist` is the "assumptions" that must remain consistent for the justification to hold.

## Concrete behavioral differences in code

Even though the truth table is identical, CP is excluded from two SL-specific features:

1. **`--any` expansion** — `reasons/api.py:457`
   ```python
   if any_mode and jtype == "SL" and len(antecedents) > 1:
       j = Justification(type="SL", antecedents=[a], outlist=outlist, label=label)
   ```
   `--any` fan-out only splits **SL** justifications into per-antecedent justifications. CP is never expanded — a CP is treated as a single indivisible conditional argument.

2. **Multi-antecedent hint / "restoration hints" logic** — `reasons/api.py:499`
   ```python
   if j.type == "SL" and len(j.antecedents) >= 2:
   ```
   Restoration hints (from `tests/test_any_mode.py:TestRestorationHints`) are only generated for SL. CP justifications don't produce a "you can restore this by re-adding premise X" hint, because a CP isn't framed as a conjunction of independently-restorable premises.

3. **Creation path** — CP is opt-in via explicit arguments:
   - CLI: `reasons/cli.py:3224` and `cli.py:3242` define `--cp` alongside `--sl`.
   - API: `reasons/api.py:301-334` — when `cp=` is passed, `type="CP"` is created; otherwise SL.
   - `reasons/api.py:441-447` shows the branching: `jtype = "SL"` (default) → `jtype = "CP"` (when `cp=` present) → `jtype = "SL"` (premise fallback with empty antecedents).

4. **Schema** — `reasons/pg.py:45`:
   ```sql
   type TEXT NOT NULL CHECK (type IN ('SL', 'CP')),
   ```
   Only these two types may be persisted. There is no third type, and there is no type that means "SL-but-with-outlist" — CP is the slot for that idea.

## The derive loop never emits CP

Every path through `reasons/derive.py` produces SL justifications:

- `apply_proposals` (line ~657) always calls:
  ```python
  api.add_node(node_id=p["id"], text=..., sl=sl, unless=unless, label=..., any_mode=...)
  ```
  It passes `sl=` and never `cp=`. Therefore **GATE proposals** (which are the derive loop's "conditional" hypotheses) are stored as **SL justifications with an `outlist`**, *not* as CP.

- `_get_depth` (line 121), `validate_proposals` (~line 614), `_build_derived_section` — none of these inspect `j.type`. They iterate over `j.get("antecedents", [])` and `j.get("outlist", [])` uniformly. So the derive loop *reads* SL and CP identically and *writes* only SL.

Conclusion: **CP is not part of the derive loop's vocabulary.** It's an API/CLI-level construct for humans who want to explicitly tag a justification as a conditional proof.

## CP-only tests

The observations show `CP_tests_occurrences` has **0 matches** — there is *no* dedicated CP test file. The only CP assertion anywhere is:

- `tests/test_add_justification.py:167` — `assert node["justifications"][1]["type"] == "CP"`

That test only asserts the type label is stored. It does **not** verify:
- that CP semantics differ from SL,
- that CP survives/retracts differently,
- that CP is excluded from `--any`,
- that CP bypasses restoration hints.

`tests/test_derive.py` contains no CP references at all — confirmed by scanning the 1000-line excerpt: derive tests exercise `DERIVE`/`GATE` proposals, but these always end up as SL (via `apply_proposals`), never CP.

## What's insufficient in these observations

- **Full `api.py` bodies around lines 301-334 and 421-499** are not shown, only the matching lines. To know *why* CP skips restoration hints, we'd want to see the enclosing function (likely `retract_node`).
- **`reasons/pg.py:3683`** (`"type": "CP"`) — presumably a migration fixture or sample seed; its context isn't shown.
- **The `Justification` dataclass** is only glimpsed via `__init__.py:19`. Whether it enforces the type constraint at construction time (vs. only at persistence) is unknown.
- **Any `check_justification` / `mark_justification` function** in `network.py` around line 982 is not shown — we only see the `if` test, not the body. It could have extra CP-specific handling just below (e.g., different treatment in `find_guarded`). The `_jaccard`-style helper isn't relevant here, but a dedicated CP branch further down can't be ruled out from the excerpt.

## Topics to Explore

- [file] `reasons/api.py` — Read the full `add_node` and `add_justification` functions around lines 280-460 to see the exact `cp` vs `sl` branching and what `jtype` controls downstream
- [function] `reasons/network.py:check_justification` — Find the function containing line 982 to confirm whether CP gets any special handling after the `if j.type in ("SL","CP"):` branch
- [file] `reasons/__init__.py` — Inspect the full `Justification` dataclass definition to see if `type` is validated or just documented
- [file] `tests/test_add_justification.py` — The only CP-asserting test (line 167); read the surrounding fixture to see what setup produces a CP
- [general] `cp-vs-sl-semantics` — Search git history / issues for PRs mentioning "Conditional Proof" to recover any design rationale not present in code

## Beliefs

- `justification-type-is-binary-slo-r-cp` — `Justification.type` is constrained by both the dataclass (`reasons/__init__.py:19`) and the DB schema (`reasons/pg.py:45`) to exactly `"SL"` or `"CP"`.
- `cp-evaluates-identically-to-sl` — Truth propagation at `reasons/network.py:982` uses the same `if j.type in ("SL", "CP")` branch, so CP has the same IN/OUT rule as SL (all antecedents IN, all outlist OUT).
- `cp-excluded-from-any-expansion` — `--any` mode fan-out at `reasons/api.py:457` only expands `jtype == "SL"`, never CP.
- `cp-requires-explicit-flag` — A CP justification is only created when `cp=` is passed to `api.add_node` / `api.add_justification` or `--cp` is passed to the CLI; the default justification path is SL (`reasons/api.py:441-447`).
- `derive-loop-produces-only-sl` — `derive.apply_proposals` always calls `api.add_node(..., sl=sl, unless=unless, ...)`, so even `GATE` proposals become SL-with-outlist justifications, never CP.
- `cp-has-no-dedicated-test-file` — The only assertion on `type == "CP"` in the test suite is `tests/test_add_justification.py:167`; there is no CP-specific test module.
