---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Why real-world private-repo access often raises a raw `HTTPError` here instead of the friendly `RuntimeError`.

The raw `HTTPError` comes from `download_network`, not from token resolution itself. In `reasons/hf.py`, `download_network` catches `HTTPError` at line 79 but only translates two status codes:

- `401` → friendly `RuntimeError` at `reasons/hf.py:80-84`
- `404` → friendly `RuntimeError` at `reasons/hf.py:85-88`

Everything else falls through to the bare `raise` at `reasons/hf.py:89`, which re-raises the original `urllib.error.HTTPError`. Real-world private/gated HuggingFace repo access commonly produces a status outside that allow-list, especially `403 Forbidden`, or a redirect/CDN response with `403`. Since `403` is not special-cased, it escapes as a raw `HTTPError`.

Token resolution makes this more likely: `_resolve_token` at `reasons/hf.py:14-24` may return no token, a stale `HF_TOKEN`, or a stale cached `~/.cache/huggingface/token`. `download_network` then builds the request with or without an `Authorization` header, and HuggingFace may respond with `403` for a private repo instead of `401` or `404`. The code has no branch for that.

The tests reinforce the gap: `tests/test_hf_default_org.py` mocks statuses such as `409`, `401`, and `500`, but the observed matches do not show a `403` private-repo case. The private-repo path is therefore not explicitly covered. The exact real-world HuggingFace status is not present in the observations, but the mechanism is clear: any `HTTPError` code other than `401` or `404` is re-raised raw at `reasons/hf.py:89`.

## Topics to Explore

- [file] `reasons/hf.py` — Inspect the `download_network` status-code handling and bare `raise`.
- [function] `reasons/hf.py:download_network` — Trace how `HTTPError` codes map to `RuntimeError` versus raw propagation.
- [general] `huggingface-private-repo-status-codes` — Determine which HTTP statuses HuggingFace returns for missing, stale, or unauthorized tokens.
- [file] `tests/test_hf_default_org.py` — Check which `HTTPError` statuses are mocked and whether `403` is absent.
- [function] `reasons/hf.py:_resolve_token` — Understand token fallback order and stale cached-token behavior.

## Beliefs

- `download-network-maps-401-and-404-to-runtimeerror` — `download_network` converts HTTP 401 and 404 into friendly `RuntimeError` messages.
- `download-network-rethrows-unlisted-status-codes` — The bare `raise` at `reasons/hf.py:89` propagates raw `HTTPError` for codes other than 401 and 404.
- `private-repo-auth-errors-can-be-403` — Private or gated HuggingFace repo access can surface as `403 Forbidden`, which `download_network` does not translate.
- `token-resolution-can-send-stale-token` — `_resolve_token` may use `HF_TOKEN` or a cached token file, allowing stale credentials to trigger HTTP errors.
- `tests-do-not-cover-private-repo-403` — Observed tests mock 401, 404, 409, and 500-style failures but do not show an explicit private-repo 403 case.
