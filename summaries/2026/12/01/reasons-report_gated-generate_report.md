---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Function: generate_report in reasons/report_gated.py

# `generate_report` — Explanation

## 1. Purpose

`generate_report` is the **LLM-backed path** for producing a gated-beliefs report. It exists so that callers can get a *narrative, prose* markdown document instead of the deterministic table-based report produced by `_build_structured_report`.

Its job is a thin, three-step wrapper:

1. Inject pre-formatted network data into the `REPORT_GATED_PROMPT` template.
2. Hand the resulting prompt plus `model`/`timeout` to `invoke_model`.
3. Return the model's raw output verbatim.

It is deliberately **not** responsible for:
- collecting or formatting the data (that is `_format_data_for_prompt`'s job),
- adding the report title/header (that is `report_gated`'s job),
- falling back to the structured report (that is `report_gated`'s caller contract).

## 2. Contract

**Preconditions (assumed, not enforced):**
- `data_text` is a string (or format-able object) containing already-serialized network data — typically the output of `_format_data_for_prompt`.
- `model` identifies a model that `invoke_model` understands.
- `timeout` is a positive numeric value in whatever unit `invoke_model` expects (the caller passes `300`, i.e. seconds).
- The `.llm` submodule is importable and `invoke_model` is available.

**Postconditions:**
- Returns the exact value `invoke_model` returned — no post-processing, no wrapping, no validation.
- `data_text`, `model`, and `timeout` are not mutated.

**Invariants:**
- The only substitutions performed on the prompt are the `{data}` placeholder; the template contains no other `{}` tokens (headers use `##`/`###`, prose uses backticks), so `.format` will not raise `KeyError` or `IndexError` for a well-formed template.
- `data_text` may safely contain `{` / `}` characters — `str.format` expands only the *template*, not the argument, so user-supplied braces pass through literally.

## 3. Parameters

| Name | Meaning | Expected type | Edge cases |
|------|---------|---------------|------------|
| `data_text` | Pre-serialized belief-network data ("Total beliefs…", "Fixed Defects…", "Active Blockers…") | `str` | Not validated; a `None` would produce `None` interpolated as the literal string `"None"` in the prompt. Empty string produces a prompt with an empty *Network Data* section. |
| `model` | Model identifier forwarded to `invoke_model` | `str` | **Not checked for emptiness here** — the guard lives in `report_gated` (`if model:`). Passing `""` through is allowed by this function but likely fails downstream. |
| `timeout` | Request timeout, forwarded to `invoke_model` | numeric (int/float) | Not coerced or validated; negative/zero behavior depends entirely on `invoke_model`. |

No default values: all three arguments are required.

## 4. Return Value

- On success: returns **whatever `invoke_model` returns** — in this codebase's usage, a markdown `str` containing the narrative report body (no `# Gated Beliefs Report` title, which is intentionally excluded by the prompt guideline *"Do NOT include a title — the report already has one"*).
- The caller `report_gated` appends this content to a freshly-built title + header list and joins with `"\n"`. This means **the caller assumes the return value is a `str`**. If `invoke_model` ever returns `None` or a non-string, `"\n".join(lines)` will fail at the caller, not here.
- The caller must treat the result as **content only**, not a full document.

## 5. Algorithm

```python
from .llm import invoke_model            # step 1: lazy import
prompt = REPORT_GATED_PROMPT.format(data=data_text)   # step 2
return invoke_model(prompt, model=model, timeout=timeout)  # step 3
```

1. **Lazy import.** `invoke_model` is imported *inside* the function body rather than at module top. This is a deliberate choice to avoid importing the LLM client (and whatever heavy third-party deps it pulls in) for callers that only use the deterministic structured report, and to sidestep potential circular imports between `report_gated` and `llm`.
2. **Template expansion.** `REPORT_GATED_PROMPT` is a large multi-paragraph instruction block (role, guidelines, `{data}` slot, "Write the report now."). `.format(data=data_text)` substitutes the data, producing the final prompt.
3. **Invoke + return.** Single call to `invoke_model` with keyword args; result returned unchanged. No retries, no parsing, no cleanup.

There is no branching, looping, or state.

## 6. Side Effects

- **Module import side effect**: triggers import of `reasons.llm` on first call (module-level caching thereafter).
- **External I/O**: network call / LLM inference with latency bounded by `timeout`; potentially billed.
- **No** mutation of inputs, no file writes, no global state changes, no logging.

## 7. Error Handling

The function performs **no exception handling**. Everything propagates to `report_gated`, which also does not catch. Therefore:

- `ImportError` / `ModuleNotFoundError` if `.llm` or its deps are missing at call time (not at module import time, thanks to the lazy import).
- `KeyError` / `IndexError` from `.format` **only if** the template is modified to include additional placeholders that aren't supplied — not possible with the current template.
- Any `invoke_model` exception (timeout, auth, rate-limit, network, API error) is raised verbatim.
- Semantic errors (empty `data_text`, invalid `model`) are **not** detected here.

Callers must wrap this in their own `try/except` if they want graceful fallback (e.g., to `_build_structured_report`).

## 8. Usage Patterns

Only caller in this file:

```python
if model:
    data_text = _format_data_for_prompt(
        in_count, out_count, gated_data, retracted_premises, blocker_details,
    )
    content = generate_report(data_text, model, timeout)
    lines = ["# Gated Beliefs Report", ""]
    ...
    lines.append(content)
    ...
    return "\n".join(lines)
```

Obligations for any caller:
- **Format the data first** — pass `_format_data_for_prompt(...)` output, not raw belief dicts.
- **Decide on the model gating yourself** — this function does not check `if model`.
- **Add the title and generated-date header** yourself — the prompt explicitly forbids the model from producing one.
- **Handle exceptions** if you need robustness, since none are swallowed here.
- **Treat the return as body content**, not a complete markdown document.

## 9. Dependencies

- **Internal**: `reasons/report_gated.py:REPORT_GATED_PROMPT` (module constant defined at top of file), `reasons/llm.py:invoke_model` (imported lazily).
- **External**: whatever `invoke_model` wraps (LLM provider SDK, HTTP client) — not visible from this function.
- **Stdlib**: none used directly; `str.format` is the only built-in behavior relied upon.

## Assumptions not enforced by the type system

- `data_text` is actually a string or format-able object; if it is e.g. a `dict`, `.format` will stringify it silently.
- `model` is a non-empty string — the empty-model guard lives in the *caller*, not here.
- `timeout` is a positive number in a unit `invoke_model` understands.
- `invoke_model` returns a `str` (required by the caller's `"\n".join(lines)`).
- The `.llm` module is importable at call time (lazy import hides, but does not prevent, the failure).
- `REPORT_GATED_PROMPT` contains exactly one `{data}` placeholder and no other braces.

## Topics to Explore

- [file] `reasons/llm.py` — Where `invoke_model` is defined; determines timeout semantics, retry behavior, and exception types this function propagates.
- [function] `reasons/report_gated.py:report_gated` — The only known caller; shows the `if model:` gating, title/header assembly, and fallback to the structured path.
- [function] `reasons/report_gated.py:_format_data_for_prompt` — Produces the `data_text` fed into this function; defines the shape of data the LLM actually sees.
- [file] `tests/test_report_gated.py` — Reveals how the LLM path is mocked and which error cases are (or aren't) covered.
- [general] `llm-timeout-and-fallback-policy` — Whether callers should catch `invoke_model` errors and fall back to the deterministic report, and how that policy is currently enforced across the codebase.

## Beliefs

- `generate-report-requires-invoke-model` — `generate_report` depends on `reasons.llm.invoke_model`, imported lazily inside the function body.
- `generate-report-produces-narrative-content` — Its return value is raw LLM output (report body only); the title and generated-date header are added by the caller.
- `generate-report-does-not-catch-exceptions` — No error handling exists; import, format, and `invoke_model` exceptions propagate to `report_gated`.
- `generate-report-is-gated-by-caller` — The function contains no `if model` check; the empty-model guard is in `report_gated`.
- `generate-report-formats-report-gated-prompt` — The prompt is built by substituting only the `{data}` placeholder into the module-level `REPORT_GATED_PROMPT` constant.
