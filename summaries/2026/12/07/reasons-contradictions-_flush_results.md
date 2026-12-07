---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Function: _flush_results in reasons/contradictions.py

# `_flush_results` Explanation

## Purpose

`_flush_results` is a small adapter used by the contradiction-detection routines to persist newly parsed contradiction results to an output plan file incrementally.

It exists to centralize three concerns:

1. Skip file I/O when no output file was requested or when a batch produced no results.
2. Lazily import `write_contradiction_plan` from `.api`, likely to avoid a circular import or unnecessary dependency loading.
3. Track whether the plan file has already been initialized, using the `header_written` boolean as the `append` flag for subsequent writes.

It does not parse contradictions or build the plan file itself. It delegates the actual writing to `write_contradiction_plan`.

## Contract

### Preconditions

- `results` is expected to be a list-like collection of contradiction dictionaries.
- `output_path` is expected to be `None`/falsy when no file output is desired, or a path-like value accepted by `write_contradiction_plan`.
- `header_written` is expected to be a boolean indicating whether the output file has already been initialized/header-written.

These types are not enforced by the function. In particular, `results` must support truthiness testing via `not results`, so a generator or iterator would not behave as intended.

### Postconditions

- If `output_path` is falsy, no file I/O occurs and the original `header_written` value is returned unchanged.
- If `results` is empty/falsy, no file I/O occurs and the original `header_written` value is returned unchanged.
- If both `output_path` and `results` are truthy:
  - `write_contradiction_plan(results, output_path, append=header_written)` is called.
  - If that call succeeds, `_flush_results` returns `True`.
- After a successful write, subsequent calls are expected to receive `header_written=True`, causing later writes to append rather than overwrite/reinitialize the file.

### Invariants

- The function itself does not mutate `results` or `output_path`.
- The function does not inspect the filesystem. It relies entirely on the caller-maintained `header_written` flag.
- A no-op call never changes the header state.

## Parameters

### `results`

The batch of contradiction dictionaries produced by `parse_contradiction_response`.

Expected value: a list of dictionaries, each containing fields such as `id`, `claims`, `analysis`, and `severity`.

Edge cases:

- `[]`, `None`, or another falsy value causes an immediate no-op.
- A non-empty list is passed directly to `write_contradiction_plan`.
- The function does not copy `results`; any mutation by `write_contradiction_plan` would affect the caller’s list.

### `output_path`

The destination path for the contradiction plan file.

Expected value: `None` or a path-like value accepted by `write_contradiction_plan`.

Edge cases:

- `None`, empty string, or any falsy value disables writing entirely.
- If the file already exists from a previous run, this function does not detect that. The caller starts with `header_written=False`, so the first successful flush will call `write_contradiction_plan(..., append=False)`, which likely overwrites or initializes the file.

### `header_written`

A boolean state flag tracking whether the plan file header has already been written.

Despite the name, it is passed directly as the `append` argument:

```python
write_contradiction_plan(results, output_path, append=header_written)
```

So:

- `False`: first write / initialize file.
- `True`: append to existing file.

The function does not independently verify that this flag matches the actual file state.

## Return Value

Returns a boolean.

- If `output_path` is falsy: returns the incoming `header_written` unchanged.
- If `results` is falsy: returns the incoming `header_written` unchanged.
- If writing is attempted and succeeds: returns `True`.

If `write_contradiction_plan` raises, `_flush_results` does not return at all; the exception propagates.

Callers assign the return value back into their local `header_written` variable:

```python
header_written = _flush_results(results, output_path, header_written)
```

So a successful write flips the flag to `True`, and later batches append.

## Algorithm

Step by step:

1. Check whether `output_path` is falsy or `results` is falsy.
2. If either is true, return `header_written` unchanged.
3. Lazily import `write_contradiction_plan` from `.api`.
4. Call:

   ```python
   write_contradiction_plan(results, output_path, append=header_written)
   ```

5. Return `True` to indicate that the file is now initialized and future writes should append.

## Side Effects

- Performs file I/O through `write_contradiction_plan` when both `output_path` and `results` are truthy.
- Lazily imports `reasons.api.write_contradiction_plan`.
- Does not mutate its parameters directly, but passes `results` by reference to the writer.
- Does not print, log, or emit warnings itself.

## Error Handling

`_flush_results` does not catch exceptions.

Possible exceptions include:

- `ImportError` if `.api.write_contradiction_plan` cannot be imported.
- Any exception raised by `write_contradiction_plan`, such as filesystem errors or serialization errors.

In the calling functions, `_flush_results` is invoked inside a broad `try`/`except Exception` block around the whole batch processing step. Therefore, a write failure is caught and logged as:

```python
WARN: batch {batch_num} failed: {e}
```

or the analogous cluster warning.

Important consequence: if `_flush_results` raises, the assignment to `header_written` does not happen. The prior flag value remains in effect. If the writer partially wrote the file before raising, the in-memory flag may no longer reflect the file state.

Also note that `all_results.extend(results)` happens before `_flush_results` is called. So if writing fails, the results remain in memory and will be returned by the caller, even though they may not all be present in the output file.

## Usage Patterns

Both `detect_contradictions` and `detect_contradictions_semantic` initialize:

```python
header_written = False
```

Then after each successful LLM batch parse:

```python
all_results.extend(results)
header_written = _flush_results(results, output_path, header_written)
```

Typical behavior:

- No `output_path`: no writes, flag remains `False`.
- `output_path` set but a batch yields no contradictions: no write, flag remains unchanged.
- First non-empty batch with `output_path`: writes with `append=False`, then sets flag to `True`.
- Later non-empty batches: writes with `append=True`.

Caller obligations:

- Call this sequentially per output file.
- Preserve and pass back the returned flag.
- Be aware that the flag tracks “has a successful write occurred”, not “does the file exist”.
- Expect output file creation only after the first non-empty successful flush.

## Dependencies

- Internal: `reasons.api.write_contradiction_plan`
- Callers: `detect_contradictions` and `detect_contradictions_semantic` in `reasons/contradictions.py`
- No direct standard-library dependencies.

## Assumptions Not Enforced by Types

- `header_written` accurately reflects whether `output_path` already contains the plan header.
- `write_contradiction_plan` treats `append=False` as “initialize/write header” and `append=True` as “append without rewriting the header”.
- The caller wants a fresh file for each detection run, since the first successful write uses `append=False` even if the file already existed.
- `results` is a concrete list, not a one-shot iterator.
- Calls are serialized; concurrent callers writing to the same `output_path` could corrupt the flag/write sequence.

## Topics to Explore

- [function] `reasons/api.py:write_contradiction_plan` — Understand exactly what `append=False` vs `append=True` does, including header handling and overwrite behavior.
- [function] `reasons/contradictions.py:detect_contradictions` — See how `_flush_results` is integrated into batch processing and how failures are caught.
- [file] `tests/test_contradictions.py` — Check the expected no-op, append, and error behavior covered by tests.
- [general] `incremental-plan-output` — Explore the broader design pattern of writing analysis results incrementally to a plan file.

## Beliefs

- `flush-results-noop-without-output-path` — When `output_path` is falsy, `_flush_results` performs no file I/O and returns `header_written` unchanged.
- `flush-results-noop-on-empty-results` — When `results` is empty or falsy, `_flush_results` performs no file I/O and returns `header_written` unchanged.
- `flush-results-uses-header-written-as-append-flag` — `_flush_results` passes `header_written` directly as the `append` argument to `write_contradiction_plan`.
- `flush-results-returns-true-after-successful-write` — After a successful `write_contradiction_plan` call, `_flush_results` returns `True`.
- `flush-results-propagates-write-exceptions` — `_flush_results` does not catch exceptions from `write_contradiction_plan`; callers catch them at the batch level.
