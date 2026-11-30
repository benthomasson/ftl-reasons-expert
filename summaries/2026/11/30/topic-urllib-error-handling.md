---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Distinguish `HTTPError`, `URLError`, timeouts, and invalid-URL exceptions, since `upload_file` only wraps HTTP errors.

## What `upload_file` actually wraps

Looking at `reasons/hf.py:156-166`, `upload_file` has a single `except` clause:

```python
try:
    with urlopen(req, timeout=60) as resp:
        resp.read()
except HTTPError as e:          # line 159
    if e.code == 401:
        raise RuntimeError(...) from e
    raise RuntimeError(f"Failed to upload ...: HTTP {e.code}") from e
```

That is the **only** exception boundary inside `upload_file`. Everything else is allowed to propagate in its original form. So the caller-facing exception surface is a mixed bag, not a single `RuntimeError`. Let's walk through the four categories.

### 1. `HTTPError` (caught — line 159)

`urllib.error.HTTPError` is raised when the server returns a non-2xx status (401, 404, 500, etc.). Because `HTTPError` is a subclass of `URLError`, ordering matters if you ever add a broader `except URLError` — you'd want `HTTPError` first. Today there is no `URLError` handler, so this is the only branch that produces a friendly `RuntimeError`. The test suite (`tests/test_hf_default_org.py:130-138`) exercises exactly this path.

### 2. `URLError` (not caught)

`URLError` covers transport-level failures that occur **before** a server responds — DNS failures, connection refused, TLS handshake errors, proxy errors. Note the inheritance: `HTTPError` **is-a** `URLError`, but plain `URLError` is **not** an `HTTPError`. Since `upload_file` only catches `HTTPError`, a raw `URLError` from `urlopen` (line 157) escapes untouched.

The grep result `find_url_errors.matches: []` confirms nothing in the codebase ever mentions `URLError` — this exception path is undocumented and untested, both here and in `download_network` (`reasons/hf.py:79`) and `create_repo` (`reasons/hf.py:119`).

### 3. Timeouts (not caught)

`urlopen(req, timeout=60)` at line 157 can raise `TimeoutError` (Python ≥ 3.10; `socket.timeout` on older versions). In modern CPython `socket.timeout` is an alias for `TimeoutError`, which is an `OSError` but **not** a `URLError`. So a slow HF upload escapes as a bare `TimeoutError`, not a `RuntimeError` with an "upload" prefix. The only timeout-related code in the tree (`reasons/mcp_client.py:55`) raises a custom `TimeoutError`; nothing in `hf.py` handles them.

The consequence: `upload_file` is inconsistent — a 500 becomes `RuntimeError("Failed to upload …")`, but a 60s stall becomes `TimeoutError("timed out")`. Callers must handle both.

### 4. Invalid-URL / `ValueError` (not caught — and not even in the try block)

Two distinct sub-cases, and neither is wrapped:

- **`resolve_repo_id` → `ValueError`** (`reasons/hf.py:40-45`). Called at line 144, **before** the `try:` at line 156. So even if you added a `URLError` handler around `urlopen`, this would still propagate as `ValueError("Not a HuggingFace URL: …")`. Note the scope of this check: it only rejects things prefixed with `http://` / `https://` that don't contain `huggingface.co/`. A bare string like `"foo bar"` is *not* rejected — it becomes `EEM-Hub/foo bar` and is handed to `Request`.

- **`http.client.InvalidURL`** (a `ValueError` subclass). If `resolve_repo_id` lets a malformed string through, `Request(url, …)` at line 147 or `urlopen` at line 157 can raise `InvalidURL`. This is **inside** the try block, but `InvalidURL` is not `HTTPError`, so it propagates raw.

So `upload_file` has a documented `ValueError` surface only for the non-HF-URL case (via `resolve_repo_id`), and an undocumented one for malformed-but-non-URL inputs.

## Why the asymmetry matters

The caller in `reasons/api.py:2465` (`publish_hf`) makes three `upload_file` calls after `create_repo` (`reasons/api.py:2434`). If you wrap the block in `except RuntimeError`, you'll catch HTTP-level failures but silently let timeouts, DNS errors, and bad repo IDs crash the publish flow with unrelated exception types. This is a real gap between the "friendly error" intent of lines 160-166 and the actual exception surface.

`download_network` (line 79) has the same shape and same blind spots; `create_repo` (line 119) also only catches `HTTPError` (as before, its errors escape raw except for the 401/409/else branches). `reasons/mind_service.py:39` and `:76` follow the same `except HTTPError` idiom, so the pattern is project-wide, not a one-off bug.

## Test coverage implications

`tests/test_hf_default_org.py:94-136` only mocks `HTTPError` side effects. There is no test that sets `mock_urlopen.side_effect = URLError(...)`, no `TimeoutError` test, and no test that passes a malformed `repo_id` to `upload_file`. So the asymmetric behavior is completely unpinned by tests — a future refactor that adds `except URLError` wouldn't be caught either way.

## Topics to Explore

- [function] `reasons/hf.py:resolve_repo_id` — Confirms exactly which inputs become `ValueError` before reaching `upload_file`'s try block, and which malformed strings slip through to `http.client.InvalidURL`
- [function] `reasons/api.py:publish_hf` — Shows how `upload_file`'s mixed exception surface propagates through the publish flow and what the user actually sees
- [file] `reasons/mind_service.py` — Same `except HTTPError` idiom; a second call site to check for the same URLError/timeout blind spots
- [general] `urllib-exception-hierarchy` — Whether `HTTPError ⊂ URLError ⊂ OSError` and `TimeoutError ⊄ URLError` justify adding an `except URLError` fallback branch
- [file] `tests/test_hf_default_org.py` — Extended tests for `URLError`, `TimeoutError`, and `ValueError` inputs would pin the current behavior before any refactor

## Beliefs

- `HTTPError-is-a-URLError` — `urllib.error.HTTPError` subclasses `URLError`, so the current single `except HTTPError` clause at `reasons/hf.py:159` would be shadowed by a future `except URLError` placed above it.
- `upload_file-catches-only-HTTPError` — `reasons/hf.py` `upload_file` has exactly one `except` clause (line 159), so `URLError`, `TimeoutError`, `http.client.InvalidURL`, and `ValueError` propagate to the caller unwrapped.
- `resolve_repo_id-raises-outside-try-block` — `resolve_repo_id` is invoked at line 144, before the `try:` at line 156, so its `ValueError` cannot be re-wrapped by any handler inside `upload_file`.
- `timeout-produces-TimeoutError-not-URLError` — Since Python 3.10, `socket.timeout` is `TimeoutError` (an `OSError`, not a `URLError`), so `urlopen(req, timeout=60)` at line 157 raises an exception `upload_file` does not catch.
- `hf-error-handling-is-untested-for-non-http-cases` — `tests/test_hf_default_org.py` mocks only `HTTPError` side effects; no test in the observed file covers `URLError`, `TimeoutError`, or invalid-`repo_id` inputs.
