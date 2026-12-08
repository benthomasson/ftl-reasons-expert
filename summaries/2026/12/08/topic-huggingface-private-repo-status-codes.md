---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Determine which HTTP statuses HuggingFace returns for missing, stale, or unauthorized tokens.

## HTTP status handling for HuggingFace tokens

The code does **not** distinguish between “missing”, “stale/expired”, and “unauthorized” tokens at the HTTP-status level. It treats token/authentication failures as **401** in every HuggingFace call path. Missing tokens are client-side only: `_resolve_token()` returns `None`, and `download_network()` simply omits the `Authorization` header.

### Status mapping in this codebase

| Situation | Code behavior | HTTP status handled | Result |
|---|---|---:|---|
| No token, public repo | `_resolve_token()` returns `None`; no `Authorization` header | n/a / 200 | Request proceeds anonymously |
| No token, private/gated repo | No `Authorization` header | **401** | `download_network()` raises `RuntimeError("Authentication required ...")` |
| Invalid / expired / stale token | Token is sent as `Bearer <token>` | **401** | Same auth error path as unauthorized token |
| Missing repo or `network.json` | Normal download URL | **404** | `download_network()` raises `RuntimeError("Repository or file not found ...")` |
| Repo already exists during create | `POST /api/repos/create` | **409** | `create_repo()` silently succeeds |
| Unauthorized create/upload | Bearer token rejected | **401** | `create_repo()` / `upload_file()` raise `RuntimeError("Authentication failed ...")` |

### Where this is implemented

- `reasons/hf.py:14-23` — `_resolve_token()` resolves explicit token → `HF_TOKEN` → `~/.cache/huggingface/token` → `None`. It does not validate whether the token is stale or expired.
- `reasons/hf.py:55-88` — `download_network()`:
  - line 80: handles **401** as authentication required
  - line 85: handles **404** as repository/file not found
- `reasons/hf.py:90-128` — `create_repo()`:
  - line 119: handles **409** as “repo already exists”
  - line 122: handles **401** as authentication failed
- `reasons/hf.py:130-165` — `upload_file()`:
  - line 160: handles **401** as authentication failed
  - lines 163-165: wraps all other HTTP errors as generic `HTTP {code}` failures

### Important limitation

There is **no explicit handling for 403 Forbidden**, and there is **no special handling for stale/expired tokens**. The code assumes HuggingFace returns **401** for anything token-related. The search results for `stale` are unrelated belief-network metadata, not HuggingFace token staleness.

So the codebase’s contract is:

- **401** → authentication/token problem
- **404** → missing repo/file
- **409** → repo already exists during create

The observations are insufficient to prove what HuggingFace actually returns specifically for a **stale/expired** token. To confirm that, you would need an integration test against HuggingFace with an expired token or HuggingFace API documentation. The current tests only cover **401** for unauthorized/auth-required cases and **404** for missing repos/files.

## Topics to Explore

- [function] `reasons/hf.py:download_network` — Shows the 401/404 mapping and token-header construction
- [function] `reasons/hf.py:_resolve_token` — Documents token precedence and the lack of stale-token validation
- [file] `tests/test_import_hf.py` — Tests confirm 401 and 404 behavior for downloads
- [file] `tests/test_hf_default_org.py` — Tests confirm 401/409 behavior for create/upload paths
- [general] `huggingface-token-error-semantics` — Would need external HF API docs or live integration tests to determine actual stale-token status

## Beliefs

- `download-network-maps-401-to-auth-required` — `download_network()` raises `RuntimeError` mentioning authentication when HuggingFace returns 401.
- `download-network-maps-404-to-not-found` — `download_network()` raises `RuntimeError` mentioning repository/file not found when HuggingFace returns 404.
- `create-repo-maps-409-to-already-exists` — `create_repo()` ignores HTTP 409 and treats the repo as already existing.
- `upload-file-maps-401-to-auth-failed` — `upload_file()` raises `RuntimeError` mentioning authentication failed on HTTP 401.
- `no-explicit-403-handling` — The HuggingFace client code has no dedicated handling for HTTP 403 Forbidden.
