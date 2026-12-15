---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Search for `403`, `429`, `X-RateLimit`, `Retry-After`, and retry/backoff logic around HTTP clients.

## Explanation

### Headline

**There is no explicit 403/429 handling, no `Retry-After` parsing, no `X-RateLimit` reading, and no hand-written retry/backoff logic in this codebase.** Both searches returned matches that, on inspection, are unrelated to HTTP rate limiting. HTTP failures are wrapped and re-raised; the only retry behavior present comes from third-party SDK defaults that this repo does not configure.

### The first search is a false positive

The `403|429|X-RateLimit|Retry-After|rate.?limit|backoff` pattern returned 33 matches, but **every one of them is on line 2 of a `reasons_lib/*.py` shim** with the text:

```python
from reasons import *  # noqa: F401,F403
```

The `403` there is the **flake8 code `F403`** ("wildcard import used"), not HTTP 403. There are zero matches for actual HTTP 403, 429, `X-RateLimit`, `Retry-After`, "rate limit", or "backoff" in the `reasons/` source modules.

### The retry/backoff search also found no HTTP retry

Only two matches, both unrelated:

- `tests/test_ask.py:226` — `test_retry_no_results_preserves_initial_beliefs` — this tests the **`ask` reasoning loop** retrying when a search returns no results, not an HTTP retry.
- `tests/test_network_cache.py:93` — `time.sleep(0.05)` — a test-only sleep, not a backoff.

`reasons/network.py` also matches "backoff" conceptually through `add_nogood` (dependency-directed *backtracking*), but that is the TMS algorithm — completely unrelated to HTTP.

### The actual HTTP clients

**1. `reasons/embeddings.py` — the only hand-rolled HTTP client (stdlib `urllib.request`)**

The `http_embedder` function builds a `urllib.request.Request` and calls `urllib.request.urlopen(request, timeout=timeout)`. Its error handling is:

```python
except urllib.error.HTTPError as e:
    detail = e.read().decode("utf-8", errors="replace")[:300]
    raise EmbeddingError(f"embedding endpoint {endpoint} returned HTTP {e.code}: {detail}") from e
except urllib.error.URLError as e:
    raise EmbeddingError(f"embedding endpoint {endpoint} did not answer: {e.reason}") from e
except (TimeoutError, OSError) as e:
    raise EmbeddingError(f"embedding endpoint {endpoint} did not answer: {e}") from e
```

- A 429 or 403 arrives as an `EmbeddingError` with the status code in the *message string* only — the code never inspects `e.code`, never reads the `Retry-After` header, and never retries.
- `embed_texts` uses `DEFAULT_BATCH_SIZE = 1` and documents "Requests are sent strictly in sequence." That serialization is driven by a *fidelity check* (to detect multi-slot llama.cpp servers corrupting batched vectors), **not** by rate limiting — and there is no `sleep`/throttle between requests.

**2. `reasons/llm.py` — API LLM clients**

- `_invoke_api` calls `llm.invoke(prompt, config=config)` inside a broad `except Exception as exc:`. Timeout-named exceptions are reclassified as `subprocess.TimeoutExpired`; **everything else becomes `RuntimeError(f"{model} failed: {exc}")`** — the HTTP status (429/403/5xx) is lost.
- `_invoke_openai` calls `client.responses.create(...)` with **no try/except at all** — raw SDK exceptions propagate.
- The CLI path uses `subprocess.run(..., timeout=timeout)` with no retry; non-zero returncode → `RuntimeError`.
- **Caveat not visible in this repo**: `ChatAnthropic`, `ChatAnthropicVertex`, and `openai.OpenAI` each ship their own default retry/backoff (and honor `Retry-After`). This module never sets `max_retries` or similar, so any 429 recovery is entirely delegated to SDK defaults and is not observable here.

### What we cannot conclude from these observations

- `reasons/hf.py`, `reasons/mcp_client.py`, `reasons/pubsub.py`, `reasons/metadata.py`, `reasons/mind_service.py` exist (they appear in the shim list) but no contents were read. The repo-wide regex found no `403|429|X-RateLimit|Retry-After|rate.?limit|backoff` in `reasons/` source, which *suggests* they contain no explicit handling — but they could still make HTTP calls that rely on library defaults (e.g., `huggingface_hub`, `httpx`, `requests`).
- The `reasons/network.py` read is truncated at 500/1002 lines (irrelevant to HTTP, but noted for completeness).
- Whether the LangChain/OpenAI SDK auto-retry is acceptable for this project is a design question not answered by the code.

## Topics to Explore

- [file] `reasons/embeddings.py` — `http_embedder` is the only hand-rolled HTTP client; add or design 429/`Retry-After` handling here.
- [function] `reasons/llm.py:_invoke_api` — Distinguish HTTP 429/403/5xx from other failures instead of collapsing everything into `RuntimeError`.
- [file] `reasons/hf.py` — Not read above; check whether it calls HTTP endpoints (e.g., Hugging Face Hub) and whether that library retries internally.
- [general] `sdk-retry-defaults` — Determine the `max_retries`/timeout defaults of `ChatAnthropic`, `ChatAnthropicVertex`, and `openai.OpenAI` as used here.
- [function] `reasons/embeddings.py:embed_texts` — The per-request sequencing is for fidelity, not throttling; confirm whether any inter-request delay is needed for rate-limited endpoints.

## Beliefs

- `no-explicit-rate-limit-handling` — The codebase never inspects HTTP 403/429 status codes, `X-RateLimit` headers, or `Retry-After`; the 33 "403" matches are `# noqa: F403` wildcard-import suppressions in `reasons_lib/*.py`.
- `embeddings-client-has-no-retry` — `http_embedder` in `reasons/embeddings.py` wraps `urllib.error.HTTPError`/`URLError`/timeouts into `EmbeddingError` and re-raises immediately, with no retry or `Retry-After` honoring.
- `llm-api-errors-become-runtime-errors` — `_invoke_api` in `reasons/llm.py` converts every non-timeout exception from `llm.invoke` into `RuntimeError(f"{model} failed: {exc}")`, discarding the HTTP status.
- `openai-call-propagates-sdk-errors` — `_invoke_openai` has no `try/except`, so raw `openai` SDK exceptions (including its built-in retries failing) propagate to callers.
- `batch-size-1-is-fidelity-not-rate-limiting` — `embed_texts` serializes embedding requests via `DEFAULT_BATCH_SIZE = 1` to avoid server-side fidelity corruption, not for rate limiting, and inserts no sleep between requests.
