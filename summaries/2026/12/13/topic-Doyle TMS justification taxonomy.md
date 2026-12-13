---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: The observations do not define GF precisely; consult the original paper for the exact SUM/GF validity rules.

## Explanation

The statement is accurate: **the codebase does not define SUM or GF precisely anywhere.** What the observations show is a *passing reference* to Doyle's SUM/GF terminology plus a *different, adjacent implementation* that readers might mistakenly conflate with SUM/GF.

### What the searches actually found

1. **`GF` appears exactly once in Python**, and it's not implementation code — it's a comment in `tests/test_summarize.py:3`:
   > "Doyle's SUM/GF justifications let you abstract away internal details."
   
   That is the *only* mention of the term "GF" in the entire Python source. There is no `class GF`, no `def validate_gf`, no enum, no rule table.

2. **`SUM` grep results are misleading.** Of the 3 hits in `search_SUM_in_python`:
   - `reasons/api.py:889` and `:890` are **SQL aggregate functions** (`SUM(CASE WHEN truth_value = 'IN' THEN 1 ELSE 0 END) AS in_count`), i.e. row-counting in a query. They are unrelated to Doyle's SUM (Support-List Update Mechanism).
   - The third hit is again the same test comment.
   
   So `SUM` in this codebase is used only as (a) a SQL keyword and (b) a word in a comment. It is **never** used as a named concept in the reasoning engine.

3. **`search_GF_SUM_in_docs` returned zero matches.** There is no `docs/` documentation, ADR, or README defining either term. There is nothing to defer to internally.

4. **The `validity`-term search is dominated by unrelated uses of "valid"** — `valid_ids` (a filter set in `reasons/contradictions.py:70–100`), `validate_proposals` (a proposal sanity check in `reasons/derive.py:622`), `_HAS_LANGFUSE`, etc. The one meaning-bearing line is `reasons/__init__.py:30`:
   > "A node is IN if ANY of its justifications is valid."
   
   That's the *semantics* of truth-value propagation, but it does not specify what makes a justification "valid" in Doyle's SUM/GF sense (i.e. the conditions under which an OUT antecedent in a support list triggers retraction vs. an outlist exception suppressing a justification).

### What the code actually implements instead

`reasons/derive.py` (the file returned by `read_derive_module`) reveals the actual model in use, and it is **not** labelled SUM/GF:

- **Justifications** carry `antecedents` and `outlist` fields (see the `_build_derived_section` helper around lines 400–440 of the returned content, which prints `- Antecedents:` and `- Unless:`).
- The derive prompt (`DERIVE_PROMPT`) tells the LLM to classify each derivation as **`ALL`** or **`ANY`**:
  - `ALL` — conclusion requires every antecedent (any single retraction kills it).
  - `ANY` — conclusion survives as long as one antecedent holds.
- **`GATE`** proposals are the outlist-gated variant: a positive claim holds *unless* a negative claim is IN.
- `parse_proposals` (in the same file) supports both the new `### DERIVE <id>` / `### GATE <id>` format and an older `` ### DERIVE: `id` `` format, with `- Mode: ALL|ANY` and `- Unless:` fields.

This `ALL`/`ANY` + `outlist` model *resembles* the intent of Doyle's support-list justifications, but the **precise validity conditions** — which combination of IN/OUT antecedents and outlist nodes makes a justification valid vs. invalid, and how that cascades to the node's truth value — are **not written down anywhere** in the observations. The nearest thing to a rule is the single line in `reasons/__init__.py:30` ("IN if ANY justification is valid"), which is a policy, not a full definition.

### Why the observation says "consult the original paper"

Because:
- The term **SUM/GF** originates with Jon Doyle's truth-maintenance work (notably *A Truth Maintenance System*, 1979). The one code comment in `tests/test_summarize.py` explicitly credits "Doyle's SUM/GF justifications," establishing the intended lineage.
- The codebase adopts an ALL/ANY/outlist model that is *motivated by* that lineage but does not encode the actual SUM (Support-List Update Mechanism) or GF (Good-Formula / conditionalization) validity rules. So anyone trying to reason about correctness from `reasons/derive.py` alone will be guessing.

### What is missing from the observations

If you need the exact rules, the observations are insufficient:

- No `docs/` entries, no docstrings, no comments defining SUM or GF.
- No test exercises a "GF validity" or "SUM update" scenario — the only test hit is a comment.
- `reasons/api.py`, `reasons/__init__.py`, and `reasons/derive.py` together implement *propagation* (`IN if ANY valid justification`, `ALL` vs `ANY`, `unless`/outlist) but never *specify* the validity predicate.
- The derive prompt's ALL/ANY semantics are LLM-instructions, not machine-enforced SUM rules.

**Bottom line:** Treat `tests/test_summarize.py:3` as a pointer to external literature, not documentation of the implemented system. The implemented system in `reasons/derive.py` should be described as "justification graphs with ALL/ANY modes and outlist (`GATE`) exceptions modeled on Doyle's SUM/GF, but with no in-repo definition of the underlying validity rules."

## Topics to Explore

- [file] `tests/test_summarize.py` — The sole Python reference to Doyle's SUM/GF; read the surrounding test to see what behavior it is actually asserting and whether it validates any SUM/GF-specific rule.
- [function] `reasons/derive.py:parse_proposals` — Defines the accepted proposal grammar (`Mode: ALL|ANY`, `Unless:`) and thus the closest thing in-repo to a validity rule for proposed justifications.
- [file] `reasons/__init__.py` — Contains the only operational statement of validity semantics ("A node is IN if ANY of its justifications is valid" at line 30); trace how that predicate is threaded through the network.
- [general] `doyle-sum-gf-rules` — The external paper (Doyle, *A Truth Maintenance System*) is the authoritative definition; compare its SUM/GF rules against `reasons/derive.py` ALL/ANY + outlist handling.
- [file] `reasons/derive.py` — Read the `DERIVE_PROMPT` string fully to see how the system instructs the LLM to map ALL/ANY and outlist to retraction semantics, since this is where the "validity" behavior is actually specified (in natural language).

## Beliefs

- `gf-appears-only-in-test-comment` — The token `GF` occurs exactly once in Python, at `tests/test_summarize.py:3`, and nowhere in implementation code or docs.
- `sum-grep-hits-are-sql-not-doyle` — The `SUM` matches in `reasons/api.py:889-890` are SQL aggregate functions counting truth values, not the SUM update mechanism from Doyle.
- `docs-contain-no-sum-gf-definition` — The docs search for `\bGF\b|\bSUM\b|validity` returned zero matches; the rules are not written down in-repo.
- `derive-implements-all-any-and-outlist` — `reasons/derive.py` implements ALL/ANY modes and outlist-gated (`GATE`) justifications, which are the concrete in-code analogue of SUM/GF.
- `truth-value-policy-is-any-justification-valid` — `reasons/__init__.py:30` states a node is IN if any of its justifications is valid, but does not define the validity predicate itself.
