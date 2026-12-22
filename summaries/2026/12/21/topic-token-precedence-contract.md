---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Explicit > env > cached file, with truthiness semantics for empty strings

# Explicit > env > cached file, with truthiness semantics for empty strings

## The pattern in one sentence

Configuration values — especially secrets like the HuggingFace token — are resolved through a fixed fallback chain: an **explicit function argument** beats an **environment variable**, which beats a **cached file on disk**; and each tier's guard is a *truthiness* check, so an empty string counts as "not set" and falls through to the next tier.

## Where it lives in this codebase

The canonical statement is the docstring of the token resolver in `reasons/hf.py` (line 15):

> `"Resolve HuggingFace token: explicit > HF_TOKEN env > cached file."`

The tests reveal the function is `_resolve_token`, taking the explicit token as its first positional argument (`tests/test_import_hf.py:82`: `assert _resolve_token("explicit") == "explicit"`).

A second, **two-tier** variant lives in `reasons/mind_service.py` (line 14):

> `"Resolve service config: explicit params > environment variables."`

The tests show this is `_resolve_config(url=..., agent_id=..., api_key=...)` returning a 3-tuple — note there is *no* cached-file tier here; that tier is specific to secrets that a CLI login persists to disk (`tests/test_mind_service.py:56`).

The same precedence discipline appears in related resolution sites:

- **Org resolution** — `reasons/hf.py:31` documents `(explicit org)` passthrough in repo-spec normalization, and `tests/test_hf_default_org.py:58` (`test_env_var_does_not_affect_explicit_org`) pins that an env default can't clobber an explicit org.
- **Cluster count** — `reasons/cluster.py:80`: computed from belief count *unless* an explicit override is given (explicit > derived value).
- **DB path** — `reasons/mcp_server.py:5` shows `REASONS_DB=/path/to/reasons.db reasons-mcp  # explicit path` — the env var is the "explicit" tier relative to default DB discovery.

## Truthiness semantics for empty strings — the subtle part

The guards in this pattern are truthiness-based (`if value:`), not identity-based (`if value is not None:`). The reconstructed shape (inferred — see gaps below):

```python
def _resolve_token(explicit=None):
    """Resolve HuggingFace token: explicit > HF_TOKEN env > cached file."""
    if explicit:                    # "" is falsy → falls through
        return explicit
    if os.environ.get("HF_TOKEN"):  # truthiness again
        return os.environ["HF_TOKEN"]
    return _read_cached_token()     # persistent credential from prior login
```

Consequences:

1. **`_resolve_token("")` does not return `""`** — the empty string is falsy, so resolution continues to `HF_TOKEN`, then the cached file. `""` and `None` both mean "unset."
2. **Call sites can forward raw input** (argparse, config files, forms) without first normalizing empty strings to `None`.
3. **You cannot explicitly blank out a value** — `""` never wins. For a token that's correct (an empty token is never valid), but it's a real constraint if you ever need "explicitly empty" semantics elsewhere.

## How the tests enforce the precedence

- `tests/test_import_hf.py:60` — `test_explicit_token_wins`
- `tests/test_import_hf.py:80–82` — `test_explicit_over_env`: `_resolve_token("explicit") == "explicit"` *with the env var monkeypatched*
- `tests/test_mind_service.py:54–57` — `test_explicit_overrides_env`: `_resolve_config(url="http://explicit", ...)` → `"http://explicit"`
- `tests/test_hf_default_org.py:58` — `test_env_var_does_not_affect_explicit_org`

## What the observations don't show — treat these searches as faulty

Two grep searches returned **zero matches** and are contradicted by other evidence in the same observation set:

- `env_var_resolution_sites` (`os\.getenv|os\.environ`): 0 matches — yet `reasons/hf.py`'s own docstring names the `HF_TOKEN` env var, and `reasons/llm.py` imports `os` (see `test_strips_claudecode_env` in `tests/test_llm.py`, which patches `os.environ` and asserts `CLAUDECODE` is stripped while `HOME` survives).
- `cached_file_logic` (`cached|cache_path|cache_file`): 0 matches — yet the same docstring names a "cached file" tier.

So the actual `os.environ` call sites and the cache-file read logic were not captured. Missing, and worth pulling directly:

1. The body of `_resolve_token` in `reasons/hf.py` below line 15 — the exact truthiness checks and cache path.
2. The body of `_resolve_config` in `reasons/mind_service.py` below line 14.
3. The test bodies around `tests/test_import_hf.py:60–90` and `tests/test_mind_service.py:39–60` — these will show whether the empty-string edge case is pinned by a dedicated test.

Also: don't look in `reasons_lib/`. Both `reasons_lib/hf.py` and `reasons_lib/llm.py` are three-line backwards-compatibility shims (`from reasons.hf import *`) — all resolution logic lives exclusively in `reasons/hf.py` and `reasons/llm.py`.

## Topics to Explore

- [file] `reasons/hf.py` — The canonical three-tier resolver `_resolve_token`; observations captured only its docstring (line 15), not the implementation defining the truthiness checks and cached-file path.
- [file] `tests/test_import_hf.py` — Bodies of `test_explicit_token_wins` (line 60) and `test_explicit_over_env` (line 80) pin down the precedence and likely the empty-string edge cases.
- [file] `reasons/mind_service.py` — The two-tier variant `_resolve_config` (explicit > env, no cache tier) for url/agent_id/api_key; shows how the pattern generalizes beyond secrets.
- [file] `reasons/mcp_server.py` — Uses the `REASONS_DB` env var as the "explicit path" mechanism (line 5 usage docs); a useful contrast to the token chain's three tiers.
- [general] `hf-token-cache-format` — Where the cached token file lives (typically `~/.cache/huggingface/token`) and how login/logout write it — required to fully understand tier 3.

## Beliefs

- `token-resolution-is-three-tier` — `_resolve_token` in `reasons/hf.py` resolves the HuggingFace token as explicit argument > `HF_TOKEN` env var > cached file, per its docstring at line 15.
- `explicit-param-overrides-env` — When both an explicit parameter and its matching env var are set, the explicit parameter wins; asserted by `test_explicit_over_env` (tests/test_import_hf.py:80) and `test_explicit_overrides_env` (tests/test_mind_service.py:54).
- `empty-string-is-treated-as-unset` — The resolution guards use truthiness, so an explicitly passed empty string falls through to the env var and cached-file tiers rather than winning.
- `mind-service-config-is-two-tier` — `_resolve_config` in `reasons/mind_service.py` resolves url, agent_id, and api_key as explicit > env (no cached-file tier) and returns them as a 3-tuple.
- `reasons-lib-hf-is-a-shim` — `reasons_lib/hf.py` contains no logic; it re-exports `reasons.hf`, so the token-resolution code exists only in `reasons/hf.py`.
