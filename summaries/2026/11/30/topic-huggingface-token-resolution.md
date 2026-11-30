---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Compare with `huggingface_hub`'s real resolver, which also honors `HF_TOKEN_PATH` and `HF_HOME`.

## Summary

`reasons/hf.py` does not use `huggingface_hub` at all — the search for `huggingface_hub` returns **0 matches**, and the token recap in `check_huggingface_dependency` confirms it. Instead, `_resolve_token` at `reasons/hf.py:14-24` reimplements only the three most common tiers of HF's token resolution, and hardcodes the final fallback path. That hardcoding is where the divergence from the real `huggingface_hub` resolver shows up.

## The resolver in `reasons/hf.py`

`_resolve_token` (lines 14–24) checks sources in this order:

| Order | Source | Line | Notes |
|---|---|---|---|
| 1 | explicit `token` arg | 15–16 | short-circuits everything |
| 2 | `HF_TOKEN` env var | 17–19 | exact-match env var name |
| 3 | `~/.cache/huggingface/token` | 21–23 | path is **hardcoded**, no env indirection |
| 4 | `None` | 24 | no match → no `Authorization` header |

Its docstring at line 15 captures exactly this contract: `"Resolve HuggingFace token: explicit > HF_TOKEN env > cached file."`

## What `huggingface_hub`'s real resolver adds

`huggingface_hub`'s `get_token()` goes through a superset of the tiers above, most importantly:

- **`HF_TOKEN_PATH`** — if set, this is used as the *full* path to the token file. It short-circuits the `~/.cache/huggingface/token` default.
- **`HF_HOME`** — if set, the default token path becomes `${HF_HOME}/token` (instead of `~/.cache/huggingface/token`). This is how you can relocate the entire HF config tree, including the token, off `$HOME` entirely.
- Precedence is roughly: explicit arg → `HF_TOKEN` → file at `HF_TOKEN_PATH` (if set) → file at `${HF_HOME}/token` (where `HF_HOME` defaults to `~/.cache/huggingface`).
- `HF_HUB_CACHE` / `HUGGINGFACE_HUB_CACHE` appear in the same pattern search but affect the *download/weights* cache, **not** the token path. They are relevant to a "real" cache resolver but not to this specific function; only `HF_HOME` and `HF_TOKEN_PATH` matter here.

## The concrete gap

Line 21 is:

```python
token_path = Path.home() / ".cache" / "huggingface" / "token"
```

That expression equals `${HF_HOME}/token` **only when `HF_HOME` is unset**. In the two cases where a user configured HF non-default, `reasons/hf.py` silently diverges:

1. **User sets `HF_HOME=/srv/hf`** and runs `huggingface-cli login`. Token lands at `/srv/hf/token`. `_resolve_token` looks at `~/.cache/huggingface/token`, finds nothing, returns `None`.
2. **User sets `HF_TOKEN_PATH=/run/secrets/hf_token`** (a common pattern in CI/containers). `_resolve_token` never reads `HF_TOKEN_PATH`, so again returns `None`.

Downstream effect in `download_network` (`reasons/hf.py`, around the `except HTTPError` handler at line ~101):

- With `resolved_token = None` (line ~80), no `Authorization` header is attached.
- The private repo returns `401`, which triggers `RuntimeError("Authentication required … Run 'huggingface-cli login' or pass --token.")`.
- The user **already ran `huggingface-cli login` successfully** — the message is actively misleading and will send them in circles.

`publish_hf` (exercised in `tests/test_hf_default_org.py`) has the same behavior via its token-required path — see `test_no_token_raises` at `tests/test_hf_default_org.py:182`, which deletes only `HF_TOKEN` and patches `Path.home`; it does not cover `HF_HOME` or `HF_TOKEN_PATH`.

## Test coverage today vs. what the real resolver would need

In `tests/test_import_hf.py`, `class TestResolveToken` (lines ~55–80) only covers:

- explicit token wins (line 56)
- `HF_TOKEN` env (line 60)
- cached file via **`patch("reasons.hf.Path.home", ...)`** (line 72)
- `None` when nothing matches (line 77)
- explicit over env (line 80)

There is **no test** for `HF_TOKEN_PATH` or `HF_HOME`. Because the implementation hardcodes the path, those tests pass but only validate the `HF_HOME`-unset branch of the real resolver.

## Sketch of the parity fix

For parity with `huggingface_hub`'s precedence, line 21 would need to become roughly:

```python
token_path = Path(
    os.environ.get("HF_TOKEN_PATH")
    or Path(os.environ.get("HF_HOME", Path.home() / ".cache" / "huggingface")) / "token"
)
```

…with tests that set `HF_HOME` (and clear `Path.home`'s influence) plus a separate test that `HF_TOKEN_PATH` overrides `HF_HOME`.

## Note on what the observations don't show

The observations do not include the `huggingface_hub` source itself, so the comparison above relies on the library's known env var contract (documented in `huggingface_hub.constants` and `huggingface_hub.utils._auth`), not on files in this repo. If you want the exact precedence (`HF_TOKEN_PATH` vs `HF_HOME`, symlink handling, Windows paths), verify against the installed `huggingface_hub` version rather than the description here.

## Topics to Explore

- [file] `reasons/hf.py` — The whole resolver and HTTP client live here; any parity fix must be local to this file since the project has no `huggingface_hub` dependency
- [function] `reasons/hf.py:_resolve_token` — Line 21 is the hardcoded `~/.cache/huggingface/token`; this is the exact spot to add `HF_TOKEN_PATH` / `HF_HOME` handling
- [general] `huggingface-hub-token-precedence` — Confirm the real library's order (`HF_TOKEN` → `HF_TOKEN_PATH` → `$HF_HOME/token`) against the installed version before changing code
- [file] `tests/test_import_hf.py` — `TestResolveToken` (lines ~55–80) needs new cases for `HF_HOME` and `HF_TOKEN_PATH`; current tests only patch `Path.home`
- [general] `auth-error-message-accuracy` — `download_network`'s 401 handler (around `reasons/hf.py:101`) prints "run `huggingface-cli login`" even when the real cause is the resolver missing a custom HF home

## Beliefs

- `reasons-hf-token-resolution-order-is-explicit-env-file` — `_resolve_token` checks explicit arg, then `HF_TOKEN`, then `~/.cache/huggingface/token` (lines 15–23)
- `reasons-hf-ignores-hf-home-and-hf-token-path` — `_resolve_token` never reads `HF_TOKEN_PATH` or `HF_HOME`; line 21 hardcodes the cache path
- `reasons-hf-has-no-huggingface-hub-dependency` — The codebase contains zero references to `huggingface_hub`; token resolution is reimplemented locally
- `reasons-hf-401-message-misleading-when-custom-hf-home` — A 401 from `download_network` reports "run `huggingface-cli login`" even when the user is logged in under a non-default `HF_HOME` or `HF_TOKEN_PATH`
- `reasons-hf-tests-simulate-tokens-via-path-home-patch` — `TestResolveToken` in `tests/test_import_hf.py` fabricates the token file by patching `Path.home`, so it can never exercise `HF_HOME`/`HF_TOKEN_PATH` behavior
