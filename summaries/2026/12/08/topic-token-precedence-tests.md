---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: The missing test that env does *not* override an explicit token and *does* override the cached file; worth adding to lock in the contract.

## Explanation

The contract is implemented in `reasons/hf.py:_resolve_token` at **`reasons/hf.py:14-23`**:

- **Explicit token first** — `if token: return token` (`reasons/hf.py:16-17`)
- **Then `HF_TOKEN`** — `os.environ.get("HF_TOKEN")` and return if truthy (`reasons/hf.py:18-20`)
- **Then cached file** — `Path.home() / ".cache" / "huggingface" / "token"`, returning stripped file contents if it exists (`reasons/hf.py:21-23`)

So the precedence is exactly:

```text
explicit token > HF_TOKEN env var > ~/.cache/huggingface/token
```

That contract is then consumed by `download_network` at **`reasons/hf.py:70-73`**, which calls `_resolve_token(token)` and only adds the `Authorization` header when the resolved token is truthy.

The missing tests are important because the observations show **no existing test coverage for `_resolve_token`**. The only test file shown is `tests/test_network_cache.py`, which covers `_with_network` and network caching, not HuggingFace token resolution. The observation `find_env_lookups_in_network` also confirms `reasons/network.py` contains no `HF_TOKEN` / `os.environ` lookups, so token precedence belongs entirely to `reasons/hf.py`.

A test that locks the contract should cover at least these two cases:

1. **Explicit token wins over both env and cached file**
   - Set `HF_TOKEN=env-token`
   - Create a cached token file containing `cached-token`
   - Call `_resolve_token("explicit-token")`
   - Assert the result is `"explicit-token"`

2. **`HF_TOKEN` wins over the cached file**
   - Set `HF_TOKEN=env-token`
   - Create a cached token file containing `cached-token`
   - Call `_resolve_token()` with no explicit token
   - Assert the result is `"env-token"`

A good optional third case is the fallback:

3. **Cached file is used only when no explicit token and no `HF_TOKEN` are present**
   - Delete `HF_TOKEN`
   - Create cached file with `"cached-token\n"`
   - Assert `_resolve_token() == "cached-token"` because line 23 calls `.strip()`

Test isolation matters because the implementation reads the real `Path.home()` at **`reasons/hf.py:21`**. A test should monkeypatch `Path.home()` or set a temporary `HOME`, and should use `monkeypatch.setenv` / `monkeypatch.delenv` rather than modifying the developer environment.

One subtlety: the implementation uses truthiness (`if token:` at **`reasons/hf.py:16`** and `if token:` at **`reasons/hf.py:19`**). Use a non-empty explicit token in the test. An empty explicit string would fall through to `HF_TOKEN` under the current code, so if empty-string-is-explicit is intended, that is a separate contract question.

The observations do not show an existing `tests/test_hf.py` or similar HF-token test module, so the exact file to modify is unknown. The test should be added to the HuggingFace test module if one exists, or a new `tests/test_hf.py`.

## Topics to Explore

- [file] `reasons/hf.py` — Contains the full token precedence implementation at `_resolve_token` and its use in `download_network`
- [function] `reasons/hf.py:_resolve_token` — The function under test; explicit token, `HF_TOKEN`, and cached-file fallback all live here
- [function] `reasons/hf.py:download_network` — Shows how the resolved token becomes an `Authorization: Bearer ...` header
- [general] `token-precedence-contract` — Explicit > env > cached file, with truthiness semantics for empty strings
- [general] `test-isolation-for-home-and-env` — How to safely isolate `Path.home()` and `HF_TOKEN` so tests do not read or modify real credentials

## Beliefs

- `hf-token-precedence-is-explicit-over-env-over-cached-file` — `_resolve_token` returns a truthy explicit token before checking `HF_TOKEN` or the cached token file (`reasons/hf.py:16-23`).
- `hf-token-env-overrides-cached-file` — When no explicit token is given and `HF_TOKEN` is set, `_resolve_token` returns the env value before reading `~/.cache/huggingface/token` (`reasons/hf.py:18-23`).
- `hf-token-cached-file-is-fallback` — With no explicit token and no `HF_TOKEN`, `_resolve_token` returns the stripped contents of `Path.home()/".cache"/"huggingface"/"token"` if it exists (`reasons/hf.py:21-23`).
- `download-network-uses-resolved-token` — `download_network` calls `_resolve_token(token)` and sets the Authorization header only when the resolved value is truthy (`reasons/hf.py:70-73`).
- `network-module-does-not-resolve-hf-tokens` — `reasons/network.py` contains no `HF_TOKEN` or `os.environ` lookups; HuggingFace token resolution is isolated in `reasons/hf.py`.
