---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: How section omission, omission lines, footer reserve, and final footer interact to allow over-budget output.

## Explanation

**Important framing up front:** the observations don't show a single file where all four mechanisms live. They show pieces split across two subsystems:

- **`reasons/derive.py`** contains the *section budgeting* (`_build_beliefs_section`, `_build_derived_section`) and one *omission line* (line 358).
- **`reasons/compact.py` and `reasons/pg.py`** contain the *footer reserve* pattern (lines 64/77 and 1931/1943).

Also note: `find_omission_terms` returned **0 matches** only because the code says `"omitted"` (derive.py:358), not `"omission"`. That search was a false negative. The wiring that assembles these pieces into one prompt is not in the observations, so the interaction below is inferred from the shown code plus the budget tests.

---

### 1. Section omission (per-section caps, no shared accumulator)

`build_prompt` in `reasons/derive.py` calls the two section builders into the same `budget`:

- Line 531: `_build_beliefs_section(nodes, derived, agents, max_beliefs=budget, ...)`
- Line 537: `_build_derived_section(nodes, derived, max_derived=budget)`

Each builder independently caps at `budget`. There is **no shared token accumulator** threaded between them — so beliefs + derived can together emit up to `~2 × budget` items before anything else is appended.

Worse, within `_build_beliefs_section` the cap is *not* a hard cap because of two floors:

- derive.py:283 — `agent_budget = max(5, int(max_beliefs * len(agent_beliefs) / total_all))` — each agent always gets at least 5.
- derive.py:~324 — `remaining = max(5, max_beliefs - count)` — locals always get at least 5, even if agents already consumed the whole budget.

The tests in `tests/test_derive_budget.py` pin this behavior explicitly:

- `TestBudgetFloor.test_floor_of_five_when_agents_exceed_budget` — expects `local_shown >= 5` even after agents eat the budget.
- `TestBudgetFloor.test_floor_applies_with_large_agent_set` — `local_shown == 5` with 200 agent beliefs and `max_beliefs=20`.
- `TestSampling.test_sample_mode_respects_budget` — only asserts `local_shown >= 5`, never an upper bound.

So "section omission" is really "cap each section at `budget` **plus** the floors", which means `sum(showing)` can exceed `budget` before any footer is emitted.

### 2. Omission lines (un-budgeted count markers)

`_build_derived_section` in derive.py appends an omission line when the cap is reached:

```python
# derive.py:358
lines.append(f"\n... ({len(derived) - count} more derived conclusions omitted)")
```

Two problems:

1. **It fires after the cap.** `break` is reached *after* the `count >= max_derived` check and *after* `max_derived` items were already emitted. So output is `max_derived` items **plus** the omission line — the count line is a bonus token cost that no check ever saw.
2. **Its tokens are never subtracted from any budget.** The footer reserve in `compact.py`/`pg.py` computes `footer_tokens` from the *footer template* only — never the omission-line text.

### 3. Footer reserve

`reasons/compact.py:64` and `reasons/pg.py:1931` both do:

```python
footer_tokens = estimate_tokens(f"Token count: ~{budget} / {budget} budget")
```

…and then use it in a single-line `would_exceed` predicate:

```python
# compact.py:77 / pg.py:1943
return _current_tokens() + estimate_tokens(line) + footer_tokens > budget
```

This is the classic "reserve the footer before appending the next line" pattern. It's correct *in isolation* — every individual line that makes it past the check leaves room for the footer at the moment of decision.

It is **not** correct in combination with the other three mechanisms, because:

- It assumes the *final* footer is exactly `footer_tokens` (the template string), when the final footer is whatever the assembled tail is (including omission markers).
- It has no visibility into cross-section accumulation (`_current_tokens()` is per-builder).
- It has no visibility into the budget floors inside `_build_beliefs_section`.

### 4. Final footer

Both modules render the same template:

```
Token count: ~{budget} / {budget} budget
```

This is the lie at the end of the pipeline. Regardless of how much the earlier section omission, floor injection, and omission lines actually inflated the output, the footer prints `~{budget} / {budget}` as if compliance was exact. Since it's computed from `budget`, **not** from the actual `_current_tokens()` at emission time, there's no way to see the overage from the footer text.

The `tests/test_derive.py::TestBuildPromptIntegration.test_build_prompt_budget_correct` test even stops short of catching it — it asserts `local_shown` is in `[5, 20]`, not that total prompt tokens are ≤ 20.

---

### The interaction, summarized

| Step | Mechanism | Gap introduced |
|---|---|---|
| 1 | `build_prompt` passes `budget` to *both* `_build_beliefs_section` and `_build_derived_section` with no shared accumulator | Output can be `~2 × budget` items |
| 2 | `_build_beliefs_section` floors (`max(5, ...)` at lines 283 and ~324) override `max_beliefs` | Per-section output can exceed `max_beliefs` on its own |
| 3 | `_build_derived_section` appends `"... N more ... omitted"` *after* hitting `max_derived` (derive.py:358) | Extra line, no budget accounting |
| 4 | Footer reserve (`footer_tokens`) only reserves room for the footer template on a per-line basis (compact.py:77, pg.py:1943) | Individual line-add decisions pass, but the accumulated total can be way over `budget` — the reserve never sees the bonuses |
| 5 | Final footer renders the *configured* `budget`, not actual token count | Over-budget output is silently reported as exactly on budget |

So over-budget output isn't caused by any single one of these. It's the bounded-per-section-plus-floors-plus-unbudgeted-omission-line-plus-template-footer combination. Each check is locally reasonable; the invariant `total ≤ budget` is never asserted anywhere.

### What the observations do not show (caveats)

- **No file shows the wiring that takes `beliefs_section` + `derived_section` + omission lines and runs them through the `compact.py`/`pg.py` footer-reserve check.** The predicates at compact.py:77 and pg.py:1943 are visible, but the surrounding loop and the `_current_tokens()` accumulation are not. The interaction above is inferred from patterns, not observed end-to-end.
- **"Section omission" as a distinct concept** (skipping a whole section vs. capping items within a section) is not directly named in the code. What's shown is *item-level* capping.
- **The byte/token estimate function** used by `estimate_tokens` is not shown (both `compact.py:64` and `derive.py` use their own estimate helpers), so the actual overage size is unquantifiable from observations alone.

---

## Topics to Explore

- [file] `reasons/compact.py` — The full `would_exceed` loop that this module wraps around section omission + footer reserve; lines 64–77 are the only excerpt we have.
- [file] `reasons/pg.py` — The parallel implementation at lines 1931–1943; diffing it against `compact.py` will reveal whether the two paths share the same over-budget bug or have drifted apart.
- [function] `reasons/derive.py:build_prompt` — The actual assembler that stitches beliefs + derived + footer; look for any token accumulator across the two section builders.
- [file] `tests/test_derive.py` — Search for assertions on total prompt length (e.g., `len(prompt.split())`). Most tests only bound `showing` counts, so the over-budget invariant may simply be untested.
- [function] `reasons/derive.py:_build_beliefs_section` — Read the proportional-budget + `max(5, ...)` floors in full context to confirm whether the `remaining` floor of 5 also fires when `max_beliefs=0`.

## Beliefs

- `per-section-budget-isolated-from-global` — `build_prompt` passes the same `budget` to `_build_beliefs_section` (derive.py:531) and `_build_derived_section` (derive.py:537) with no shared accumulator, so each section can independently consume up to `budget` items.
- `floor-of-five-breaks-budget-cap` — `_build_beliefs_section` allocates at least 5 beliefs per agent (`max(5, ...)` at derive.py:283) and at least 5 to locals (`max(5, ...)` at derive.py:~324), so per-section output can exceed `max_beliefs` regardless of the requested cap.
- `omission-line-is-unbudgeted` — `_build_derived_section` appends `"... N more derived conclusions omitted"` at derive.py:358 *after* `count >= max_derived` fires, so the omission line is emitted in addition to the cap and is never subtracted from any budget.
- `footer-reserve-scope-is-single-line` — `_current_tokens() + estimate_tokens(line) + footer_tokens > budget` (compact.py:77, pg.py:1943) only guarantees the footer fits *for the current line* within a single section's accumulator; it has no visibility into cross-section totals or omission lines.
- `footer-prints-budget-not-actual` — The final footer template (`Token count: ~{budget} / {budget} budget`, compact.py:64 / pg.py:1931) renders the configured `budget`, not the runtime token count, so over-budget output is presented as exactly on budget.
