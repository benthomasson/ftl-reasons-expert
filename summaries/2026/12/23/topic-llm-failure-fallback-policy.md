---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Decide whether fallback should be caller-managed or report-function-managed; compare existing catch patterns in `reasons/ask.py` and `reasons/contradictions.py`.

# Fallback Ownership: Caller-Managed vs Report-Function-Managed

## TL;DR

The codebase has already made this decision twice, and both times it chose **report-function-managed fallback** (callee swallows the error and returns degraded content). But the two files implement that choice with *different granularity*, and `ask.py`'s dual path shows exactly where the pattern breaks down. My recommendation: keep fallback inside the report function for consistency, but (a) apply the catch uniformly — dual mode currently leaks exceptions, (b) match granularity to the failure shape, and (c) stop encoding degradation as sentinel strings that callers have to substring-match.

*(Line numbers below are 1-based approximations counted from the file contents; the grep tools returned zero matches for `except` despite it being plainly present in both files, so those greps can't be used for line references.)*

## Pattern 1: `ask.py` — whole-operation fallback to raw retrieval context

`ask()` (≈ line 397) wraps every `invoke_model` call in its primary paths with this identical block, repeated three times — simple path (≈ 464–471), tool-loop rounds (≈ 517–524), and the forced final synthesis (≈ 569–576):

```python
try:
    response = invoke_model(prompt, model=model, timeout=timeout)
except subprocess.TimeoutExpired:
    print(f"LLM timed out after {timeout}s", file=sys.stderr)
    return _beliefs_or_no_match(ctx)
except Exception as e:
    print(f"LLM error: {e}", file=sys.stderr)
    return _beliefs_or_no_match(ctx)
```

Properties of this pattern:

- **Never raises LLM errors.** The only deliberate raise in `ask` is `ValueError` for the invalid flag combination `dual` without `sources_db` (≈ 415–416).
- **The fallback content is the retrieval context itself.** `_beliefs_or_no_match()` (≈ 358–361) returns the raw belief/source context, or the `NO_BELIEFS_MSG` sentinel (≈ 355) if empty. The degraded output is still useful to a human.
- **Timeout is special-cased** before the generic `Exception` catch — correct ordering, since `subprocess.TimeoutExpired` is an `Exception` subclass, and it implies `invoke_model` shells out and lets `subprocess.TimeoutExpired` propagate.
- Two micro-variants worth noting: `_search_source_chunks` (≈ 268–271) catches `sqlite3.OperationalError/DatabaseError` and returns `""` **silently — no logging at all**, and MCP tool failures (≈ 554–557) are converted into an error *string* fed back into the LLM's tool history ("error as context").

## Pattern 2: `contradictions.py` — per-batch skip with partial results

`detect_contradictions` (≈ 122) and `detect_contradictions_semantic` (≈ 182) wrap one *unit of work* (a batch of beliefs) rather than the whole operation:

```python
try:
    response = invoke_model(prompt, model=model, timeout=timeout)
    results = parse_contradiction_response(response, valid_ids=valid_ids)
    all_results.extend(results)
    header_written = _flush_results(results, output_path, header_written)
except Exception as e:
    print(f"  WARN: batch {batch_num} failed: {e}", file=sys.stderr)
```

(in `detect_contradictions` ≈ 169–177; the cluster loop in the semantic variant ≈ 245–254). Properties:

- **Failures shrink the result; they don't replace it.** A failed batch is skipped and the loop continues.
- **No `TimeoutExpired` special case** — timeouts fold into the generic catch, so the "LLM timed out after Ns" message users see from `ask` never appears here.
- **Incremental durability**: `_flush_results` (≈ 113–119) runs only on success, so partial progress persists when `output_path` is set.
- **Ambiguity**: `[]` means both "no IN beliefs / no contradictions found" and "every batch failed." Callers cannot distinguish coverage from outage.
- Same unwrapped-dependency issue as `ask`'s dual path: `list_clusters` (≈ 222–225) sits outside the try, so a clustering failure escapes to the caller.

## Side-by-side

| Dimension | `ask.py` | `contradictions.py` |
|---|---|---|
| Granularity | Whole operation | Per batch / per cluster |
| On LLM failure | Return raw context or `NO_BELIEFS_MSG` | Skip unit, return partial list |
| Timeout handling | Dedicated `TimeoutExpired` branch | Folded into generic `except Exception` |
| Raises to caller? | No — except dual-path FTS/merge calls | No — except `list_clusters` |
| Persistence on failure | n/a | `_flush_results` only on success |
| Logging | stderr: "LLM timed out" / "LLM error" | stderr: "WARN: batch N failed" |

**Shared conventions:** both are callee-managed, both log diagnostics to stderr, both use broad `except Exception` as the backstop, and both deliver degradation as a normal return value. The rest of the repo reinforces this: `api.py:3626` documents "OR+BM25 ranking and AND fallback" (search degrades internally), and `check_stale.py:419` "Returns True on git errors to force fallback to content hashing" (error → sentinel return value).

## Where callee-managed breaks: the dual path

`ask(dual=True)` (≈ 418–439) is the case study for why this decision matters:

1. **Inconsistent exception contract.** `_fts_rag_answer` (≈ 336) and `_merge_answers` (≈ 345) call `invoke_model` with *no* try/except. So in dual mode, an FTS or merge timeout propagates out of `ask` — the same function is callee-managed on its simple/tool paths and de-facto caller-managed on dual. Callers must handle both exceptions *and* degraded strings.

2. **Sentinel-string sniffing.** Because the callee hides degradation inside prose, the dual path detects "empty" answers by string matching (≈ 426–428):

```python
tms_empty = (answer_tms.strip() == NO_BELIEFS_MSG
             or "don't have enough beliefs" in answer_tms.lower())
fts_empty = (answer_fts.strip().startswith("No relevant documents"))
```

This only works while models obey the prompt-instructed refusal phrase exactly — a fragile contract that exists *because* fallback is callee-managed but not signposted.

## Decision framework and recommendation

Choose **caller-managed** when the report function is a library primitive composed into pipelines (like dual mode), when the caller can build a better fallback, or when failures must be distinguishable (retry/alert/report). Choose **report-function-managed** when output goes straight to a human (both files print progress to stderr — they're CLI-facing), when the callee uniquely holds the fallback content (raw retrieval context, partial batches), and when UX consistency matters more than composability.

**Recommendation for a report function here: report-function-managed**, matching precedent, with three amendments:

1. **Match granularity to failure shape.** Multi-unit work → per-unit skip (contradictions style); single synthesis → whole-operation degrade (ask style).
2. **Standardize the catch shape** on `ask`'s version — dedicated `subprocess.TimeoutExpired` branch, then `except Exception` — and apply it to *every* `invoke_model` call site, including `_fts_rag_answer` and `_merge_answers`.
3. **Return a machine-readable status** (e.g., `(text, status)` or a dataclass with `synthesized | degraded | empty`) instead of sentinel strings, so composing callers stop substring-matching model prose.

## What the observations don't show

- `reasons/llm.py:invoke_model` — the actual exception surface (does it raise anything besides `subprocess.TimeoutExpired`? how are non-zero exits handled?). Both files' catch blocks are written against it blind.
- Any "report function" itself: `grep "def .*report"` returned zero matches, so if the question refers to a new/planned report function, its spec and callers weren't captured.
- The caller/CLI layer invoking `ask` and `detect_contradictions` — we can't confirm whether any caller-side fallback exists today.
- The `except` greps over `reasons/` returned 0 matches despite `except` clauses being visibly present in both files' contents — that tooling is unreliable (wrong path or escaping), so we lack a repo-wide catch-pattern inventory.

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — Defines the exception surface (subprocess timeouts, exit codes, error wrapping) that every catch block in `ask.py` and `contradictions.py` is written against; without it you can't know what `except Exception` is actually absorbing.
- [general] `cli-caller-error-handling` — Find the CLI/caller layer that invokes `ask()` and `detect_contradictions()` (likely `__main__` or a cli module) to check whether any caller-managed fallback already exists and how degraded sentinels are rendered to users.
- [file] `reasons/check_stale.py` — A third fallback precedent: returns True on git errors to force fallback to content hashing (≈ lines 419, 565), i.e., error-to-sentinel conversion with caller-side action — a hybrid worth comparing against the pure callee-degrade patterns.
- [general] `dual-path-degradation-refactor` — The dual path in `ask()` (unwrapped `_fts_rag_answer`/`_merge_answers` plus sentinel substring matching) is the concrete place where the fallback-ownership decision should be applied first.
- [function] `reasons/api.py:search` — Its FTS5 implementation (≈ line 3626) documents an internal "AND fallback" after OR+BM25 ranking, another callee-managed degradation to cite as precedent for the report function's design.

## Beliefs

- `ask-swallows-llm-errors-except-in-dual-path` — In `reasons/ask.py`, every `invoke_model` call in the simple and tool-loop paths is wrapped so timeouts and errors return `_beliefs_or_no_match(...)`, but the dual path's `_fts_rag_answer` and `_merge_answers` calls are unwrapped and can raise to the caller.
- `contradictions-skips-failed-batches` — `detect_contradictions` and `detect_contradictions_semantic` catch a broad `Exception` per batch, log a WARN to stderr, skip that batch, and return accumulated partial results; only successful batches are persisted via `_flush_results`.
- `contradictions-empty-result-is-ambiguous` — `detect_contradictions` returns `[]` both when there are no IN beliefs or no contradictions and when every batch failed, so callers cannot distinguish coverage from outage.
- `dual-path-detects-empty-answers-by-string-matching` — `ask(dual=True)` decides between TMS/FTS fallbacks by comparing answers against `NO_BELIEFS_MSG`, the substring "don't have enough beliefs", and the "No relevant documents" prefix.
- `only-ask-special-cases-timeout` — `ask.py` handles `subprocess.TimeoutExpired` in a dedicated except branch with a timeout-specific message, while `contradictions.py` folds timeouts into a generic `except Exception` with no timeout-specific logging.
