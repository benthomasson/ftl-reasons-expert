---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Other prompts (`reasons/repair.py`, `reasons/review.py`, `reasons/propose_update.py`) use the same `{{ ... }}` convention; confirming the pattern reveals whether it's an invariant or an ad-hoc habit.

# The `{{ ... }}` convention is an invariant — and it's mechanically enforced

**Verdict:** All three modules use the identical convention, and the evidence shows it's a *structural invariant of `str.format()`*, not an ad-hoc habit. It's the strongest kind of invariant: any deviation crashes the pipeline at runtime, so it cannot drift silently.

## The rule, precisely stated

Every prompt in these files is a module-level string template with exactly two kinds of braces:

- `{name}` — a placeholder, always supplied as a named kwarg at a `.format()` call site
- `{{` / `}}` — `str.format()`'s escape for a *literal* brace, used exclusively inside the JSON response-format examples shown to the model

Inventory of all seven prompt constants in the observed content (line numbers counted from the returned content, which starts at line 0 — treat as ±1):

| Prompt | Defined at | Formatted by | Placeholders | `{{ }}` sites |
|---|---|---|---|---|
| `EXTRACT_PROMPT` | `reasons/repair.py:19` | `extract_smuggled_claim()` | `belief_context`, `review_comment` | none |
| `MATCH_PROMPT` | `reasons/repair.py:41` | `find_matching_premises()` | `smuggled_claim`, `candidates` | ≈63, ≈65 |
| `TRIAGE_PROMPT` | `reasons/repair.py:67` | `triage_belief()` | `belief_context`, `review_comment`, `depth`, `flagged_ancestors` | ≈105 |
| `SOFTEN_PROMPT` | `reasons/repair.py:107` | `soften_belief()` | `belief_text`, `antecedents` | ≈124 |
| `REVIEW_PROMPT` | `reasons/review.py:15` | `review_beliefs()` | `beliefs` | ≈38–48 |
| `CLASSIFY_DEFEAT_REASON_PROMPT` | `reasons/review.py:95` | `classify_defeat_reason()` | `defeater_text`, `defeated_text` | none |
| `PROPOSE_UPDATE_PROMPT` | `reasons/propose_update.py:30` | `propose_updates()` | `beliefs` | ≈66–74 |

For example, `TRIAGE_PROMPT` ends with (≈line 105):

```
Respond with ONLY a JSON object:
{{"pattern": "search_and_link" | "soften" | "abandon" | "research", "rationale": "brief explanation"}}
```

…and `triage_belief()` consumes it:

```python
prompt = TRIAGE_PROMPT.format(
    belief_context=belief_context,
    review_comment=review_comment,
    depth=depth,
    flagged_ancestors=flagged_ancestors,
)
response = invoke_model(prompt, model=model, timeout=timeout)
```

`.format()` collapses `{{` → `{` before `invoke_model` runs, so **the LLM never sees doubled braces**. The doubling exists only at source level.

## Why it can't be a habit

**1. The distribution is exactly what a mechanical rule predicts.** `str.format()` parses everything from `{` to the next `}`, `!`, or `:` as a field name. If `TRIAGE_PROMPT` used single braces, `triage_belief` would raise `KeyError` with the JSON body as the key. So doubling is *required* wherever a literal brace must survive interpolation — and it appears exactly there. Conversely, the two prompts that request plain text and embed no literal braces — `EXTRACT_PROMPT` ("Smuggled claim:" free text) and `CLASSIFY_DEFEAT_REASON_PROMPT` (a bare failure-mode string) — use no doubling at all. An ad-hoc habit would leak: unnecessary doubling somewhere, or a forgotten escape somewhere. Neither exists in the observed content. Every single `{` in the seven templates is a real placeholder with a matching kwarg at its call site.

**2. Violations fail loudly.** A missing escape isn't a style lint — it's a runtime `KeyError` on the exact code path that formats the prompt. Because prompts are module-level constants, the failure is latent until that path executes, but it *will* fail when it does. On live pipeline paths (review → repair), the convention self-enforces.

**3. Presentation varies; mechanics don't.** `MATCH_PROMPT`/`TRIAGE_PROMPT`/`SOFTEN_PROMPT` use inline one-line JSON examples; `REVIEW_PROMPT` and `PROPOSE_UPDATE_PROMPT` wrap theirs in fenced ` ```json ` blocks with pretty-printed objects. Different look, identical escaping — a sign the escaping is rule-driven while the cosmetics are ad-hoc. Note the contrast with non-template braces in the same files: `VALID_PATTERNS = {...}` (repair.py ≈126) and `FAILURE_MODES`/`BASES` (propose_update.py lines 15–28) are ordinary set literals with single braces — they're never `.format()`ed. Likewise, `format_belief_for_review` / `format_belief_for_update` (which *fill* the placeholders) are built from f-strings, which interpolate immediately and need no doubling.

## Data-quality caveat: the grep results in the observations are wrong

Two searches contradict the file contents returned in the same observation set:

- `double_brace_usages_all_python` (pattern `\{\{`) reports **0 matches** — yet the returned contents visibly contain `{{` in five prompts (repair.py ≈63/65/105/124; review.py ≈38; propose_update.py ≈66).
- `placeholder_substitution_callsites` (pattern `(re\.sub|format_map)\(|\.replace\(`) reports **0 matches** — yet `format_proposal_markdown` in propose_update.py contains `.replace('"', '\\"')`, and every module is full of `.format(` calls.

These zero counts are tooling artifacts (most likely the patterns were passed literally with backslashes, or the search ran against a stale tree). Do **not** read them as "the convention doesn't exist" — the file reads are authoritative. If you re-run searches, validate the tool against a known occurrence first.

## Scope limits of this confirmation

- **`reasons/repair.py` was truncated at line 400 of 618.** The four visible prompts follow the convention, but the `research`-pattern implementation (the 4th triage branch) lives in the unreturned tail and may contain additional prompt constants.
- **The derivation pass isn't in the observation set.** `REVIEW_PROMPT` says beliefs were "derived from their antecedents by an earlier LLM pass" — that module (presumably where you first spotted `{{ ... }}`) wasn't read, so "repo-wide invariant" is confirmed only for these three files, plus the brace-free `reasons/llm.py` (fully read; it's the invocation layer with no templates) and the 3-line `reasons_lib/llm.py` re-export shim.
- **No tests were observed**, so nothing enforces the convention beyond runtime crashes.

One closing nuance: the escaped JSON examples are advisory for the model, not parsed by this codebase. Every parser (`parse_match_response`, `parse_triage_response`, `parse_soften_response`, `parse_review_response`, `parse_update_proposals`) scans the response with `json.JSONDecoder.raw_decode` from each `{`/`[` position, tolerating surrounding prose. The `{{ }}` examples shape model output; the pipeline doesn't depend on exact-match responses.

## Topics to Explore

- [file] `reasons/repair.py` — Only lines 1–400 of 618 were observed; the `research`-pattern implementation (and any additional prompt constants) lives in the unreturned tail — verify it follows the same `{{ }}` escaping before calling the invariant complete for this file.
- [general] `derive-pass-prompts` — `REVIEW_PROMPT` references an "earlier LLM pass" that derives beliefs; that module (likely where the `{{ }}` convention was first noticed) isn't in these observations — confirming it there upgrades the claim from "three-file pattern" to a repo-wide invariant.
- [function] `reasons/review.py:format_belief_for_review` — Shared by review and repair (repair.py imports it); built from f-strings that interpolate immediately, providing the contrast case that isolates *why* stored templates need doubling.
- [diff] `reasons/repair.py` — Blame/log the prompt constants to see whether `{{ }}` escapes date to the first commit or were patched in after a `KeyError` — distinguishes a designed invariant from learned behavior.
- [general] `prompt-format-regression-tests` — Whether any test calls `.format()` on each `*_PROMPT` with dummy kwargs; a parametrized smoke test would turn this runtime-only invariant into a cheap, enforced check.

## Beliefs

- `double-braces-are-format-escapes` — The `{{`/`}}` sequences in `MATCH_PROMPT`, `TRIAGE_PROMPT`, `SOFTEN_PROMPT`, `REVIEW_PROMPT`, and `PROPOSE_UPDATE_PROMPT` are `str.format()` literal-brace escapes; `.format()` collapses them to single braces before `invoke_model` is called, so the LLM never sees doubled braces.
- `json-examples-require-double-braces` — Replacing `{{`/`}}` with single braces in any of the five JSON-bearing prompts makes its `.format()` call site (e.g., `triage_belief` formatting `TRIAGE_PROMPT`) raise `KeyError`, because `str.format()` parses the JSON body as a field name.
- `json-free-prompts-omit-double-braces` — `EXTRACT_PROMPT` (repair.py) and `CLASSIFY_DEFEAT_REASON_PROMPT` (review.py) contain no `{{` because they request plain-text responses and embed no literal braces; brace doubling appears exactly where `.format()` requires it and nowhere else.
- `prompt-placeholders-match-format-kwargs` — In all seven observed prompt templates, every single-brace placeholder corresponds to a named keyword argument at the template's `.format()` call site, with no orphan fields or unused kwargs.
- `missing-escape-fails-at-call-time` — Prompt templates are module-level constants, so an omitted brace escape does not fail at import; it surfaces as `KeyError` only when the owning code path (e.g., `review_beliefs` building a batch prompt) executes.
