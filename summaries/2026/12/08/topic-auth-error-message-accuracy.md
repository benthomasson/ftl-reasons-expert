---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: `download_network`'s 401 handler (around `reasons/hf.py:101`) prints "run `huggingface-cli login`" even when the real cause is the resolver missing a custom HF home

# Why `download_network`'s 401 message is misleading

## The code path, in order

1. `download_network(repo_id, token)` is defined at `reasons/hf.py:57`.
2. It calls `_resolve_token(token)` at `reasons/hf.py:70`.
3. `_resolve_token` (`reasons/hf.py:13-23`) tries, in order:
   - explicit `token` argument → return it
   - `os.environ["HF_TOKEN"]` → return it
   - `Path.home() / ".cache" / "huggingface" / "token"` → return its contents
   - otherwise → `return None` (silently, no logging)
4. Back in `download_network`, the `Authorization` header is added **only if** `resolved_token` is truthy (`reasons/hf.py:71-73`).
5. `urlopen` fires, the server returns 401, the `except HTTPError` block runs, and at `reasons/hf.py:80-84` we get:

```python
if e.code == 401:
    raise RuntimeError(
        f"Authentication required for {parsed_id}. "
        "Run 'huggingface-cli login' or pass --token."
    ) from e
```

> Note on the line reference: the prompt says "around `reasons/hf.py:101`", but the grep observations pin this exact string to **`reasons/hf.py:83`** (the 401 message inside `download_network`). Line 101 is actually inside the `create_repo` payload dict. The same wording also appears in `create_repo` (`reasons/hf.py:124`) and `upload_file` (`reasons/hf.py:162`), and again in the caller `reasons/api.py:2440` — so the misleading advice is actually emitted from four surfaces.

## The root cause: the resolver hard-codes one token location

`_resolve_token` (`reasons/hf.py:13-23`) implements its own token discovery with a single hard-coded path:

```python
token_path = Path.home() / ".cache" / "huggingface" / "token"
```

Real `huggingface_hub` resolves the token file from `HF_TOKEN_PATH`, falling back to `$HF_HOME/token`, and only then to `~/.cache/huggingface/token`. **This module re-implements that logic and drops the `HF_HOME` / `HF_TOKEN_PATH` branches.**

The `grep_hf_home_and_resolver` observation confirms that no symbol anywhere in the codebase mentions `HF_HOME`, `hf_home`, `HUGGINGFACE`, `HF_HUB_CACHE`, or `resolver` — so there is no fallback path hidden elsewhere, and no separate "resolver" module that could compensate. The blind spot is monolithic.

Consequence: a user who runs `huggingface-cli login` with `HF_HOME=/opt/hf` set will have the token written to `/opt/hf/token`. `_resolve_token` only looks in `~/.cache/huggingface/token`, doesn't find it, returns `None`, `download_network` sends no `Authorization` header, the server replies 401, and the handler prints *"Run `huggingface-cli login`"* — advice the user **already followed**.

## Why the 401 handler cannot tell the difference

The handler is downstream of the resolver, so it only sees `HTTPError(401)`. It has no information about:

- whether `_resolve_token` was even asked (it always is)
- whether it returned a value or `None`
- whether a token was supplied but rejected (expired/revoked) vs never attached at all

All of those collapse into one message. The `raise RuntimeError(...) from e` preserves the `HTTPError` as `__cause__`, but no diagnostic is attached about what the resolver tried, so the chained traceback doesn't help either. Worse, `_resolve_token` returns `None` **without logging the path it checked** (`reasons/hf.py:23`), so there's no breadcrumb anywhere in the output telling the user which locations were searched.

## The conflation is also a pre-existing bug beyond `HF_HOME`

Even without `HF_HOME`, the same message is emitted when a token **was** found and attached but the server rejects it (expired, revoked, wrong scope). In that case the advice "run `huggingface-cli login`" is superficially correct but the more actionable line would be "your token was rejected." The handler cannot make that distinction because it doesn't inspect `resolved_token` when constructing the message.

## Test evidence that codifies the blind spot

`tests/test_import_hf.py` `TestResolveToken.test_cached_file` (around `tests/test_import_hf.py:65-73`) is the contract test for the resolver:

```python
token_file = tmp_path / ".cache" / "huggingface" / "token"
...
with patch("reasons.hf.Path.home", return_value=tmp_path):
    assert _resolve_token() == "file-token"
```

It patches `Path.home` — meaning the intended behavior *is* "look under `~/.cache/huggingface`" and nothing else. There is no test for `HF_HOME`, so the resolver's omission is enforced by omission. Likewise, `test_401_raises_auth_error` (`tests/test_import_hf.py:118-122`) only asserts `RuntimeError` matches `"Authentication required"` — it never asserts the *advice* is correct, so the misleading string has no coverage.

## What the fix would touch

- `_resolve_token` (`reasons/hf.py:13`): add `HF_TOKEN_PATH` → `$HF_HOME/token` → `~/.cache/huggingface/token` fallbacks, mirroring `huggingface_hub.constants`.
- The four 401 messages (`reasons/hf.py:83`, `:124`, `:162`, `reasons/api.py:2440`): differentiate "no token found" from "token rejected", or at minimum include the paths that were checked so the user can spot a custom home.
- Tests: add `HF_HOME` cases to `TestResolveToken`, and a test asserting the 401 message mentions the searched paths.

## Topics to Explore

- [file] `reasons/api.py` — Line 2383 calls `download_network`; line 2440 has a parallel (also incomplete) 401 message that needs the same fix.
- [function] `reasons/hf.py:_resolve_token` — The point where `HF_HOME` / `HF_TOKEN_PATH` support must be added; also the place to add diagnostic logging.
- [general] `huggingface-hub-token-resolution` — How upstream `huggingface_hub.constants` computes `HF_HOME` / `HF_TOKEN_PATH` / `HF_HUB_CACHE`; this hand-rolled resolver is missing that logic.
- [file] `tests/test_import_hf.py` — `TestResolveToken` and `TestDownloadNetwork` codify current behavior; the `test_401_raises_auth_error` check only asserts the prefix, not the advice.
- [general] `error-message-contract` — Decide whether 401 exceptions should carry structured context (searched paths, whether a header was sent) instead of a single free-form string.

## Beliefs

- `resolve-token-ignores-hf-home` — `_resolve_token` (`reasons/hf.py:13-23`) only checks `Path.home()/".cache"/"huggingface"/"token"` and never honors `HF_HOME` or `HF_TOKEN_PATH`.
- `hf-home-not-referenced-in-codebase` — A grep for `HF_HOME`, `hf_home`, `HUGGINGFACE`, `HF_HUB_CACHE`, or `resolver` returns zero matches, confirming the custom-home blind spot is not compensated elsewhere.
- `download-network-omits-auth-header-when-token-missing` — The `Authorization` header is only attached when `_resolve_token` returns a truthy value (`reasons/hf.py:71-73`), so a resolver miss is indistinguishable to the server from "user never logged in."
- `401-handler-conflates-token-causes` — The handler at `reasons/hf.py:80-84` emits the same `huggingface-cli login` advice for "no token resolved," "token in custom HF home," and "token present but rejected," because it only inspects `e.code`.
- `resolve-token-returns-none-silently` — `_resolve_token` returns `None` with no logging of the attempted path (`reasons/hf.py:23`), leaving the misleading 401 message as the only user-facing signal.
