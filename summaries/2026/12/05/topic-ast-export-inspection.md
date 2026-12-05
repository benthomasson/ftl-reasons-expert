---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Static inspection is safer than regex for collecting top-level definitions, imports, and assigned names.

# Static Inspection vs. Regex for Structural Extraction

## What the observations show

The observations are striking for what they *don't* find:

- `find_ast_usage` → **0 matches** for `\bast\b|ast\.` — the `ast` module is not used anywhere in the codebase.
- `find_symbol_collect_definitions` → **0 definitions** — there is no `collect_definitions` helper (or any similarly named structural collector).
- `find_top_level_collection_terms` → **0 matches** for anything resembling "collect top-level defs/imports/assignments" (the 6 hits are just `from collections import ...`).
- `find_regex_usage_for_python_structure` → **43 matches**, but every one targets a *text format*, not Python source (more on this below).

So the honest reading is: the repository has **no established recipe for collecting top-level definitions, imports, or assigned names at all**. The claim "static inspection is safer than regex" is therefore prescriptive guidance rather than a description of an existing implementation. But the codebase does contain strong evidence for *why* regex would be the wrong tool here, and why `ast` is the right one.

## Why regex would be fragile against this codebase

The 43 `re.*` matches are all boundary-appropriate — that's the pattern to preserve:

| Location | What regex is doing | Why it's fine |
|---|---|---|
| `reasons/ask.py:209` | Match `- **X** (IN\|OUT):` belief headers | Line-oriented markdown |
| `reasons/import_beliefs.py:75,141` | Match `### id [IN\|OUT\|STALE]` headings | Line-oriented markdown |
| `reasons/check_stale.py:257` | Match `@@ -a,b +c,d @@` hunk headers | Unified diff is regex-friendly by spec |
| `reasons/check_stale.py:298` | Match GitHub blob URLs | Fixed URL shape |
| `reasons/build_wiki.py:49` | Slugify labels | Pure text transform |
| `reasons/api.py:3013`, `pg.py:946`, `ask.py:226` | `re.findall(r'\w+', query)` on natural-language queries | Free-form input, no grammar |

None of these parse **Python source structure** — they parse diffs, markdown, URLs, or query strings. That's the correct use of regex.

Now consider what a regex-based `collect_definitions` would have to survive in this very repo. `reasons/repair.py` is a perfect stress test:

1. **Top-level constants span huge multi-line string literals** — `EXTRACT_PROMPT`, `MATCH_PROMPT`, `TRIAGE_PROMPT`, `SOFTEN_PROMPT` (visible in `reasons/repair.py` lines ~23–115). These strings contain lines that start at column 0 and look like structure to a naive regex: `Smuggled claim:`, `Rules:`, `If no match:`, `Respond with ONLY a JSON object...`, and JSON-shaped content like `{"matched_ids": [...], "rationale": ...}`. A regex anchored with `^(\w+)\s*:` or `^(\w+)\s*=` will misfire *inside a string* — an AST walk never will, because the string is a single `Constant` node.

2. **Nested vs. top-level assignments look identical without scope** — `parse_match_response` (in `reasons/repair.py`) contains `matched = obj.get(...)` and `filtered = [mid for mid in matched if mid in valid_ids]`. Both are assigned names, both are indented, both *look* like module-level `VALID_PATTERNS = {...}` (which is at indent 0). A regex either uses `^NAME\s*=` (misses indented block bodies inside `if TYPE_CHECKING:` / `try/except ImportError:` that are still module scope) or `^\s*NAME\s*=` (grabs every local variable). `ast.Module.body` walking lets you make the decision explicitly.

3. **Private defs are undocumented** — `_compute_depth`, `_format_antecedents`, `_do_search_and_link` appear in `reasons/repair.py`. A collector must decide whether `_`-prefixed names count; regex has no signal to distinguish `_format_antecedents` from `parse_soften_response`.

4. **Annotated / tuple / chained assignments** — the repo doesn't currently show these, but `reasons/api.py:3095` shows `regex: bool = False` as a parameter, and the style is annotation-heavy. Regex must special-case `x: T = v`, `a, b = ...`, `a = b = ...`, augmented `+=`, and `if (x := ...)`. `ast` handles all with distinct node types.

5. **Even within regex usage, the codebase drifts** — `re.findall(r'\w+', query)` at `ask.py:226`, `pg.py:946`, `api.py:3013` vs. `re.findall(r'\w+(?:-\w+)*', query)` at `api.py:3278` perform the *same tokenization* differently. That's the exact failure mode of regex-based extraction: two slightly different patterns give two slightly different answers.

6. **The codebase already treats regex as fragile** — `_regex_search` at `reasons/api.py:3333-3338` wraps regex in `try/except` and raises `ValueError(f"Invalid regex pattern: {e}")`, and callers must go through `_warn_regex_experimental()` (`reasons/api.py:3134`, defined at `3347`). Regex is *already* labeled "experimental" in this repo. Extending it to Python structure analysis would inherit the same fragility.

7. **Structured data is already parsed with a real parser, not regex** — `parse_match_response`, `parse_triage_response`, and `parse_soften_response` in `reasons/repair.py` all use `json.JSONDecoder().raw_decode` looped over brace positions rather than `re.search(r'\{.*\}', ...)`. The `reasons/verify.py:97` line still uses `re.search(r"\{.*\}", response, re.DOTALL)` — a non-greedy/greedy mismatch waiting to happen. **The `repair.py` parsers are the AST-analog for their domain**: they decode the grammar instead of pattern-matching its surface. Top-level Python extraction should follow the same philosophy.

## The argument in one line

> When the target has a grammar (`json` for LLM output, `ast` for Python source), parse the grammar; reserve regex for grammars you don't own (diffs, markdown, URLs, free-text queries).

The codebase already understands this for JSON (via `raw_decode` in `reasons/repair.py`) and for diffs (via `re.finditer` in `reasons/check_stale.py:257`). The claim extends that same discipline to Python's own top-level structure.

## What's missing from the observations

To fully validate the claim, the observations would need:

- **A regex-based `collect_definitions`** to compare against — currently 0 implementations of either kind, so we can't show a concrete regex failure on this repo.
- **An `ast`-based `collect_definitions`** — 0 `ast` references, so no baseline either.
- **Golden-file or property tests** for whichever approach is ultimately adopted.

Without either implementation, the claim stands on the *design principle* illustrated by `repair.py`'s already-AST-like JSON parsing, and on the 43 regex matches all correctly confined to non-Python formats.

## Topics to Explore

- [file] `reasons/repair.py` — Case study: multi-line string prompts, private helpers, and `raw_decode`-based parsing show why regex would misfire on this file's layout.
- [function] `reasons/api.py:_regex_search` — The only Python-side regex that could plausibly be mistaken for structure work; contrast its `try/except` fragility with `ast.parse` semantics.
- [file] `reasons/import_beliefs.py` — Lines 75 and 141 show the *correct* boundary for regex: line-oriented markdown headings, not Python source.
- [general] `ast-based-top-level-collector` — No implementation exists today; explore whether to add an `ast.walk(module.body)` helper for defs/imports/assignments.
- [file] `reasons/check_stale.py` — Lines 257 and 298 demonstrate regex on formats with fixed textual specs, which is the right side of the regex/AST boundary.

## Beliefs

- `codebase-has-no-ast-imports` — No file in the repo imports or references `ast` (0 matches for `\bast\b|ast\.`).
- `collect-definitions-is-unimplemented` — `collect_definitions` resolves to 0 definitions across the codebase.
- `regex-usage-targets-text-formats-not-python-source` — All 43 `re.*` matches apply to diffs, markdown, JSON, URLs, or query tokens, never to Python source structure.
- `repair-parsers-use-json-raw-decode-not-regex` — `reasons/repair.py:parse_match_response`, `parse_triage_response`, and `parse_soften_response` locate JSON via `json.JSONDecoder().raw_decode` rather than `re.search`.
- `query-tokenization-regex-diverges-across-modules` — `re.findall(r'\w+', query)` (`ask.py:226`, `pg.py:946`, `api.py:3013`) and `re.findall(r'\w+(?:-\w+)*', query)` (`api.py:3278`) tokenize the same input differently, illustrating regex drift.
- `regex-search-is-gated-by-experimental-warning` — `_regex_search` (`api.py:3333`) is only reachable after `_warn_regex_experimental()` (`api.py:3133`), so the repo already treats regex as unstable.
