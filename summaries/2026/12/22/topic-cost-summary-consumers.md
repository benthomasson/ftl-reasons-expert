---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Grep `total_cost_usd` outside `reasons/llm.py` (CLI, API, `reasons.derive`) to find every consumer that must learn to respect `unpriced`.

# Blast-Radius Analysis: `total_cost_usd` Consumers vs. the Planned `unpriced` Concept

## Why this grep matters

The goal is to introduce `unpriced` — presumably a state for LLM calls whose cost can't be computed (e.g., a model missing from the pricing table). Before writing that code, we need every place that reads `total_cost_usd`, because each one currently *conflates "no price data" with "free"*. Two facts from the observations frame everything:

1. **`unpriced` does not exist yet** — zero matches in code (`all_unpriced_references_in_code`) *and* zero in docs (`unpriced_in_docs`). This is pre-implementation reconnaissance, not refactoring.
2. **The literal key appears in exactly two files** — `reasons/llm.py` (8 refs, the producer) and `tests/test_llm.py` (10 refs). No production module outside `llm.py` reads the key directly.

That second fact is the headline: the blast radius of the *literal key* is tests-only. The blast radius of the *concept* is different, and larger.

## The producer: `reasons/llm.py`

Where the number lives and flows:

| Line(s) | Role |
|---|---|
| 57, 59–63 | `_cost_tracker` global behind `_cost_lock`, initialized with `"total_cost_usd": 0.0` |
| 75 | `reset_cost_tracker()` zeroes it |
| 84 | `get_cost_summary()` returns a **deepcopy of the whole tracker** |
| 94–95 | `format_cost_summary()` appends `$X.XXXX` only **when `total_cost_usd > 0`** |
| 109 | `_record_cost()` adds into the global total |
| 114, 120 | Per-model (`by_model`) stats initialize/add the same key |
| 152 | **Ingestion**: `cost_usd = data.get("total_cost_usd", 0.0)` from an external JSON payload |

Line 152 is the wire boundary: the test mocks (`tests/test_llm.py:67, 121, 129, 172`) show the payload shape — `{"result": ..., "usage": {}, "total_cost_usd": ...}` — emitted by some subprocess that `llm.py` parses.

## Direct consumers outside `llm.py`: only the tests

All 10 non-`llm.py` references are in `tests/test_llm.py`, in two roles:

- **Wire-protocol mocks** (67, 121, 129, 172): every mocked payload hardcodes `"total_cost_usd": 0.0`. These pin the subprocess JSON schema. Note the key is *always present* in the mocks, so the `.get(..., 0.0)` default path at `llm.py:152` is never exercised — if `unpriced` travels over the wire as omission or `null`, these mocks and the parser must change together.
- **Aggregation assertions** (343, 351, 363, 388, 433, 443): fixture payloads plus checks like `== pytest.approx(0.0021)` (351), `== pytest.approx(0.03)` (443), and exact `== 0.0` (388, 433). These pin the arithmetic — and exact-zero assertions are exactly where an `unpriced` bucket (counted separately from genuine zero-cost) will break first.

## The real production consumer: `reasons/cli.py` — but only through two functions

The CLI never says `total_cost_usd`. Its coupling is entirely via function-local imports from `.llm` (note: `cli.py`'s top-level imports are only `argparse`, `json`, `os`, `sys`, `Path`, `version`, and the sibling `api` module — no `llm`). The pattern repeats across **at least six command implementations**:

| Block | Reset | Format & print to stderr |
|---|---|---|
| 1 | 1861–1862 | 1960–1962 |
| 2 | 2469–2470 | 2496–2499 |
| 3 | 2505–2506 | 2531–2534 |
| 4 | 2538–2539 | 2604–2606 |
| 5 | 2649–2650 | 2681–2684 |
| 6 | 2691–2692 | (beyond shown matches) |

Each block is: `reset_cost_tracker()` → LLM work → `cost = format_cost_summary()` → `if cost: print(f"  {cost}", file=sys.stderr)`.

Consequences for `unpriced`:

- **Good news**: the CLI consumes a formatted *string*, not the number. Centralize `unpriced` rendering in `format_cost_summary()` (`llm.py:87–95`) and every CLI site inherits it with zero changes.
- **Bad news**: the `> 0` gate at `llm.py:94` means an all-unpriced run currently contributes no dollar figure — unpriced and free are indistinguishable. And the `if cost:` guards (1961, 2498, 2533, 2605, 2683) drop empty summaries entirely, collapsing "nothing to show" and "everything unpriced" into the same silence.
- `reset_cost_tracker()` (`llm.py:75`) must also reset whatever `unpriced` state is added, or counts leak across commands.

Caveat: the `cost` grep on `cli.py` matched 69 times but only 24 matches are shown (nothing past line 2692). The literal-key grep proves no *direct* usage, but other indirect patterns (e.g., a `get_cost_summary()` call or JSON output embedding the tracker) can't be ruled out in the unobserved tail.

## Non-consumers: `reasons/api.py` and the derive module

- `reasons/api.py`: the only "cost" matches (3058–3062) are **false positives** — `cost = len(nid.split("-")) + 1` with a `used + cost > budget` check is a graph-path/node-depth budget, not money. The API surfaces no LLM cost data today; if `unpriced` belongs in API responses, that's *new* surface, not a modification.
- The derive module: zero "cost" matches. Either it doesn't invoke the LLM, or it does so without ever touching cost — the observations can't distinguish these, which matters because unpriced calls made via `derive` would land in the global tracker invisibly.

## Hazard map: conflation points `unpriced` must break

1. **`llm.py:152`** — `.get("total_cost_usd", 0.0)` maps *absent* → $0.00 silently. Worse, a present-but-`null` value returns `None` (the default only fires on absence), which would then hit `+= cost_usd` at line 109 — as far as the observed lines show, a `TypeError`. The parser tolerates absent-or-numeric only.
2. **`llm.py:94`** — the `> 0` gate suppresses the dollar figure, making unpriced indistinguishable from free in every CLI cost line.
3. **`llm.py:109/120`** — a single scalar can't separate "sum of priced calls" from "priced + unpriced mixed"; an additive `unpriced_calls` counter (global and per-model at 114) is the natural fix.
4. **`llm.py:84`** — `get_cost_summary()` deepcopies the whole tracker, so new keys flow automatically into every programmatic consumer's dict. Currently that's tests only, per observed data.
5. **`tests/test_llm.py:388, 433`** — exact `== 0.0` assertions will fail the moment unpriced calls are counted separately, unless those fixtures are genuinely zero-call cases.

## What the observations can't tell us

- **The pricing lookup is invisible.** `_record_cost` (`llm.py:103`) receives `cost_usd` as a parameter; whatever computes it (tokens × price) — the true origin of "no price for this model" — sits in the ~57 unshown matches of the 90-match `llm.py` grep.
- **The wire producer** behind the JSON parsed at line 152 (the mocks suggest a CLI subprocess protocol) — needed to define how `unpriced` travels.
- **45 of 69 CLI matches unobserved** past line 2692.
- **Test function names** for the mocks/asserts, so we can't map line-level readings to named behaviors.
- **`unpriced` semantics** are undefined anywhere — counter, boolean, or sentinel must be decided before consumers can be updated.

## Topics to Explore

- [file] `reasons/llm.py` — The 90-match "cost" grep is truncated around line 109; the unseen region contains the pricing computation feeding `_record_cost` — the origin point where a model without price data would first be declared `unpriced`.
- [function] `reasons/llm.py:format_cost_summary` — The single formatting chokepoint behind every CLI cost line (cli.py:1960, 2497, 2532, 2605, 2682); centralizing `unpriced` rendering here updates all consumers at once.
- [file] `reasons/cli.py` — 45 of 69 "cost" matches lie beyond line 2692 and are unobserved; scan them to rule out other consumer patterns such as `get_cost_summary()` calls or JSON output embedding the tracker.
- [file] `tests/test_llm.py` — Payload mocks at lines 67/121/129/172 pin the subprocess JSON wire protocol, and assertions at 351/388/433/443 pin aggregation arithmetic; both must evolve in lockstep with `unpriced`.
- [general] `unpriced-semantics` — Decide the representation (absent key vs. `null` vs. separate `unpriced_calls` counter vs. per-model flag) before touching any consumer, since `.get(..., 0.0)` at llm.py:152 and the `> 0` gate at line 94 constrain which choices are safe.

## Beliefs

- `unpriced-has-zero-references` — Neither source code nor documentation contains the string "unpriced" (0 matches in both greps), so introducing it is greenfield work and this grep is pre-change reconnaissance.
- `total-cost-usd-literal-confined-to-llm-and-tests` — All 18 literal references live in `reasons/llm.py` (8) and `tests/test_llm.py` (10); `reasons/cli.py`, `reasons/api.py`, and the derive module never read the key directly.
- `cli-consumes-cost-via-format-cost-summary` — Every observed CLI cost touchpoint is `reset_cost_tracker()` before LLM work and `format_cost_summary()` printed to stderr afterward; the CLI never touches tracker keys or dict structure.
- `absent-total-cost-usd-maps-to-zero-cost` — The `.get("total_cost_usd", 0.0)` at `reasons/llm.py:152` silently converts a missing cost field into $0.00 at the subprocess wire boundary.
- `zero-total-cost-usd-suppresses-dollar-display` — The `if s["total_cost_usd"] > 0` gate at `reasons/llm.py:94` makes an unpriced (zero-sum) run indistinguishable from a genuinely free one in every CLI cost line.
