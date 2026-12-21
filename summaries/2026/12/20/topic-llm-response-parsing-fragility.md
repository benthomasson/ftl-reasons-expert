---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Whether all parsers should converge on one strategy (e.g., `raw_decode`) instead of mixing regex-locate with scan-locate.

# Should all parsers converge on one strategy?

**Short answer: no — "all parsers" is the wrong scope. But the LLM-response JSON extractors should converge, and the evidence points clearly at `raw_decode` scan-locate as the target.**

## The codebase has three parsing categories, not one

Conflating them is the trap in this question. Based on the observations:

**Category 1 — Trusted, app-serialized JSON (`json.loads` is correct).**
The `json.loads` census reports 195 sites (only a sample is shown), and the visible ones are all trusted data: DB row decoding in `reasons/pg.py` (lines 371, 416, 631, 665, 694, 708, 710, 772, 829, 883, 972), snapshot/impact columns in `reasons/api.py` (lines 6370–6432), file reads (`api.py:4190, 4240`), and service payloads (`mind_service.py:75`, `embeddings.py:135`). These strings were serialized by this application. Converging them on scan-locate would add failure modes where none exist and obscure the fact that no locating is needed.

**Category 2 — JSON embedded in noisy LLM prose (the contested ground).**
This is where the strategies actually diverge:

| Parser | Location | Strategy |
|---|---|---|
| `parse_update_proposals` | `propose_update.py:164` | scan `[` positions → `raw_decode` (:175) |
| `parse_extract_response` | `repair.py:130` | `raw_decode` (:154) |
| `parse_match_response` | `repair.py:143` | `raw_decode` (:154) |
| `parse_triage_response` | `repair.py:204` | `raw_decode` (:211) |
| `parse_soften_response` | `repair.py:226` | `raw_decode` (:233) |
| `parse_repair_response` | `repair_premises.py:81` | `raw_decode` (:88) |
| `parse_review_response` | `review.py:180` | scan `[` positions → `raw_decode` (:191) |
| `parse_justification_review` | `review_justifications.py:67` | `raw_decode` (:74) |
| `parse_premise_review_response` | `review_premises.py:86` | `raw_decode` (:93) |
| `parse_verify_response` | `verify.py:90` | regex `\{.*\}` DOTALL (:97) → `json.loads` (:101) |
| inline ID-list extraction | `api.py:4840` | regex `\[.*?\]` lazy → `json.loads` (:4842) |
| inline ID-list extraction | `pg.py:1144` | same lazy regex, **duplicated verbatim** |
| `extract_tool_call` | `ask.py:111` | per-line `json.loads` (:122) |
| `_parse_cli_json` | `llm.py:123` | whole-string `json.loads` (:129) |
| `parse_proposals` | `derive.py:377` | **unknown — not in any strategy sample** |
| `parse_contradiction_response` | `contradictions.py:70` | **unknown — not in any strategy sample** |

**Category 3 — Deliberately formatted markdown, not JSON (regex is the right tool).**
`import_beliefs.py:75, 141` (`### (\S+) [(IN|OUT|STALE)]`), `api.py:5694` (`### NOGOOD ...`), `api.py:5941` (`- [(KEEP|RETRACT)]`), `ask.py:209`. The prompts request these line formats; `raw_decode` doesn't apply. These should never converge.

## Why `raw_decode` should win *within* Category 2

The two regex-locate sites aren't "different but equal" strategies — they're weaker implementations of the same job, each with a latent correctness bug:

- **Lazy bracket match (`api.py:4840`, `pg.py:1144`):** `\[.*?\]` with DOTALL stops at the *first* `]`. For `[[1,2],[3]]` it yields `[[1,2]` → `json.loads` raises. For `["a]b"]` it yields `["a]` → invalid, and `finditer` resumes past the consumed text, orphaning the remainder. It only survives because those responses apparently contain flat arrays of bracket-free IDs.
- **Greedy brace match (`verify.py:97`):** `\{.*\}` DOTALL spans from the first `{` to the *last* `}` in the entire response. Trailing prose containing `}`, or a second JSON object, corrupts the `json.loads` at line 101. It only survives under a "single object, brace-free prose" contract that nothing visible enforces.

The `raw_decode` scan is grammar-aware: a `]` or `}` inside a string doesn't terminate it, nesting parses correctly, and you get the end index for free. It's also already the **de facto majority** — 11 `raw_decode` matches across 7 files vs. 2 regex-locate sites. Converging `verify.py`, `api.py:4840`, and `pg.py:1144` onto it is a much smaller change than the reverse.

## But even Category 2 shouldn't converge on a *bare* scan

Three design constraints the observations imply:

1. **Shape differs per caller.** Array-scanners (`propose_update.py:167`, `review.py:183` — "at each `'['` position") vs. object-scanners (`repair.py:146` — "find JSON object"). A shared helper needs an `expected="array"|"object"` parameter rather than one hardcoded start character.
2. **Fast path first.** Most responses are clean or fenced JSON. `_parse_cli_json` (`llm.py:123→129`) shows the pattern: when the transport guarantees format, plain `json.loads` suffices. A shared helper should try fence-stripping + `json.loads` before scanning.
3. **Validation is orthogonal.** `repair.py:143 parse_match_response(response, valid_ids)` filters decoded items against known IDs. Converging *extraction* doesn't mean converging that.

## The real cost of the current mix

It's not just aesthetic. `repair.py` instantiates `json.JSONDecoder()` three separate times (lines 149, 206, 228), one per parser, each with its own near-identical scan loop; the review-family quartet repeats it four more times. The `api.py:4840` / `pg.py:1144` duplication is verbatim. And failure modes are now file-specific: `verify.py` breaks on brace-y prose, `api.py`/`pg.py` break on nested arrays, the review family doesn't — so "how do we parse LLM JSON here?" has no single answer.

**Recommendation:** extract one helper, e.g. `extract_json(response, expected=None)` — strip fences, try `json.loads`, fall back to a `raw_decode` scan over candidate `{`/`[` positions, return `(obj, end_index)`. Migrate `verify.py:97`, `api.py:4840`, and `pg.py:1144` first (they carry latent bugs), then collapse the nine scan loops. Leave Categories 1 and 3 untouched.

## What the observations can't tell us

- **Function bodies.** We have grep lines, not loops — we can't see fallback order, fence handling, or whether `json.loads` is tried before scanning anywhere.
- **Truncation.** The `json.loads` census reports 195 hits but shows ~30; parser helpers report 84 but show ~30. `derive.py:377` and `contradictions.py:70` appear in the helper census but in *no* strategy sample — they may use `json.loads` directly and belong in Category 2 or may parse markdown. Any convergence claim is incomplete until they're classified.
- **`api.py:2495`** (`json.loads(json_str)`) — trusted or LLM-derived? Unknown.
- **Prompt contracts.** Whether the LLM prompts specify JSON-only output determines how defensive the helper must be. No prompt text is in the observations.

## Topics to Explore

- [function] `reasons/repair.py:parse_extract_response` — The reference scan-locate implementation (decoder at :149, `raw_decode` at :154); read the full loop to use as the template for a shared extraction helper.
- [function] `reasons/verify.py:parse_verify_response` — The lone greedy-brace variant (:97–:101); check for fallbacks and construct a failing input with `}` in trailing prose.
- [file] `reasons/derive.py` — `parse_proposals` (:377) appears in the helper census but no strategy sample; classify it before claiming convergence coverage.
- [function] `reasons/api.py:parse_dedup_plan` — Line-oriented markdown parsing via `re.match` (:5941); the counterexample showing where regex remains correct and `raw_decode` doesn't apply.
- [general] `llm-json-extraction-helper` — Design of a unified `extract_json(response, expected)` with fast path plus `raw_decode` scan; the natural landing spot for the convergence.

## Beliefs

- `rawdecode-scan-dominates-llm-json-parsing` — Nine LLM-response parsers across seven files use the `raw_decode` scan, versus two regex-locate sites (`verify.py:97`, `api.py:4840`/`pg.py:1144`).
- `lazy-bracket-regex-truncates-nested-arrays` — The `\[.*?\]` DOTALL pattern at `api.py:4840` and `pg.py:1144` stops at the first `]`, so nested arrays or `]` inside strings yield invalid input to `json.loads`.
- `greedy-brace-regex-spans-prose` — `verify.py:97`'s `\{.*\}` DOTALL match runs from the first `{` to the last `}` in the whole response, so trailing prose containing `}` corrupts the `json.loads` at :101.
- `repair-reinstantiates-decoder-per-parser` — `repair.py` constructs a fresh `json.JSONDecoder()` at lines 149, 206, and 228, one per parse function, instead of sharing a single decoder or helper.
- `markdown-line-parsers-are-out-of-scope-for-convergence` — `import_beliefs.py:75/:141`, `api.py:5694/:5941`, and `ask.py:209` parse deliberately formatted markdown lines, not embedded JSON, so regex-locate is correct there and `raw_decode` convergence does not apply.
