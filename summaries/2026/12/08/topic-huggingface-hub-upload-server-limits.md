---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: The real size/timeout/413 behavior enforced by HuggingFace's `/api/models/{repo}/upload/{rev}/{path}` endpoint, since the client does no checks.

# HF Upload Endpoint: Real Size / Timeout / 413 Behavior

## Short answer

**None of the real limits live in this codebase.** `upload_file` (`reasons/hf.py:134`) is a thin `urllib` wrapper with **zero client-side checks** — no `len(content)` guard, no chunking, no retry, no `Content-Length` header set manually, and no 413-specific branch. Every real constraint (max file size, request-body ceiling, server-side timeout, rate limits) is enforced by HuggingFace's server. This repository only tells us how the client *reacts* when HF rejects a request.

## What the client actually does

### 1. URL and revision are hard-coded
```python
url = f"{HF_BASE}/api/models/{parsed_id}/upload/main/{path_in_repo}"   # reasons/hf.py:145
```
- The rev is the literal string `main`. There is no way to target a branch or PR head from this client.
- The endpoint is the single-file "commit" PUT, not the LFS pre-upload flow (documented in the docstring at `reasons/hf.py:142`). Larger files are therefore pushed through this one endpoint, and whatever size ceiling HF applies to it is the ceiling this client sees.

### 2. The request carries only two headers
```python
req = Request(
    url,
    data=content,
    headers={
        "Authorization": f"Bearer {token}",
        "Content-Type": "application/octet-stream",
    },
    method="PUT",
)                                                                     # reasons/hf.py:148-154
```
- No explicit `Content-Length`, no `Content-Encoding`, no `X-Repo-Commit`, no auth beyond the bearer token.
- `urllib` derives `Content-Length` from `len(data)` when `data` is `bytes`, so HF **sees the true size** and is free to reject on it. The client itself never looks at size.
- The byte payload is produced by `content.encode("utf-8")` at `reasons/api.py:2465`, so "size" here is UTF-8 stream length, not character count — relevant for the publish flow when large JSON networks are serialized.

### 3. The only timeout the client enforces is 60 seconds, and it is a socket timeout
```python
with urlopen(req, timeout=60) as resp:                                # reasons/hf.py:157
```
- This is `urllib`'s per-socket-operation timeout (connect + each blocking read/write window), **not** a wall-clock deadline on the whole upload.
- For a slow link or a large payload, 60s of *no progress on any single socket op* can abort the PUT even if the upload would otherwise finish.
- Critically, a timeout is **not** an `HTTPError`. The handler below only `except HTTPError`, so `socket.timeout` / `urllib.error.URLError` / `TimeoutError` propagate raw out of `upload_file`. Callers do not see the friendly `RuntimeError`.

### 4. Only `401` is special-cased; 413 falls through to the generic wrapper
```python
except HTTPError as e:
    if e.code == 401:
        raise RuntimeError("Authentication failed. ...") from e
    raise RuntimeError(
        f"Failed to upload {path_in_repo} to {parsed_id}: HTTP {e.code}"
    ) from e                                                          # reasons/hf.py:158-167
```
- A `413 Request Entity Too Large` (or a body-size restriction, or a quota error) surfaces as `RuntimeError("Failed to upload network.json to EEM-Hub/x: HTTP 413")` with **no size hint, no retry, no fallback to LFS**. The caller cannot distinguish "file too big" from "server error 500" without parsing the string.
- `4xx` other than `401` (403 scopes, 422 validation, 429 rate-limit) are all collapsed into the same generic error.

### 5. The publish flow never checks size either
- The function around `reasons/api.py:2432` imports `upload_file` and `create_repo` at line 2434, iterates files, and dispatches at line 2465. There is no pre-flight `len(content)` gate, no configurable threshold, no per-file try/except that would let small files succeed while a large one is skipped.
- The tests reinforce the gap: `tests/test_hf_default_org.py:135-138` only asserts that *any* upload failure raises; `tests/test_hf_default_org.py:113-124` asserts URL and auth-header shape. There is **no test** for 413, no test for content size, and no test for the 60s timeout path.

## What this means in practice

| Concern | Who enforces it | What the caller sees on failure |
|---|---|---|
| Max file size | HuggingFace server | `RuntimeError("Failed to upload … HTTP NNN")` |
| Request-body ceiling (JSON or PUT) | HuggingFace server | Same generic `RuntimeError`, code varies (413/422/…) |
| Upload wall time | HF server + `urlopen(timeout=60)` | `TimeoutError`/`URLError` **uncaught** (not the friendly error) |
| Rate limits | HF server | Generic `RuntimeError`, likely HTTP 429 |
| LFS threshold | Not applicable — client always uses the single-file PUT | N/A |

The practical consequence: a `publish` with a very large `network.json` or a slow link can fail in two distinct ways that callers must handle differently — a `RuntimeError` for HTTP-level rejections (including 413), or a raw socket/`URLError` for the 60s timeout case — and the API surface at `reasons/api.py:2465` does not normalize them.

## What is missing from the observations

To state the *actual* HF-enforced numbers you would need to look outside this repo, since the code contains none of them:

1. **The precise size ceiling for `/api/models/{repo}/upload/{rev}/{path}`.** HF's server accepts a body up to its own limit and returns 413 above it; whether it internally promotes to LFS, and the exact threshold, is documented on the HF Hub API reference and changes over time.
2. **Whether the endpoint enforces a per-request timeout server-side** and how HF communicates it (408? 504? silent close?). The client only knows its own 60s socket timeout.
3. **Whether HF returns a structured JSON body in the 413 response** that could be surfaced — the code discards `e.read()` entirely, so even if HF sends `{"error": "..."}`, it is thrown away at `reasons/hf.py:158`.
4. **Whether the publish flow at `reasons/api.py:2432` builds files that can actually exceed that ceiling** — you would need to measure typical `network.json` / `beliefs.md` / `README.md` sizes for large belief networks.

## Topics to Explore

- [file] `reasons/hf.py` — The complete upload/download wrapper; every constraint (auth, URL shape, timeout, error mapping) lives in this 167-line file.
- [function] `reasons/hf.py:upload_file` — The exact `Request` construction and `except HTTPError` handler that determines how 413 and timeouts reach the caller.
- [file] `tests/test_hf_default_org.py` — Shows what upload behavior is actually covered (URL, auth header, generic failure) and confirms size/413/timeout paths are untested.
- [general] HuggingFace Hub upload API reference and LFS protocol — Real server-side size limits and the `/preupload` + S3 multipart flow that this client bypasses.
- [general] `publish-hf-body-size` — Measure real `network.json` sizes produced by the export path at `reasons/api.py:2432` to see if the HF ceiling is even reachable for current belief networks.

## Beliefs

- `upload-file-catches-only-http-error` — The `except` block at `reasons/hf.py:158` handles only `HTTPError`, so `socket.timeout` / `URLError` / `TimeoutError` from the 60s `urlopen` bypass the friendly `RuntimeError`.
- `upload-file-uses-60s-socket-timeout` — `urlopen(req, timeout=60)` at `reasons/hf.py:157` sets a per-socket-operation timeout, not a wall-clock upload deadline.
- `upload-file-hardcodes-main-revision` — The upload URL at `reasons/hf.py:145` embeds the literal `main`, so this client cannot upload to non-default branches.
- `upload-file-413-maps-to-generic-runtime-error` — A 413 response is converted to `RuntimeError("Failed to upload … HTTP 413")` at `reasons/hf.py:163-167` with no size-specific message, retry, or LFS fallback.
- `upload-file-does-no-client-size-check` — Neither `upload_file` (`reasons/hf.py:134`) nor its caller at `reasons/api.py:2465` inspects `len(content)`; size enforcement is entirely delegated to HuggingFace's server.
