---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-10
---

# Function: review_premises in reasons/review_premises.py

# `review_premises` — batch LLM-based premise auditing

## 1. Purpose

In a TMS (*Truth Maintenance System*), **premises** are treated as unarguable ground truth — they have no antecedents to validate against. This function exists to close that gap: it asks an LLM to check each premise's text against the *source document it was extracted from*, catching fabricated details, over-generalizations, unsupported claims, and misreads.

Operationally it:

- Groups premises by source document (so related claims are reviewed together, giving the LLM shared context),
- Chunks them into small batches (default 5),
- Sends each batch to an LLM via `_process_batch` → `invoke_model`,
- Parses a JSON answer array,
- Accumulates and returns the results, optionally reporting progress per batch and optionally running batches concurrently.

It lives at the boundary between the graph data (`nodes` from `export_network()`), the raw source-file cache (`source_contents`), and the LLM layer (`reasons/llm.py`).

---

## 2. Contract

**Preconditions (implicit, not enforced):**

- `nodes` is a mapping `node_id → {"text", "source", ...}` produced by `export_network()`. The docstring says this but no validation is done.
- Every `pid` in `premise_ids` **should** be a key in `nodes`. ⚠️ This is *not* enforced, and violating it will cause the batch containing that premise to fail (see §7).
- Keys of `source_contents` correspond to the `"source"` string stored on each node. If not, `_process_batch` falls back to `"(source not available)"`.
- `batch_size ≥ 1` and `parallel ≥ 0`; `timeout > 0`.

**Postconditions:**

- Returns a `list[dict]` of review records. Each element has shape:
  ```python
  {"id": str, "accurate": bool, "well_scoped": bool,
   "error_type": str|None, "comment": str}
  ```
- **Not guaranteed**: one element per input premise. Failed batches are omitted; the LLM itself may omit premises from its JSON answer (`parse_premise_review_response` silently drops any item without an `"id"`).
- **Not guaranteed**: input order. Results are in *batch processing / completion order*, not the order of `premise_ids`.
- **Not guaranteed**: any items from an `""`-source premise or a premise missing from `nodes` are present — those premises either get grouped with empty-source nodes or (missing-from-nodes case) crash the batch.

**Invariants:**

- `all_results` is only ever appended to, never reordered or deduped.
- When `parallel == 0`, batches are processed strictly in order and `on_batch` sees monotonically growing prefix order.
- When `parallel > 0`, `on_batch` is still only invoked from the main thread in the `as_completed` loop (not concurrently), but the batches it sees arrive in *completion* order, and each call sees whatever partial results exist at that moment.

---

## 3. Parameters

| Name | Type | Meaning | Edge cases |
|---|---|---|---|
| `nodes` | `dict[str, dict]` | Node table from `export_network()`; each node has `"text"` and `"source"`. | Not validated. Missing `pid` here → batch-level `KeyError` later. |
| `premise_ids` | `list[str]` | Which premises to review. | Falsy (empty list, `None`, `""`) → early return `[]` (see note below). Duplicates are preserved (no dedupe). |
| `source_contents` | `dict[str, str]` | Map from source path → full text. | Missing key → `"(source not available)"` is substituted. |
| `model` | `str` | Model name for `invoke_model`. Default `"claude"`. | No validation; whatever the LLM layer accepts. |
| `timeout` | `int/float` | Per-call LLM timeout, seconds. Default `300`. | Passed straight through; no retry logic here. |
| `batch_size` | `int` | Premises per LLM call. Default `REVIEW_BATCH_SIZE` (5). | `0` would infinite-loop `range(0, len, 0)`. `>` count is fine (single batch). |
| `on_batch` | `Callable[[list], None] or None` | Called after each *successful* batch with the growing accumulator. | Not called on failed batches. Passes the live mutable list, not a copy. |
| `parallel` | `int` | `0` → sequential path; `> 0` → `ThreadPoolExecutor(max_workers=parallel)`. | No shared mutable state is written concurrently, so it's thread-safe — `nodes` and `source_contents` are read-only. |

**`None` premise_ids note:** the guard is `if not premise_ids`, so `None` also returns `[]` — arguably a convenience, arguably hiding a caller bug.

---

## 4. Return Value

Returns `all_results`, a flat `list` of parsed review dicts.

- Each dict is exactly as `parse_premise_review_response` builds it: `id`, `accurate` (default `True`), `well_scoped` (default `True`), `error_type` (default `None`), `comment` (default `""`).
- **Empty list** if `premise_ids` is falsy, if all batches failed, if the LLM never produced a JSON array, or if the response items all lacked `"id"`.
- The parser does **not** enforce the prompt's rule "if accurate is true, error_type must be null". Whatever the LLM returns is returned.
- The caller can **only** identify results by `id` — it must not assume `len(result) == len(premise_ids)` nor that `result[i]["id"] == premise_ids[i]`. Callers must join by id.

---

## 5. Algorithm (step-by-step)

1. **Early exit**: `if not premise_ids: return []`.

2. **Resolve source per premise** (`source_for_premise`):
   ```python
   for pid in premise_ids:
       node = nodes.get(pid)
       if node:
           source_for_premise[pid] = node.get("source", "")
   ```
   Only pids present in `nodes` get entries. Pids absent from `nodes` are **not** recorded here — but they are still iterated in the next step.

3. **Group by source** (`by_source`): iterate *all* `premise_ids` and bucket by `source_for_premise.get(pid, "")`. Since `source_for_premise.get(missing_pid, "")` defaults to `""`, missing-from-`nodes` premises end up in the same `""` bucket as empty-source premises. This is the root cause of the KeyError bug discussed in §7.

4. **Flatten** (`ordered_ids`): concatenate the `by_source` lists. Python `dict` preserves insertion order, so grouping order is "first appearance of each source in `premise_ids`". Batches therefore clump same-source content together — but a single source with more than `batch_size` premises gets split across multiple batches anyway.

5. **Chunk** into `batches` of `batch_size` (last batch may be short).

6. **Sequential path** (`parallel == 0`):
   - For each `(batch_num, batch)`, print `"Reviewing batch N/M (K premises)..."` to **stderr**.
   - Call `_process_batch(batch, nodes, source_contents, model, timeout)`.
   - Extend `all_results` with the return value.
   - Call `on_batch(all_results)` if provided.
   - Wrap the call in `try/except Exception` → on failure, print `"WARN: batch N failed: <err>"` to stderr and *continue*.

7. **Parallel path** (`parallel > 0`):
   - Import `ThreadPoolExecutor`, `as_completed` lazily inside the branch.
   - Submit every batch, keying each future to its **submission-order** `batch_num`.
   - Iterate `as_completed(futures)`, so results arrive in completion order (a slow batch may report after a later one).
   - For each future: extend `all_results`; print `"Batch N/M complete (K results)"` (note: `N` is the *submission* index, so printed order can be e.g. 3, 1, 2); call `on_batch(all_results)`.
   - Failures are caught per-future and logged, then the loop continues.

8. **Return** `all_results`.

---

## 6. Side Effects

- **External LLM calls**: via `_process_batch` → `invoke_model` (in `reasons/llm.py`). One call per batch.
- **stderr I/O**: progress prints and `WARN` lines. `stdout` is untouched — deliberate, so this can run inside pipelines.
- **Callback invocation**: `on_batch(all_results)` is called after each successful batch. It receives the **live accumulator list**, not a copy — a callback that mutates it (e.g. `all_results.clear()`) will corrupt the return value.
- **Threads** (parallel mode only): `ThreadPoolExecutor(parallel)` — created and torn down within the function. Reads of `nodes` / `source_contents` are safe; mutations of those dicts by another caller would not be.
- **No writes** to `nodes`, `source_contents`, or the filesystem. `premise_ids` is not reordered in place; it's copied through `source_for_premise`/`by_source`/`ordered_ids`/`batches`.

---

## 7. Error Handling

- **Per-batch failures are swallowed** and logged as `WARN: batch N failed: ...`. They do not propagate. The return value just omits those batches.
- **`on_batch` exceptions are not caught separately** — the `try` wraps the `_process_batch` call *and* the callback, so if a user's `on_batch` raises, it takes down the whole loop for the sequential branch, and the parallel branch effectively treats it as a batch failure. Read the indentation carefully:
  - Sequential: `try: results = _process_batch(...); all_results.extend(...); if on_batch: on_batch(...)` — callback is inside the try, so callback errors are caught and reported as "batch failed".
  - Parallel: `try: results = future.result(); all_results.extend(...); print(...); if on_batch: on_batch(...)` — same.
- **Two real bugs / stale docs to know about**:
  1. **Missing-node crash**: `_process_batch` does `nodes[pid].get("source", "")` — subscript, not `.get`. If `pid ∉ nodes`, this raises `KeyError` and the *entire batch* is dropped. But because step 2 only puts nodes-present pids into `source_for_premise`, a missing pid still ends up in `by_source[""]` and therefore in some batch, so it will *always* take at least itself (and its batch-mates) down. There is no pre-filter that removes missing pids.
  2. **Stale `_process_batch` docstring**: it claims to return `(batch_results, error_or_None)`, but the code returns just the parsed list. `review_premises` correctly treats it as a list.
- **`batch_size = 0`** → `range(0, n, 0)` raises `ValueError: range() arg 3 must not be zero`. Not guarded here.
- **`parallel < 0`** → falls into the sequential branch (the check is `> 0`, not `!= 0`). Silent but defensively fine.
- **`premise_ids = None`** → treated as empty, returns `[]`. Callers cannot distinguish "no premises requested" from "caller passed None by mistake".

---

## 8. Usage Patterns

Typical caller (e.g. from the CLI / repair flow):

```python
review = review_premises(
    nodes=export_network()["nodes"],
    premise_ids=[n["id"] for n in export_network()["nodes"].values()
                 if n["type"] == "premise"],
    source_contents=load_all_sources(),
    model=args.model,
    on_batch=lambda acc: save_partial(acc),   # streaming checkpoint
    parallel=args.jobs,
)
bad = [r for r in review if not r["accurate"]]
```

Caller obligations:

- **Filter `premise_ids` against `nodes.keys()` before calling.** This is the biggest hidden trap given bug §7.1 — pass only premises that actually exist as node dicts, otherwise a whole batch of 5 disappears.
- **Join by `id`, not position.** Order is source-grouped and, in parallel mode, completion-ordered.
- **Don't rely on 1:1 results/premises.** Any premise the LLM forgets to answer or that trips a batch is silently missing. If completeness matters, re-request missing IDs.
- **Treat `on_batch` as a checkpoint, not a stream.** It's called after whole batches, not per-premise, and in parallel mode out of order. If you persist, persist idempotently.
- **Set `parallel > 1` only when the LLM client is thread-safe.** `invoke_model` must not rely on thread-local or singleton client state. If it does, `parallel=0` is the safe default.
- **Progress goes to stderr**, so it composes with tools that parse stdout (JSON output, etc.).

---

## 9. Dependencies

- **Stdlib**: `json`, `sys`, `concurrent.futures.{ThreadPoolExecutor, as_completed}` (imported lazily).
- **Internal (same module)**:
  - `REVIEW_BATCH_SIZE` (constant, `5`).
  - `REVIEW_PREMISES_PROMPT` (the templated prompt — this function supplies `{premises}`).
  - `_process_batch(batch, nodes, source_contents, model, timeout)` — one LLM round-trip + parse.
  - `format_premise_for_review(pid, nodes, source_content)` — renders one premise + its source to Markdown.
  - `parse_premise_review_response(response)` — tolerant JSON-array extractor.
- **Sibling module**: `reasons/llm.py:invoke_model(prompt, model=..., timeout=...)`.
- **Implicit**: `export_network()` output shape (elsewhere in the `reasons` package) defines the `nodes` schema this function assumes.

---

## Topics to Explore

- [function] `reasons/review_premises.py:_process_batch` — The actual LLM round-trip; source-of-truth for the `KeyError`-on-missing-node bug and the stale docstring.
- [function] `reasons/review_premises.py:parse_premise_review_response` — The tolerant JSON extractor; explains why "fewer results than premises" is normal, not an error.
- [function] `reasons/llm.py:invoke_model` — Whether it's thread-safe and how it handles timeouts/retries (relevant to `parallel > 0`).
- [file] `tests/test_review_premises.py` — Pinned behavior for batching, callbacks, and (likely) the missing-node case.
- [general] `parallel-on-batch-ordering` — Design note / test gap around `on_batch` seeing out-of-order batch results; a common source of subtle caller bugs.

---

## Beliefs

- `review-premises-requires-nodes` — Every `premise_ids` entry must also be a key in `nodes`; the function does not enforce this and a missing key crashes the containing batch via `nodes[pid]` in `_process_batch`.
- `premises-grouped-by-source-before-batching` — The function buckets `premise_ids` by each node's `"source"` before chunking, so same-source claims are likely to share a batch (but a large source can span multiple batches).
- `parallel-mode-produces-out-of-order-results` — In parallel mode, `all_results` is extended in `as_completed` (completion) order; callers must join results to premises by `id`, not by position.
- `batch-failures-are-swallowed` — Any exception from `_process_batch` or `on_batch` is caught per batch, logged to stderr as `WARN`, and the batch's results are silently omitted from the return value.
- `on-batch-receives-mutable-accumulator` — `on_batch(all_results)` is passed the live `all_results` list, not a copy, so callback-side mutation corrupts the function's return value.
