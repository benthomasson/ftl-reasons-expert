---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Function: _process_batch in reasons/review_premises.py

# `_process_batch`

## Purpose

`_process_batch` is the atomic unit of work for premise review. Given a small batch of premise IDs (the caller uses `REVIEW_BATCH_SIZE = 5`), it renders each premise alongside its source document text, stuffs that into `REVIEW_PREMISES_PROMPT`, makes one LLM call via `invoke_model`, and parses the JSON response into normalized result dicts.

It exists as a deliberately thin, self-contained callable so that `review_premises` can use it interchangeably in a sequential loop or a `ThreadPoolExecutor` — all batching, ordering, error isolation, progress reporting, and result aggregation live in the caller. Its only job is: *one batch in, one list of review results out (or an exception)*.

It supports the module's core mission: premises are ground truth in the TMS (they have no antecedents to check), so the only verification possible is *does the source document actually say this?*

## Contract

**Preconditions** (none are checked):
- Every `pid` in `batch` is a key in `nodes`. This is the one hard requirement — the generator expression indexes `nodes[pid]` directly, so a missing ID raises `KeyError`.
- Each `nodes[pid]` value is a dict (`.get("source", "")` is called on it).
- `invoke_model(prompt, model=model, timeout=timeout)` returns a string.

**Postconditions**:
- On success, returns a list of five-key result dicts shaped by `parse_premise_review_response`: `{"id", "accurate", "well_scoped", "error_type", "comment"}`.
- Inputs are never mutated.

**Invariants**:
- Read-only with respect to shared state (`nodes`, `source_contents`), which is what makes the parallel path in `review_premises` safe — *provided* `invoke_model` is thread-safe (an assumption, see below).

**⚠️ Docstring mismatch**: the docstring says `Returns (batch_results, error_or_None)`, but the implementation returns a bare list and has no error channel — errors are *raised*, not returned. The actual caller treats it as a plain list (`results = _process_batch(...)`, `all_results.extend(results)`). The docstring is stale.

**Implicit assumptions not enforced by the type system**:
- `source_contents` keys exactly match node `"source"` values (path strings as stored).
- The LLM returns one JSON object per premise, in order, with correct IDs — the parser filters on the presence of an `"id"` key but never cross-checks IDs against the batch, so a hallucinated or echo'd ID passes through.
- Result field types are trusted: `accurate`/`well_scoped` are passed through un-coerced (a model returning the string `"true"` would survive), and `error_type` isn't validated against the prompt's enum.
- `invoke_model` is thread-safe (required only for the `parallel > 0` call path).

## Parameters

| Parameter | Type | Meaning / edge cases |
|---|---|---|
| `batch` | `list[str]` | Premise IDs to review in one LLM call. Must be non-empty in practice (the caller's slice `ordered_ids[i:i+batch_size]` never produces empty batches), and **every ID must exist in `nodes`**. |
| `nodes` | `dict[str, dict]` | Node map from `export_network()`. Only `text` and `source` fields are read (the former inside `format_premise_for_review`). |
| `source_contents` | `dict[str, str]` | Maps source reference → file content. Missing key → the literal placeholder `"(source not available)"`. Note a node with no `"source"` key and one with `source=""` are indistinguishable — both look up `""`, which presumably isn't in the map. |
| `model` | `str` | Model name, passed opaquely to `invoke_model` (caller default: `"claude"`). |
| `timeout` | `int/float` | Seconds, passed opaquely to `invoke_model` (caller default: 300). |

## Return Value

A `list[dict]`, each with keys `id`, `accurate`, `well_scoped`, `error_type`, `comment` (defaults `True`/`True`/`None`/`""` applied by the parser when the model omits fields).

Caller obligations:
- **Match by `id`, not position.** The list may be shorter than `len(batch)` — the parser silently drops items lacking `"id"`, and the model may omit premises. Missing premises are silently unreviewed.
- **Empty list is ambiguous**: it means either "model returned garbage" or "no valid items" — indistinguishable, and never signaled as an error.
- **No ID validation**: results can contain IDs not in the batch, and duplicates if the model repeats an ID.
- **Exceptions are the only failure signal** — see below.

## Algorithm

1. **Build premise text**: For each `pid` in `batch` (in order), look up the node's source reference via `nodes[pid].get("source", "")` and fetch the document content from `source_contents`, defaulting to `"(source not available)"`.
2. **Render each premise**: `format_premise_for_review` produces a block: `### <id>`, the claim text, the source reference, and the source content inside a fenced code block. (Its `if not node: return ""` guard is dead code on this path — `nodes[pid]` already raised `KeyError` for unknown IDs.)
3. **Join** the blocks with `\n\n` into `premises_text`.
4. **Format the prompt**: `REVIEW_PREMISES_PROMPT.format(premises=premises_text)`. The template's JSON example uses doubled braces (`{{`/`}}`) precisely so it survives `.format()`.
5. **Call the LLM**: a single synchronous `invoke_model` call — the network boundary and the dominant latency/cost.
6. **Parse**: `parse_premise_review_response` scans the response for the *first* `[` that JSON-decodes into a list containing at least one dict with an `"id"`, normalizes entries to the five-key shape, and returns them; otherwise `[]`.

## Side Effects

- **One external LLM call** per invocation — network I/O, latency, and monetary cost. This is the only side effect.
- No mutation of any input, no filesystem writes, no logging/stderr output from this function itself (progress printing lives in `review_premises`).
- Safe to invoke concurrently on disjoint batches, since it only reads shared state — contingent on `invoke_model`'s thread safety.

## Error Handling

- **`KeyError`** if any `pid` is missing from `nodes`. Sharp edge: `review_premises` *does* let unknown premise IDs through to batches (its `by_source` loop iterates all `premise_ids`, defaulting unknown ones to source `""`), so one bad ID fails the **entire batch**, losing the other premises' reviews. The caller catches it and logs a WARN.
- **All `invoke_model` exceptions propagate** (timeout, network, API errors). The function deliberately does no catching — `review_premises` implements per-batch fault isolation with `except Exception` so one failed batch doesn't kill the run.
- **Parse failures are swallowed**: malformed or missing JSON yields `[]`, not an error. There is no channel for "the model returned garbage" — those premises are silently unreviewed and the caller reports `0 results` as if it were a success.
- Minor parser hazard: since the first decodable array wins, a model that echoes the prompt's example JSON (with `"id": "premise-id"`) before the real results would have the placeholder entry accepted as a valid result.

## Usage Patterns

- Called exclusively by `review_premises` (hence the underscore) — once per batch, either in a sequential `for` loop or via `executor.submit` for the `parallel > 0` path. Both call sites wrap the call in try/except and `all_results.extend(results)`.
- Because results carry `id`, the nondeterministic completion order under parallelism doesn't corrupt the result *set* (only list order varies).
- Callers must tolerate: exceptions, empty lists, missing IDs, and results whose `id` doesn't correspond to anything in the batch.

## Dependencies

- **`invoke_model`** (from `.llm`) — the only import this function's execution hits; the external network boundary. Its behavior (retries, thread safety, exception types) defines most of this function's failure surface.
- Same-module collaborators: `REVIEW_PREMISES_PROMPT` (template), `format_premise_for_review` (rendering), `parse_premise_review_response` (parsing — effectively defines the output contract).
- Implicit schema dependency: the node shape from `export_network()` (`text`, `source` keys) and the `source_contents` mapping produced upstream.

---

## Topics to Explore

- [function] `reasons/review_premises.py:review_premises` — The orchestrator: grouping premises by source, batch slicing, and the sequential vs. ThreadPoolExecutor paths that define `_process_batch`'s error-isolation contract.
- [function] `reasons/llm.py:invoke_model` — The LLM boundary: supported models, retry/timeout semantics, exception surface, and whether it's thread-safe (which the parallel path silently assumes).
- [function] `reasons/review_premises.py:parse_premise_review_response` — The tolerant parser that actually defines the shape, defaults, and (lack of) validation in `_process_batch`'s output.
- [file] `tests/test_review_premises.py` — Tests covering batching, parsing, and failure modes; useful for pinning down which of the loose behaviors above are intentional.
- [general] `tms-premise-ground-truth` — The architectural decision that premises have no antecedents and are accepted as ground truth, which is why source-accuracy auditing exists at all.

## Beliefs

- `process-batch-returns-flat-list` — `_process_batch` returns a plain list of result dicts, not the `(batch_results, error_or_None)` tuple its docstring claims.
- `process-batch-requires-pid-in-nodes` — Every ID in `batch` must be a key in `nodes`, or the call raises `KeyError` and the caller drops the entire batch's results.
- `process-batch-maps-missing-source-to-placeholder` — A premise whose source reference is empty or absent from `source_contents` is rendered with the literal text "(source not available)".
- `process-batch-may-return-fewer-results-than-batch` — The parser drops items lacking an `"id"` and returns `[]` on unparseable responses, so premises can be silently left unreviewed with no error signal.
- `process-batch-propagates-llm-errors` — Exceptions from `invoke_model` (timeouts, network failures) propagate to the caller rather than being captured in the return value.
