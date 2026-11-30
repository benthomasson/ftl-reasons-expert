---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Why explicit > env > cached file is the convention (explicit overrides for tests/CI; env for containers; file for interactive logins).

# Why `explicit > env > cached file` (and why it maps to tests/CI > containers > interactive logins)

## Direct evidence in the code

The convention is documented and implemented in one place most explicitly:

- **`reasons/hf.py:15`** — docstring: `"""Resolve HuggingFace token: explicit > HF_TOKEN env > cached file."""`
- **`reasons/hf.py:14-24`** — `_resolve_token(token)` implements it literally:
  1. `if token: return token` (explicit argument from caller / CLI flag)
  2. `os.environ.get("HF_TOKEN")` (process env)
  3. `Path.home() / ".cache" / "huggingface" / "token"` (interactive-login artifact)
  4. `return None`

The same tiering appears, in reduced form, elsewhere:

- **`reasons/mind_service.py:14`** — `"""Resolve service config: explicit params > environment variables."""` (two tiers, because there is no per-user cached file for service config).
- **`reasons/hf.py:31 & 40-43`** — `resolve_repo_id` uses explicit org if the `repo_id` contains `/`, otherwise `REASONS_HF_ORG` env, otherwise the `EEM-Hub` default. So even inside one file, the same specificity ladder is applied to `org` as to `token`.
- **`reasons/cli.py:3490`** — `--prompt-template` help text: `Custom prompt template file (overrides built-in DERIVE_PROMPT)` — an explicit CLI flag beats the baked-in default, the same shape of override.

Groovy counterpart tests confirm this is a contract, not an accident:

- **`tests/test_hf_default_org.py:54`** — `test_env_var_override`
- **`tests/test_hf_default_org.py:58`** — `test_env_var_does_not_affect_explicit_org`
- **`tests/test_hf_default_org.py:166`** — `test_explicit_org`

The second test is the most telling: it exists specifically to *pin down* that env must not override explicit input. The suite protects the ordering.

## Why this ordering — mapped to the three scenarios

### 1. Explicit (highest) — for tests and CI

Tests and CI run in a shared, ambient environment (a developer's machine, a GitHub Actions runner). If they cannot pin credentials/config at the *call site*, they will silently pick up whatever `HF_TOKEN` or `~/.cache/huggingface/token` happens to exist. That makes test outcomes non-deterministic and can leak a real login into test runs (accidentally authenticating as the developer under test).

Putting explicit at the top means:

- `download_network(repo_id, token="test-fixture-token")` is fully reproducible — nothing outside the call can influence it.
- `test_env_var_does_not_affect_explicit_org` codifies this: a stray `REASONS_HF_ORG` in the environment cannot override a `repo_id` that already carries an org.
- CI can inject a *scoped* token via explicit argument (e.g. a short-lived repo token) even if the runner also happens to have a broad `HF_TOKEN`.

The principle is **specificity**: the value chosen closest to the invocation point is the most intentional, and therefore should not be shadowed by less-specific ambient state.

### 2. Env (middle) — for containers and orchestrated deployments

Containers generally do **not** have `~/.cache/huggingface/token` — that file is created by an interactive `huggingface-cli login`, which is a human action, not a build step. If `_resolve_token` fell back to the cached file before env, then in a container you'd have *no* credential at all (the file doesn't exist), or, worse, you'd inherit a stale one that was accidentally baked into the image.

Env also lets the orchestrator (Docker, Kubernetes, a CI runner) set the credential at the process boundary without changing code, and it lets the deployment override any inherited developer state:

- `HF_TOKEN` as env is the standard in the Hugging Face ecosystem and in most container base images.
- `GOOGLE_CLOUD_PROJECT` / `GOOGLE_CLOUD_REGION` in **`reasons/llm.py`** (`_invoke_api`) work the same way: the deployment declares its own project in env, and `location` defaults to `us-east5` if `GOOGLE_CLOUD_REGION` isn't set — env with a safe default.
- Similarly `LANGFUSE_PUBLIC_KEY` in `_get_langfuse_handler` is opt-in via env; absence means "no tracing," not "trace as whoever is logged in."

Env is above the cached file because it is set *by the deployment* (a lower-scope, more intentional actor than "whatever the user's shell happens to have"), but below explicit because a caller must always retain the ability to say "use this and nothing else" (test pinning, per-call token).

### 3. Cached file (lowest) — for interactive logins

`~/.cache/huggingface/token` is created by `huggingface-cli login` and represents the *user's default identity on this machine*. It's the natural fallback for interactive sessions (running `reasons` at a prompt, no flags set), but it's a terrible override for anything more explicit:

- It's per-user and per-machine — bad for reproducibility.
- It's stale-prone — a user who ran `login` months ago probably doesn't remember what identity is cached.
- Its existence should be a *convenience*, not a *constraint*. If a caller passes `token="..."` or sets `HF_TOKEN=...`, they clearly intend to be someone/something else.

So it sits last, in exactly the slot that the interactive `huggingface-cli` workflow needs (no explicit arg, no env → use cached login), while being preempted by anything with more intentional scope.

## One subtle detail worth flagging

`_resolve_token` uses **truthiness**, not `is not None`:

```python
if token:            # empty string → falls through
    return token
token = os.environ.get("HF_TOKEN")   # "" → falls through
if token:
    return token
```

That means `token="", HF_TOKEN=""` both collapse to "not specified" and the cached file is used — which is probably the intended ergonomics (an empty env var in Docker is common). If you ever *intended* "explicit empty = disable auth," this is the line that would need changing.

## Where the code is silent / what's not shown

- **No test in the observations exercises the full three-tier `_resolve_token` ordering**, particularly **env > cached file**. `tests/test_hf_default_org.py` covers env-vs-explicit for the *org*, not the *token*. If you want the contract locked in, that test is the gap.
- **The gatherer's `env_reads_reasons` and `cache_token_credential_reasons` showed 0 matches**, which contradicts the file contents below them (`reasons/llm.py` has `os.environ.get(...)` calls; `reasons/hf.py` reads `~/.cache/huggingface/token`). Treat those metrics as unreliable for this question; the `read_hf_config` / `read_llm_config` dumps are the authoritative evidence.
- **`reasons/mind_service.py`'s two-tier precedence has no cached-file tier** — because service config isn't per-user. It's the same shape of reasoning at a smaller scale, and a good sanity check that the pattern is "specificity ladder," not "always three tiers."

## Topics to Explore

- [function] `reasons/hf.py:_resolve_token` — The canonical three-tier precedence implementation; check truthiness edge cases (empty string env).
- [file] `reasons/hf.py` — See where `_resolve_token` is called (e.g. `download_network`) and how explicit `token` propagates from CLI flags vs. call sites.
- [file] `tests/test_hf_default_org.py` — Shows the suite already contains the explicit-vs-env override tests; use these as a template for adding token-precedence tests.
- [general] `token-precedence-tests` — The missing test that env does *not* override an explicit token and *does* override the cached file; worth adding to lock in the contract.
- [function] `reasons/llm.py:_invoke_api` — Contrast with `reasons/hf.py`: config here is env-only (`GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_REGION`) with a hard-coded default, illustrating the two-tier variant.

## Beliefs

- `hf-resolve-token-precedence` — `_resolve_token` in `reasons/hf.py` returns explicit arg first, then `HF_TOKEN` env, then `~/.cache/huggingface/token`, and only then `None`.
- `hf-token-explicit-shadows-env` — Passing a non-empty `token` argument to `download_network` prevents `HF_TOKEN` and the cached file from being consulted.
- `hf-token-empty-value-falls-through` — `_resolve_token` treats empty-string `token` and `HF_TOKEN` as unset because it uses truthiness checks, not `is not None`.
- `mind-service-config-precedence` — `reasons/mind_service.py` documents service config precedence as explicit params > environment variables, with no cached-file tier.
- `hf-org-default-falls-to-env` — `resolve_repo_id` uses an explicit `org` in the `repo_id` if present, otherwise `REASONS_HF_ORG` env, otherwise the hard-coded `EEM-Hub`.
- `llm-config-env-only` — `reasons/llm.py` reads `LANGFUSE_PUBLIC_KEY`, `GOOGLE_CLOUD_PROJECT`, and `GOOGLE_CLOUD_REGION` from `os.environ` only, without an explicit-parameter override path.
- `hf-env-not-override-explicit-tested` — `tests/test_hf_default_org.py:58` (`test_env_var_does_not_affect_explicit_org`) enforces that `REASONS_HF_ORG` does not override an explicit org.
