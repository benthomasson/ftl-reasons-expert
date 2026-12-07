---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Pin down the intended contract: should `natural=True` suppress only belief IDs (current behaviour) or all bracketed citations (belief IDs *and* FTS filenames)? The answer determines whether the FTS/merge legs are correct as-is or need patching.

## Verdict

The code as written consistently signals **Option A: `natural=True` suppresses belief IDs and belief-network metadata, not filenames from the FTS/source legs.** So the FTS leg and merge leg are *correct as-is* under that contract — but the contract is under-documented, and that is the real hazard. If the product intent is Option B ("no bracketed citations anywhere"), the FTS and merge legs need patching.

## Evidence for Option A (belief IDs only)

**1. The rule constant is scoped to belief IDs.**
`reasons/ask.py:18-19`:
```python
_CITE_RULE = "- Cite belief IDs in [brackets] when referencing specific beliefs."
_CITE_RULE_NATURAL = "- Do not cite belief IDs. Answer in plain natural language."
```
The natural rule says "Do not cite **belief IDs**" — a narrow, TMS-specific prohibition. It does not say "do not cite anything."

**2. The `ask` docstring scopes `natural` to belief-network artifacts.**
`reasons/ask.py:392-393`:
> `natural: strip belief IDs, status markers, and justification metadata from context, presenting beliefs as plain natural language.`

Every item enumerated is a belief-network concept. Nothing about source documents or filenames.

**3. `_strip_belief_metadata` only knows the belief markdown shapes.**
`reasons/ask.py:184-223` strips `### <id>`, `**Status:**`, `**Source:**`, `**Justification:**`, `- **<id>** (IN|OUT):`, `---`. It is not written against the source-chunk format produced by `_search_source_chunks` (`### [1] filename > section`). Its own docstring says "Converts structured **belief** format to plain natural language paragraphs."

**4. Source documents are appended *after* the natural strip, so they are never stripped.**
- Simple path, `reasons/ask.py:439-448`: `beliefs_context` is stripped first, then `## Source Documents` with `[i] filename` headers is concatenated on.
- Non-simple path, `reasons/ask.py:464-469`: `_full_context()` returns `beliefs_context + sources_suffix`, where `sources_suffix` is never run through `_strip_belief_metadata`.

So even in the non-dual path, `natural=True` explicitly leaves `[i] filename` markers in the context. That is a deliberate-looking omission.

**5. The FTS and merge prompts encode their own citation contracts, independent of `natural`.**
- `FTS_RAG_PROMPT`: *"Cite your sources by referencing the document filename in [brackets]."* and *"Cite sources using [filename] notation"*.
- `MERGE_PROMPT`: *"Preserve all citations (belief IDs in [brackets] from Answer A, [filenames] from Answer B)"*.

Neither `_fts_rag_answer` (`reasons/ask.py:320-333`) nor `_merge_answers` (`reasons/ask.py:335-341`) accepts a `natural` parameter. This reads as intentional: `natural` is a TMS-leg concern, not an FTS-leg concern.

**6. The existing test only asserts belief-metadata stripping.**
`tests/test_ask.py:392-426`, `test_natural_applied_to_tool_results` asserts `**Status:**` and `**Source:**` do not leak into the second-round prompt. It says nothing about `[filename]`. `test_natural_mode_no_cite` only asserts the TMS prompt lacks "Cite belief IDs" and contains "plain natural language".

## How the dual path actually behaves today

`reasons/ask.py:412-422`:
```python
answer_tms = ask(question, ..., natural=natural, mcp_servers=mcp_servers)
answer_fts  = _fts_rag_answer(question, sources_db, model=model, timeout=timeout)
...
return _merge_answers(question, answer_tms, answer_fts, ...)
```

With `natural=True --dual`:
- **TMS leg** receives `natural=True` → no belief IDs in `answer_tms`.
- **FTS leg** never sees `natural` → `answer_fts` contains `[filename]` citations.
- **Merge** never sees `natural` → preserves `[filename]` from B and any belief IDs it thinks it sees in A (there are none).

The resulting merged answer therefore contains **filenames but not belief IDs**. That is exactly what Option A predicts, and it is what the code delivers today. So under Option A, **no patch is required in the FTS/merge legs** — the only defect is that this asymmetry is not documented anywhere the user would see it (`reasons/cli.py:3817` adds `--natural` without scoping language; the SKILL.md doc does not mention it).

## What would need patching if Option B is intended

If the contract is "no bracketed citations anywhere," then the following are broken today:

1. **`_fts_rag_answer` ignores `natural`.** The FTS prompt hard-instructs `[filename]` citations. Needs a `natural` parameter and a natural variant of `FTS_RAG_PROMPT` that drops the "Cite your sources…" / "Cite sources using [filename] notation" clauses.
2. **`_merge_answers` ignores `natural`.** `MERGE_PROMPT`'s "Preserve all citations…" clause must be replaced with a natural variant.
3. **The dual branch (`reasons/ask.py:412-422`) never forwards `natural`** into either FTS or merge.
4. **Source chunks appended to the non-dual context (simple and non-simple) still contain `[i] filename > section` headers** and `[i]` inline nodes. `_strip_belief_metadata` does not touch them.
5. **The fallback when the LLM fails/times out returns `beliefs_context` raw** (`_beliefs_or_no_match(beliefs_context)`, `_beliefs_or_no_match(ctx)`), which under Option B would still expose `[i] filename` from the source suffix.
6. **No tests assert filename suppression** — `test_natural_applied_to_tool_results` only checks belief fields.

## Recommendation to pin the contract

Adopt **Option A** as the documented contract, because it is what every code artifact already encodes; changing it is a larger blast radius. Specifically:

- Update the `natural` docstring (`reasons/ask.py:392-393`) and the CLI help text at `reasons/cli.py:3817` to state explicitly: *"Strips belief IDs and belief-network metadata. Source-document `[filename]` citations are preserved, even in `--dual` mode."*
- Optionally add a test that asserts `--dual --natural` still contains `[filename]` from the FTS leg, locking the behaviour in.
- If the product decision is actually Option B, treat the six items above as the work package; do not silently change `_CITE_RULE_NATURAL` alone — the FTS/merge legs would still violate it.

The honest answer to the posed question is: **nothing in the code currently expresses a "no citations anywhere" contract, so the FTS/merge legs are correct under the only contract the code actually defines.** The risk is purely that the CLI/UX never states that contract, so `--natural --dual` looks inconsistent to a user.

## Topics to Explore

- [file] `reasons/ask.py` — Trace both `simple=True` and `simple=False` source-document append points to confirm sources are never run through `_strip_belief_metadata`.
- [function] `reasons/cli.py:cmd_ask` — Confirm the `--natural` help text and whether `--dual`/`--full-sources` combinations are validated or warned about at the CLI layer.
- [general] `dual-mode-citation-contract` — Decide at the product level whether merged answers are allowed to mix `[id]` and `[filename]` shapes; check what downstream consumers of `ask` output expect.
- [file] `tests/test_ask.py` — Note gaps: no test asserts the citation shape of a `dual=True, natural=True` answer, so the current asymmetry is unprotected against regression.
- [function] `reasons/ask.py:_fts_rag_answer` — The natural-parameter surface area to change first if Option B is chosen.

## Beliefs

- `natural-mode-suppresses-belief-ids-not-filenames` — Under current code, `natural=True` only swaps in `_CITE_RULE_NATURAL` ("Do not cite belief IDs") and runs `_strip_belief_metadata` on belief context; `[filename]` citations from the FTS leg are never removed.
- `dual-tms-leg-receives-natural-flag` — The `dual` branch at `reasons/ask.py:412-422` forwards `natural` only to the recursive `ask(...)` TMS call, never to `_fts_rag_answer` or `_merge_answers`.
- `_fts_rag_answer-omits-natural-parameter` — `_fts_rag_answer(question, sources_db, model, timeout)` has no `natural` parameter, and `FTS_RAG_PROMPT` unconditionally instructs the model to cite `[filename]`.
- `_merge_answers-omits-natural-parameter` — `_merge_answers(question, answer_tms, answer_fts, model, timeout)` has no `natural` parameter, and `MERGE_PROMPT` unconditionally instructs preservation of belief IDs and filenames.
- `source-documents-bypass-natural-stripping` — In both `simple` and non-simple paths, `_search_source_chunks` output is appended after `_strip_belief_metadata` runs on `beliefs_context`, so `[i] filename > section` headers persist even when `natural=True`.
