---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: How `natural=True` is threaded through the TMS sub-call, FTS sub-call, and merge in the dual path

# How `natural=True` Threads Through the Dual Path

## Overview

The dual path lives entirely inside the `ask()` function at `reasons/ask.py:384`. `natural` and `dual` are orthogonal flags on that signature:

```python
def ask(..., model="claude", simple=False, sources_db=None,
        natural=False, dual=False, ...):
```

When both `dual=True` and `sources_db` are present, `ask()` does three things (`reasons/ask.py:406–427`):
1. recursively calls itself for TMS,
2. calls `_fts_rag_answer(...)` for FTS,
3. calls `_merge_answers(...)` to combine.

The way `natural` flows into each of these three steps is **not symmetric** — it is passed verbatim into the TMS sub-call, but it is *dropped* on the FTS and merge legs.

---

## 1. TMS sub-call — `natural` is fully threaded

The dual path starts the TMS sub-call as a recursive `ask(...)` with the same `natural` value (`reasons/ask.py:408–409`):

```python
answer_tms = ask(question, db_path=..., model=model,
                 simple=simple, natural=natural)   # line 409
```

Because `dual` is *not* re-passed (it defaults to `False`), this second `ask()` invocation follows the ordinary single-path (TMS-only) code and inherits **all** four places where `natural` is consumed:

| What it does | Line |
|---|---|
| Strip belief IDs/status/justification metadata from retrieved `beliefs_context` before prompting (`simple` path only) | `reasons/ask.py:439` |
| Same stripping for the tool-loop path | `reasons/ask.py:464` |
| Swap `_CITE_RULE` → `_CITE_RULE_NATURAL` inside `build_simple_prompt` / `build_ask_prompt` / `build_final_prompt` | `reasons/ask.py:107, 150, 172` (via calls at `450, 496, 498, 552`) |
| Strip TMS metadata from each tool-loop result before it is appended to history | `reasons/ask.py:525` |
| (Final answer strip) `if natural:` block | `reasons/ask.py:532` |

So the TMS answer returned to the dual path has **no belief IDs and no justification metadata** whenever `natural=True`, and its prompt rule explicitly instructs the model *"Do not cite belief IDs. Answer in plain natural language."* (`reasons/ask.py:19`).

## 2. FTS sub-call — `natural` is **not** passed

The FTS leg is called as (`reasons/ask.py:411–412`):

```python
print("Dual path: running FTS RAG...", file=sys.stderr)
answer_fts = _fts_rag_answer(question, sources_db, model=model)
```

Note that `natural` is absent. `_fts_rag_answer` is defined at `reasons/ask.py:~323`:

```python
def _fts_rag_answer(question, sources_db, model="claude", timeout=300):
    ...
    prompt = FTS_RAG_PROMPT.format(context=context, question=question)
    return invoke_model(prompt, model=model, timeout=timeout).strip()
```

Its prompt (`FTS_RAG_PROMPT`) unconditionally tells the model to *"Cite your sources by referencing the document filename in [brackets]."* There is no `_CITE_RULE_NATURAL`-equivalent here, and there is no `_strip_belief_metadata` on the returned answer.

That is arguably intentional: `natural=True` is documented as stripping *"belief IDs, status markers, and justification metadata"* (`reasons/ask.py:392–393`), and the natural cite rule only forbids *belief IDs* (`reasons/ask.py:19`). FTS filenames are a different citation species, so they survive natural mode. But the net effect is that **the FTS leg of a dual+natural query still emits `[filename]` citations**.

## 3. Merge — `natural` is **not** passed, and the merge prompt says to preserve citations

The merge call is (`reasons/ask.py:425–427`):

```python
print("Dual path: merging answers...", file=sys.stderr)
return _merge_answers(question, answer_tms, answer_fts, model=model, ...)
```

`_merge_answers` (`reasons/ask.py:331`) also has no `natural` parameter:

```python
def _merge_answers(question, answer_tms, answer_fts, model="claude", timeout=300):
    prompt = MERGE_PROMPT.format(question=question,
                                 answer_tms=answer_tms, answer_fts=answer_fts)
    return invoke_model(prompt, model=model, timeout=timeout).strip()
```

The merge prompt (`MERGE_PROMPT`, `reasons/ask.py:~289–327`) explicitly instructs:

> *"Preserve all citations (belief IDs in [brackets] from Answer A, [filenames] from Answer B)"*

In a dual+natural query this is effectively a **no-op for Answer A** — the TMS leg already produced a belief-ID-free answer — so the merged output ends up honouring natural mode *by construction of its input*, not by any `natural` flag in the merge step. Answer-B filenames are still preserved, which matches the scoping of natural mode to belief IDs.

## 4. Empty-answer shortcuts

The two short-circuits in the dual path bypass the merge entirely:

- `reasons/ask.py:418` — `"Dual path: TMS empty, using FTS answer directly."` → returns the FTS answer (filenames present, no `natural` post-processing).
- `reasons/ask.py:421` — `"Dual path: FTS empty, using TMS answer directly."` → returns the TMS answer (already stripped of IDs by the recursive `ask`).

So if `natural=True` and the TMS side is empty, the caller receives an answer that has never been subject to any natural-mode scrubbing — it is purely FTS output with `[filename]` citations.

---

## Summary of the thread-through

| Stage | Receives `natural`? | Effect |
|---|---|---|
| TMS sub-call (`ask(..., natural=natural)`, `ask.py:409`) | **Yes** | Full natural pipeline: strip belief context, strip tool history, swap cite rule, strip final answer |
| FTS sub-call (`_fts_rag_answer`, `ask.py:412`) | **No** (signature has no such param) | FTS filenames always kept |
| Merge (`_merge_answers`, `ask.py:426`) | **No** (signature has no such param) | Relies on pre-stripped TMS input; `MERGE_PROMPT` still tells model to preserve citations |
| TMS-empty branch (`ask.py:418`) | N/A (returns FTS answer verbatim) | No natural scrubbing on returned FTS answer |
| FTS-empty branch (`ask.py:421`) | N/A (returns TMS answer verbatim) | TMS answer already natural |

The important gap to note: **`natural` is effectively a "no-belief-IDs" flag, not a "no-citations" flag**, and the dual path honours that by only threading `natural` into the TMS leg. If you ever want dual mode to suppress *all* bracketed citations, `_fts_rag_answer` and `_merge_answers` will need a `natural` parameter that is currently absent (confirmed by the absence of any `natural` match in those functions in the codebase search).

---

## Topics to Explore

- [function] `reasons/ask.py:_fts_rag_answer` — Inspect `FTS_RAG_PROMPT` and the function body to confirm filename citations are unconditional, and consider whether `natural` should be plumbed in.
- [function] `reasons/ask.py:_merge_answers` — Review `MERGE_PROMPT`'s "Preserve all citations" instruction and decide whether a `natural=True` branch is needed to suppress belief IDs (and/or filenames) coming out of the merge.
- [file] `reasons/ask.py` — Read the full `ask()` body (lines ~430–566) to see all `natural` consumption sites (`build_ask_prompt`, `_strip_belief_metadata` on tool history at 525, final-answer strip at 532).
- [file] `tests/test_ask.py` — Existing dual-path tests are at lines 801–817 and cover only `simple=True, dual=True`; note that **there is no test for `dual=True` + `natural=True`**, which is the coverage gap for this exact question.
- [general] `natural-mode-semantics` — Pin down the intended contract: should `natural=True` suppress only belief IDs (current behaviour) or all bracketed citations (belief IDs *and* FTS filenames)? The answer determines whether the FTS/merge legs are correct as-is or need patching.

## Beliefs

- `dual-tms-subcall-propagates-natural` — The dual path's TMS sub-call is a recursive `ask(...)` invocation at `reasons/ask.py:408–409` that explicitly passes `natural=natural`, so the TMS answer receives the same belief-ID stripping as the single-path TMS call.
- `dual-fts-subcall-ignores-natural` — `_fts_rag_answer(question, sources_db, model, timeout)` at `reasons/ask.py:~323` has no `natural` parameter and is called at `reasons/ask.py:412` without one, so FTS answers in dual mode always contain `[filename]` citations.
- `merge-answers-signature-has-no-natural` — `_merge_answers(question, answer_tms, answer_fts, model="claude", timeout=300)` at `reasons/ask.py:331` has no `natural` parameter, so the merge prompt is unconditioned on natural mode and relies on the TMS leg having already stripped belief IDs.
- `natural-production-is-tms-only` — In the `--natural --dual` combination, the only actual scrubbing is that performed inside the recursive TMS `ask()` call (`reasons/ask.py:439, 464, 525, 532`), plus the swapped `_CITE_RULE_NATURAL` in the prompt builders at `ask.py:107, 150, 172`.
- `merge-prompt-preserves-citations` — `MERGE_PROMPT` at `reasons/ask.py:~289–327` instructs the merge LLM to "Preserve all citations (belief IDs in [brackets] from Answer A, [filenames] from Answer B)", which in natural mode effectively means only Answer B's filenames survive, since Answer A contains no belief IDs.
