---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Why `_invoke_api` skips `_record_cost` while `_invoke_openai` and CLI paths call it

# Why `_invoke_api` skips `_record_cost`

## The short version

`_record_cost` (defined at `reasons/llm.py:103`) is only ever called on paths where the code has **parsed token usage out of the backend's output**. The CLI path and `_invoke_openai` both extract usage; `_invoke_api` does not. The skip isn't compensated for anywhere else in the repo — a repo-wide search for `_record_cost` returns exactly three production call sites (lines 145, 153, 277), plus the definition and tests. So `api:`/`vertex:` traffic simply never enters the ledger.

## The call-site map

`reasons/llm.py` has three backend invocation paths, selected by the model string's prefix (`api:`, `vertex:`, `openai:`, or a bare CLI-served model name):

| Path | Location | `_record_cost` calls | What gets recorded |
|---|---|---|---|
| CLI path (unnamed in observations) | ~lines 110–200 | Line 145 (`0.0`), line 153 (computed `cost_usd`) | Tokens **and** real dollars |
| `_invoke_api` | Line 202 | **None** | Nothing |
| `_invoke_openai` | Line 255 | Line 277 (`0.0` hard-coded) | Tokens, zero dollars |

The dispatcher containing `return _invoke_api(prompt, model, timeout)` at line 296 is `_invoke_api`'s only production caller (the other 13 references are tests), and the CLI path explicitly disclaims those models — the guard/docstring at line 179 says they're "handled by `_invoke_api()` and should not reach this function." So there's no upstream wrapper doing accounting on `_invoke_api`'s behalf. The gap is real.

## The pattern: recording follows available usage data

Look at what each caller has in hand when it calls `_record_cost`:

- **CLI path (145/153):** CLI tools print usage/cost in their output, so the function can parse `input_tokens`, `output_tokens`, and even a real `cost_usd`. Line 153 is the *only* call site in the codebase passing a computed dollar figure; line 145 is its zero-cost counterpart — likely unpriced models (the tests corroborate this reading: `tests/test_llm.py:447` and `:466` always pair `gemini` with `0.0`).
- **`_invoke_openai` (277):** The OpenAI API response carries a `usage` block, so tokens are trivially extractable — but the call hard-codes `0.0`. Tokens are recorded; dollars are not. Pricing for OpenAI models was never wired into the ledger.
- **`_invoke_api` (202–~254):** Nothing. Its contract is `(prompt, model, timeout) -> str` — text out, no usage surfaced.

`_record_cost`'s signature requires `input_tokens` and `output_tokens`; it's fundamentally token accounting with an optional dollar figure. The consistent rule across the two paths that call it is *record whenever you can parse usage*. `_invoke_api` is the one path where no usage parsing exists, hence nothing to record.

## So why the skip? Likely explanations, ranked

1. **Usage is never extracted on the `api:`/`vertex:` path.** Whatever `_invoke_api` reads from those endpoints, the code only pulls the completion text — usage is either absent from what it parses or discarded. This is the mirror image of the OpenAI situation: OpenAI's response made usage easy, so it got recorded (at $0); `_invoke_api`'s didn't, so it got nothing.
2. **Implementation drift, not deliberate design.** The ledger accreted per-backend: CLI got full dollar accounting, OpenAI got token-only accounting, `_invoke_api` never got any. The asymmetry between line 153's computed cost and line 277's `0.0` suggests cost tracking was added opportunistically rather than designed in.
3. **Deliberate exclusion** (e.g., `api:`/`vertex:` billed server-side). Possible, but nothing in the observations supports it.

## What the observations can't tell us

The decisive missing piece is the **body of `_invoke_api` (lines 202–254)**: does the underlying response expose usage that's simply discarded, or is usage never read at all? That distinguishes "couldn't" from "didn't." Also missing: the name and body of the CLI-path function containing lines 145/153 (how it parses tokens, where `cost_usd` originates), the dispatcher's full routing logic around line 296, and the body of `_record_cost` itself (though tests at `tests/test_llm.py:427–466` imply per-model aggregation).

Note also that `reasons_lib/llm.py` is a pure re-export shim (`from reasons.llm import *`), so all of this lives in `reasons/llm.py`.

---

## Topics to Explore

- [function] `reasons/llm.py:_invoke_api` — Read lines 202–254 to determine whether `api:`/`vertex:` responses carry usage data that's discarded, or whether usage parsing was never implemented; this settles "can't" vs. "didn't."
- [function] `reasons/llm.py:_record_cost` — Understand the ledger's storage location and aggregation semantics; tests at `tests/test_llm.py:427–466` suggest per-model rollups.
- [general] `model-prefix-routing` — How `api:`, `vertex:`, `openai:`, and bare model names flow through the dispatcher at line 296 and the CLI-path guard at line 179.
- [general] `pricing-table` — Where the computed `cost_usd` at line 153 comes from, and which models get real pricing while others (line 145, line 277) record 0.0.
- [file] `tests/test_llm.py` — The `_invoke_api` tests (lines 160–330) encode its error, timeout, and prefix-validation contracts; the `_record_cost` tests (427–466) encode ledger behavior.

## Beliefs

- `invoke-api-skips-record-cost` — `_invoke_api` (`reasons/llm.py:202`) contains no call to `_record_cost`, and no other code records cost on its behalf, so `api:`/`vertex:` requests never reach the cost ledger.
- `invoke-openai-records-zero-cost` — `_invoke_openai` calls `_record_cost` with `cost_usd` hard-coded to `0.0` (`reasons/llm.py:277`), contributing token counts but never dollar cost.
- `cli-path-computes-real-dollar-cost` — The only production call site passing a computed `cost_usd` is `reasons/llm.py:153` in the CLI path; the other sites (lines 145 and 277) record `0.0`.
- `model-prefix-maps-to-backend` — The dispatcher routes `openai:`-prefixed models to `_invoke_openai` and `api:`/`vertex:` models to `_invoke_api` (line 296), while the CLI path rejects `api:`/`vertex:` models per its guard at line 179.
- `reasons-lib-llm-re-exports-reasons-llm` — `reasons_lib/llm.py` is a two-line shim whose only statement is `from reasons.llm import *`; all LLM logic lives in `reasons/llm.py`.
