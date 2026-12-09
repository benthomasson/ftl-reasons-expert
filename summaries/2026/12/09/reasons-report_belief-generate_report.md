---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Function: generate_report in reasons/report_belief.py

# `generate_report` — Explanation

## Purpose

`generate_report` is the **LLM-synthesis path** of the belief-reporting feature. Given a block of pre-formatted text describing a belief, its justification chain, root premises, and source evidence, it asks an LLM to write a narrative prose report from that data. It exists as a thin, isolated seam so the rest of the module can stay independent of the LLM client: the free-text narrative logic lives entirely behind one call to `invoke_model`.

It is never called directly by the top-level entry point unless a `model` is supplied (see `report_belief`), which is why the function can assume it is only invoked for the LLM path.

## Contract

**Preconditions**
- `data_text` is a `str` containing the structured belief data (produced, in practice, by `_format_data_for_prompt`). It is substituted **as a value** into `REPORT_BELIEF_PROMPT`, so braces or other formatting characters inside `data_text` are *not* re-interpreted and are safe.
- `model` is a non-empty model identifier understood by the LLM provider used in `invoke_model`.
- `timeout` is a positive number (seconds) acceptable to `invoke_model`.

**Postconditions**
- Returns exactly whatever `invoke_model` returns (conventionally the completion text as a `str`), with no post-processing, trimming, or validation.

**Invariants**
- `REPORT_BELIEF_PROMPT` must contain exactly one `{data}` placeholder; `str.format(data=...)` will fail otherwise.
- The function does not mutate its arguments and holds no state.

## Parameters

| Param | Meaning | Type (expected) | Edge cases |
|---|---|---|---|
| `data_text` | Structured belief data rendered to text | `str` | Any string is accepted; if empty, the prompt still formats and the LLM is called with an empty data section. Contents are not escaped — curly braces are safe because they're a substitution value, not format syntax. |
| `model` | LLM model identifier | `str` | No validation here; an empty/invalid model is passed through and will fail *downstream* in `invoke_model` (or may fall back to a default there). |
| `timeout` | Request timeout | `int` / `float` (seconds) | Not validated. `None`, `0`, or negative values delegate to `invoke_model`'s behavior. |

## Return Value

Returns the direct return value of `invoke_model(prompt, model=model, timeout=timeout)`. In the calling code (`report_belief`), this is appended to a list and joined with `"\n"`, so **the caller assumes it is already a string**. If `invoke_model` returns a structured object (dict, stream, etc.), `generate_report` will not detect that — the caller would fail or produce `str(...)` garbage at the join. There is no error return path: failures are raised as exceptions, not returned.

## Algorithm

1. **Lazy import.** `from .llm import invoke_model` is executed *inside* the function body. This avoids importing the LLM client (and its transitive deps, potential network clients, or circular imports) at module import time. It happens on every call, but Python caches modules so only the first call pays the module-load cost.
2. **Prompt construction.** `REPORT_BELIEF_PROMPT.format(data=data_text)` instantiates the single `{data}` placeholder in the module-level template with the caller-supplied text. Everything else in the template — the role framing, guidelines, and "Write the report now." instruction — is static.
3. **Delegation.** `invoke_model(prompt, model=model, timeout=timeout)` sends the assembled prompt to the configured LLM and returns its output unchanged.
4. **Return.** The result is returned to the caller as-is.

## Side Effects

- **Lazy module import**: first call triggers import of `reasons.llm`, potentially pulling in HTTP clients, SDKs, or config.
- **External network I/O**: an LLM inference request is made (tokens billed, latency incurred).
- **Non-determinism**: the returned text is not reproducible across calls; callers must not assume idempotence.
- No mutation of inputs, no file/DB writes, no global state changes.

## Error Handling

There is **no try/except**. The function intentionally lets every failure propagate:

- **Network / transport errors** (connection, TLS, DNS) — raised by `invoke_model`.
- **HTTP errors** (401/403 auth, 429 rate limit, 5xx provider errors) — raised by `invoke_model` or its SDK.
- **Timeout** — raised by `invoke_model` (or its HTTP client) when the request exceeds `timeout`; this function does not enforce the timeout itself, it merely forwards the argument.
- **`KeyError` / `ValueError` from `str.format`** — only possible if the template is missing `{data}` or contains an unrelated placeholder; currently the template is well-formed, so this is a static invariant.
- **`ImportError`** — if `reasons.llm` cannot be imported.

Because `report_belief` does not wrap `generate_report` in a try/except either, any LLM failure will bubble all the way to the top-of-stack caller. The **structured (non-LLM) report path is unaffected**, which is why it exists as a fallback when no model is configured.

## Usage Patterns

The only caller in this file is `report_belief`:

```python
if model:
    data_text = _format_data_for_prompt(...)
    content = generate_report(data_text, model, timeout)
    # ...wrap in header/title
```

Obligations on callers:
1. **Guard the `model` truthiness** — call this only when an LLM is actually configured; otherwise use `_build_structured_report`.
2. **Pre-format the data** — `data_text` must already be the prompt-ready rendering, not raw dicts.
3. **Treat the result as a string** when assembling the final markdown.
4. **Handle exceptions upstream** — since nothing is swallowed here, the caller (or a layer above it) must decide how to degrade on LLM failure.

## Dependencies

- **`REPORT_BELIEF_PROMPT`** — module-level constant in `reasons/report_belief.py`; supplies the full instruction surrounding `{data}`.
- **`reasons.llm.invoke_model`** — the actual LLM client abstraction; signature expected to accept `(prompt, model=..., timeout=...)` and return text.
- Standard library: none directly (no `date`, no I/O) — this function is purely a formatting-and-delegation shim.

## Assumptions Not Enforced by the Type System

- `data_text` is presumed to be pre-sanitized/pre-merged by `_format_data_for_prompt`; a caller passing a `dict` would produce a `str(dict)` inside the prompt rather than an error.
- `invoke_model` returns a `str`; the caller's subsequent `"\n".join(lines)` assumes this.
- `model` is a valid provider model name; a bare string check (`if model:`) in `report_belief` is the *only* gate.
- `timeout` means seconds; nothing in the signature states the unit.
- The lazy import assumes `reasons/llm.py` is importable at call time without circular-init problems (i.e., it must not import this module at its top level).

---

## Topics to Explore

- [function] `reasons/report_belief.py:_format_data_for_prompt` — How the belief graph, premises, and source chunks are flattened into the exact `data_text` this function consumes.
- [file] `reasons/llm.py` — The actual `invoke_model` implementation: retries, auth, streaming, and what exceptions it raises.
- [function] `reasons/report_belief.py:report_belief` — The orchestrator that decides between the LLM path and the structured-markdown path, and wraps this function's output in a title/header.
- [file] `tests/test_report_belief.py` — How the LLM and structured paths are tested (mocking `invoke_model`, format assertions, error propagation).
- [general] `llm-failure-degradation` — Whether callers above `report_belief` catch LLM exceptions and fall back to the structured report, or surface errors to the user.

## Beliefs

- `generate-report-delegates-all-llm-work-to-invoke-model` — The function performs no LLM logic itself; every network call is inside `invoke_model`.
- `generate-report-imports-invoke-model-lazily` — `invoke_model` is imported inside the function body on each call, not at module import time.
- `generate-report-propagates-exceptions-to-caller` — There is no try/except; any failure from `invoke_model` or `str.format` is raised, not converted to an error value.
- `generate-report-requires-model-to-be-truthy` — Its only caller, `report_belief`, invokes it solely inside an `if model:` branch, so empty-model behavior is a downstream contract.
- `generate-report-assumes-invoke-model-returns-str` — The return value is passed straight into `"\n".join(...)` in `report_belief`, requiring a string from `invoke_model` without validation.
