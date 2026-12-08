---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Evaluate whether `HF_TOKEN_PATH`, `HF_HOME`, and legacy `HUGGING_FACE_HUB_TOKEN` should be supported if the manual resolver grows.

## Evaluation: should `HF_TOKEN_PATH`, `HF_HOME`, and `HUGGING_FACE_HUB_TOKEN` be supported?

### Current state of the resolver

The entire HuggingFace credential story lives in one function, `_resolve_token` in `reasons/hf.py:14`:

```python
def _resolve_token(token: str | None = None) -> str | None:
    if token:
        return token
    token = os.environ.get("HF_TOKEN")
    if token:
        return token
    token_path = Path.home() / ".cache" / "huggingface" / "token"
    if token_path.exists():
        return token_path.read_text().strip()
    return None
```

So today the precedence is:

1. Explicit `token` argument (line 16)
2. `HF_TOKEN` environment variable (line 18)
3. Hard-coded cached file `~/.cache/huggingface/token` (line 20)

The grep for `HF_TOKEN_PATH|HF_HOME|HUGGING_FACE_HUB_TOKEN` returned **zero matches** (`grep_env_vars.total_count == 0`). None of the three are read, documented, or tested anywhere in the observed code. The `reasons_lib/hf.py` shim re-exports everything from `reasons.hf`, so any change to `_resolve_token` affects both import paths.

The resolver is the single credential chokepoint:

- `download_network` calls it at `reasons/hf.py:70` before setting the `Authorization` header (`reasons/hf.py:73`).
- `reasons/api.py:2434` imports `_resolve_token` and uses it at `reasons/api.py:2436` to gate `publish_hf`; the resolved value is then passed to `create_repo` (`2444`) and `upload_file` (`2465`).

That matters: extending `_resolve_token` is a localized change that automatically covers pull and publish paths.

### Assessment per variable

#### `HF_TOKEN_PATH` — support it if the resolver grows

`HF_TOKEN_PATH` is the standard way to point at a non-default token file (containers, read-only home directories, CI caches). With the current code it is silently ignored because line 20 hard-codes the path.

- **Cost:** very low; one `os.environ.get("HF_TOKEN_PATH")` branch.
- **Precedence:** below explicit token and below env-var tokens, above the default cache lookup.
- **Behavior to decide:** if `HF_TOKEN_PATH` is set but the file is missing, do you fall through to `~/.cache/...` (what `huggingface_hub` generally does) or fail loudly? The current tests give no guidance.

#### `HUGGING_FACE_HUB_TOKEN` — support it as a deprecated fallback

This is the legacy env var name. The codebase doesn't use it (`grep_env_vars` count 0), so internal breakage is not a concern; the only reason to add it is compatibility with existing user scripts and CI that predate the `HF_TOKEN` rename.

- **Precedence:** below `HF_TOKEN`, above file lookup. This mirrors `huggingface_hub`.
- **Cost:** one extra `os.environ.get`, plus one test.
- A deprecation warning is optional and probably undesirable in tests unless the suite explicitly asserts it.

#### `HF_HOME` — support it, but only to relocate the default token path

`HF_HOME` relocates the HuggingFace cache root. Because the token file is conventionally inside that root, ignoring `HF_HOME` means the manual resolver diverges from user expectations and from the HF CLI. In the current implementation the effect of `HF_HOME` is zero because line 20 hard-codes `Path.home() / ".cache" / "huggingface" / "token"`.

- **Cost:** modest because it touches the path construction and the existing tests.
- **Required updates:** `TestResolveToken.test_cached_file` patches `Path.home` (`tests/test_import_hf.py:67`) and `test_no_token_returns_none` patches `Path.home` to `/nonexistent` (`tests/test_import_hf.py:78`). Both assume the hard-coded cache path. If `HF_HOME` is honored, those tests must also clear `HF_HOME`/`HF_TOKEN_PATH` so host environment doesn't leak in.
- **Interaction:** `HF_TOKEN_PATH` should win over `HF_HOME`, and `HF_HOME` should only affect the default token location, not an explicit token.

### Recommended precedence if the resolver grows

1. Explicit `token` argument (`reasons/hf.py:16`)
2. `HF_TOKEN` (`reasons/hf.py:18`)
3. `HUGGING_FACE_HUB_TOKEN` (legacy fallback)
4. `HF_TOKEN_PATH` file
5. `$HF_HOME/token` if `HF_HOME` is set
6. `~/.cache/huggingface/token` (current default, line 20)
7. `None`

This mirrors `huggingface_hub` closely enough that behavior won't surprise users, while keeping the existing explicit > env > file layering intact.

### Why adding these is safe from an internal-change perspective

- No internal code reads these variables today, so enabling them cannot break existing module behavior.
- All auth flows already funnel through `_resolve_token` (`reasons/hf.py:70` and `reasons/api.py:2436`), and the `reasons_lib/hf.py` shim just re-exports `reasons.hf`.
- The module already has env-var precedent: `resolve_repo_id` in `reasons/hf.py` reads `REASONS_HF_ORG`, so env-based configuration is consistent with existing style.

### What the observations do **not** tell us

- Whether there is actual user demand (no issues, docs, or CI config referencing these vars).
- Whether `huggingface_hub` is a project dependency. `reasons/hf.py` uses raw `urllib.request`, not `huggingface_hub`, but that doesn't prove the package is unavailable. If it is available, delegating to `huggingface_hub.get_token()` instead of reimplementing precedence would be safer and less code.
- What error semantics are desired when `HF_TOKEN_PATH` points to an unreadable file.
- Whether the project has a security policy about reading tokens from arbitrary paths supplied via environment.

### Bottom line

If the manual resolver is going to grow, support all three: `HF_TOKEN_PATH` and `HUGGING_FACE_HUB_TOKEN` are cheap compatibility wins, and `HF_HOME` is worth doing but requires updating the path-sensitive tests in `tests/test_import_hf.py`. If the resolver is intended to remain a minimal three-step fallback, leaving them unsupported is defensible — but then the divergence from HuggingFace tooling should be documented rather than accidental.

## Topics to Explore

- [file] `reasons/hf.py` — Full token resolution, repo ID resolution, and the raw `urllib` HTTP layer; this is where any resolver change lands.
- [function] `reasons/hf.py:_resolve_token` — The exact function to extend; note its current explicit > `HF_TOKEN` > cached-file precedence.
- [file] `tests/test_import_hf.py` — `TestResolveToken` (lines 57–83) is where new env-var test cases and environment-isolation fixes belong.
- [function] `reasons/api.py:publish_hf` — Consumes `_resolve_token` at `reasons/api.py:2436`; confirms resolver changes propagate to publish without touching API code.
- [general] `huggingface-env-var-precedence` — Compare the proposed order against `huggingface_hub` constants (`HF_TOKEN`, `HF_TOKEN_PATH`, `HF_HOME`, legacy `HUGGING_FACE_HUB_TOKEN`) to avoid divergence.

## Beliefs

- `hf-token-resolution-precedence` — `_resolve_token` resolves explicit token, then `HF_TOKEN`, then `~/.cache/huggingface/token`; no other source is consulted (`reasons/hf.py:14`–`24`).
- `hf-env-vars-unimplemented` — `HF_TOKEN_PATH`, `HF_HOME`, and `HUGGING_FACE_HUB_TOKEN` have zero matches in the codebase.
- `hf-resolver-is-single-chokepoint` — `download_network` (`reasons/hf.py:70`) and `publish_hf` (`reasons/api.py:2436`) both obtain tokens exclusively through `_resolve_token`.
- `hf-token-path-is-hardcoded` — The cached-token location is hard-coded at `reasons/hf.py:20`, so `HF_HOME` currently cannot relocate it.
- `hf-tests-assume-default-cache-path` — `test_cached_file` and `test_no_token_returns_none` patch `Path.home` (`tests/test_import_hf.py:67`, `:78`), coupling them to the hard-coded token path.
