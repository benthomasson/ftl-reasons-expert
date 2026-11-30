---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Understand the Hub single-file upload endpoint, branch/path semantics, size limits, and authentication behavior.

# Hub Single-File Upload: Endpoint, Branch/Path, Size, and Auth

## Where the upload lives

The single-file upload is implemented once, in `reasons/hf.py:134` (`upload_file`), and is used only by `reasons/api.py:2465` inside the `publish_hf` flow (imported at `reasons/api.py:2434`). The docstring calls this "the HuggingFace Hub upload API (single-file upload via PUT)." All observations below are from that one function and its neighbors (`resolve_repo_id`, `create_repo`, `_resolve_token`).

## Endpoint shape

`upload_file` sends:

```
PUT https://huggingface.co/api/models/{org}/{repo}/upload/main/{path_in_repo}
```

- Method: `PUT` (`method="PUT"` on the `Request`).
- Body: the raw `content: bytes` passed in (`data=content`).
- `Content-Type: application/octet-stream`.
- Timeout: `urlopen(req, timeout=60)` — 60 seconds per upload.
- The test at `tests/test_hf_default_org.py:115` confirms the exact URL: `https://huggingface.co/api/models/EEM-Hub/test-eem/upload/main/network.json`, method `PUT`, body as supplied.

The response body is read via `resp.read()` but otherwise discarded. Return value is `None`.

## Branch semantics

The branch is **hardcoded**: the URL segment `/upload/main/` is a literal string. There is no `revision` or `branch` parameter on `upload_file`, and no code path reaches any other branch. Consequently:

- Every upload lands on `main` (subject to server behavior for creating that ref).
- `publish_hf` therefore always overwrites `main`.
- The tests confirm this assumption (`test_uploads_to_correct_url`).

If you ever need to publish to a branch or a PR revision, this module does not support it.

## Path-in-repo semantics

`path_in_repo` is interpolated raw into the URL:

```python
url = f"{HF_BASE}/api/models/{parsed_id}/upload/main/{path_in_repo}"
```

Notable consequences:

- **Slashes are preserved** — a value like `subdir/network.json` becomes a nested path (no local joining, no `posixpath` handling).
- **No URL encoding** is applied. Spaces, `#`, `?`, `%`, and other reserved characters in `path_in_repo` would corrupt the URL rather than being escaped. This matters if callers ever accept user-controlled filenames.
- **No sanitization** is applied locally — `..` segments aren't stripped, but the HF server is the effective authority on what's valid.
- **`repo_id` resolution happens before path handling** via `resolve_repo_id` (`hf.py:32`): bare names become `EEM-Hub/<name>` (overridable by `REASONS_HF_ORG`), full HF URLs are parsed, explicit `org/repo` is passed through, and non-HF URLs raise `ValueError`.

## Size limits

There is **no client-side size limit**. The search for `MAX_\*SIZE`, `Content-Length`, `413`, `too large`, etc. returned zero matches, and reading `upload_file` confirms:

- No pre-check on `len(content)`.
- No manual `Content-Length` header (urllib sets it implicitly from `data=content`).
- No chunking/streaming — the whole payload is in memory as a `bytes` object before `urlopen` is called.
- No retry or backoff; a `413` or `5xx` surfaces as a single `RuntimeError`.

That means the effective size ceiling is (a) whatever HuggingFace's server enforces for `POST .../upload/{rev}/{path}`, and (b) RAM + the 60s timeout on the caller side. If you're uploading large `network.json` files, the 60-second timeout is a more likely first failure than memory.

## Authentication behavior

Two layers:

1. **Token acquisition** — `_resolve_token(token=None)` in `hf.py:13` tries: explicit argument → `HF_TOKEN` env var → `~/.cache/huggingface/token`. `download_network` uses this. **`upload_file` does not** — it takes `token: str` as a required positional argument. Resolution happens upstream in `publish_hf` (`reasons/api.py` around 2434–2465, which imports `_resolve_token`), and per `test_no_token_raises` (`tests/test_hf_default_org.py`) `publish_hf` raises a `RuntimeError` matching `"token required"` when none is found.

2. **Wire format** — the token is sent as `Authorization: Bearer {token}`. `test_auth_header` confirms header value `"Bearer my-token"`.

3. **Error handling** — a `401` from the upload endpoint is converted into `RuntimeError("Authentication failed. Run 'huggingface-cli login' or pass --token.")`. Any other HTTP error becomes `RuntimeError(f"Failed to upload {path_in_repo} to {parsed_id}: HTTP {code}")`. Note that unlike `create_repo` (`hf.py:~95`), `upload_file` treats `409 Conflict` as a plain failure — it does not special-case it.

4. **No unauthenticated path** — there's no anonymous/public-repo upload branch. Even a public repo must supply a token for the upload endpoint.

## Gaps in the observations

- The provided searches for `upload_file|...|path_in_repo|revision|branch|repo_id` and for `Authorization|Bearer|HF_TOKEN|token|auth` both returned **0 matches** even though those tokens clearly appear in `reasons/hf.py`. Treat the "no matches" results as tooling noise, not as evidence of absence — I relied on the file contents rather than the searches for those concerns.
- The full body of `publish_hf` (`reasons/api.py`, around lines 2434–2470) is not shown. The tests imply it does `create_repo` + three `upload_file` calls (`network.json`, `beliefs.md`, `README.md`), and there is a "token required" guard somewhere in that block, but the exact text of that guard is inferred, not read.

## Topics to Explore

- [function] `reasons/api.py:publish_hf` — Orchestrates the whole publish flow: token resolution, `create_repo`, then three `upload_file` calls; where the "token required" guard lives.
- [function] `reasons/hf.py:resolve_repo_id` — Default-org, URL, and explicit-org resolution rules that feed every upstream upload.
- [function] `reasons/hf.py:_resolve_token` — Three-tier token resolution order (explicit → `HF_TOKEN` → cached file) and where it is *not* used (`upload_file`).
- [general] `huggingface-hub-upload-server-limits` — The real size/timeout/413 behavior enforced by HuggingFace's `/api/models/{repo}/upload/{rev}/{path}` endpoint, since the client does no checks.
- [general] `url-encoding-path-in-repo` — Whether `path_in_repo` should be percent-encoded before interpolation; currently raw, which can break for spaces or reserved characters.

## Beliefs

- `upload-endpoint-hardcodes-main` — The upload URL literally contains `/upload/main/`, so there is no way to target a non-`main` branch through `upload_file`.
- `upload-endpoint-uses-put-with-bearer-auth` — `upload_file` sends HTTP `PUT` with `Authorization: Bearer {token}` and `Content-Type: application/octet-stream`.
- `upload-file-requires-explicit-token` — `upload_file` takes `token: str` as a required positional; token auto-resolution via `_resolve_token` happens in the caller (`publish_hf`), not inside `upload_file`.
- `upload-file-no-client-size-limit` — No size check, explicit `Content-Length`, chunking, or retry exists; the entire `content` bytes are held in memory and sent under a 60-second timeout.
- `upload-401-causes-authentication-runtime-error` — A `401` from the upload endpoint is translated to `RuntimeError("Authentication failed. Run 'huggingface-cli login' or pass --token.")`; other HTTP errors become `RuntimeError("Failed to upload ...: HTTP {code}")`.
- `path-in-repo-inserted-without-url-encoding` — `path_in_repo` is interpolated raw into the URL, so slashes act as nested-path separators but reserved/whitespace characters are not escaped.
