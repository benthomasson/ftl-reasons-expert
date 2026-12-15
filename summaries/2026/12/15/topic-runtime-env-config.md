---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Inspect deployment or runtime environment configuration for `OPENAI_BASE_URL` and any router mapping for `rits/*` model names.

## Findings

The repository does **not** contain any explicit reference to `OPENAI_BASE_URL` or any `rits/*` model mapping.

### 1. `OPENAI_BASE_URL` is not read anywhere in the code

Both searches for `OPENAI_BASE_URL` returned zero matches:

- `search_openai_base_url_py`: 0 matches in Python files
- `search_openai_base_url_all`: 0 matches across the repository

The only OpenAI integration is in `reasons/llm.py`, specifically `_invoke_openai`. That function constructs the client as:

```python
client = _openai_mod.OpenAI()
```

It does **not** pass `base_url=` or read `os.environ["OPENAI_BASE_URL"]`. Therefore, any `OPENAI_BASE_URL` behavior would have to come from the OpenAI Python SDK's own environment-variable resolution when `OpenAI()` is constructed without an explicit base URL. That behavior is external to this codebase and should be verified against the installed `openai` SDK version.

`reasons_lib/llm.py` is only a backwards-compatibility shim:

```python
from reasons.llm import *
```

so it contributes no additional configuration.

### 2. There is no `rits/*` model router mapping

The search for `rits/` returned zero matches. There is also no model-map/config symbol such as `MODEL_MAP` or `model_map`; the only matches for router-like terms are unrelated test strings around `routing-table` and `agent-a:knows-routing` in `tests/test_derive.py`.

Model dispatch is implemented directly in `reasons/llm.py`:

- `resolve_model_cmd(model)` handles CLI-style models:
  - exact names in `MODEL_COMMANDS` (`claude`, `gemini`)
  - `claude:<model>`
  - `gemini:<model>`
  - `ollama:<model>`
  - explicitly rejects `openai:<model>` with `ValueError`, directing it to the API path
  - otherwise raises `ValueError(f"Unknown model: ...")`
- `invoke_model(prompt, model, timeout)` routes:
  - `api:*` and `vertex:*` to `_invoke_api`
  - `openai:*` to `_invoke_openai`
  - everything else to `resolve_model_cmd`

`_invoke_openai` strips the prefix and passes the remainder as the API model id:

```python
openai_model = model.split(":", 1)[1]
client = _openai_mod.OpenAI()
response = client.responses.create(
    model=openai_model,
    input=prompt,
    timeout=timeout,
)
```

Consequences for `rits/*`:

- A bare model name like `rits/...` would **not** match any dispatch branch. It would fall through to `resolve_model_cmd` and raise `ValueError` as an unknown model.
- A model name like `openai:rits/...` would be accepted by dispatch, split to `rits/...`, and sent as the literal `model` value to the OpenAI Responses API. No translation or mapping occurs in this repository.
- Any mapping from `rits/...` to an actual provider endpoint/model would therefore have to live in an external router, gateway, or environment layer — not in this codebase.

### 3. Environment configuration is not documented or committed here

- `search_readme_env_docs` found **no matches** for `OPENAI_BASE_URL`, `rits/`, `router`, or `routing` in README/environment documentation.
- `.github/workflows` contains only `tests.yml`. It was listed but not read, so it is the most plausible in-repo place where runtime environment variables could be set for CI.
- No deployment manifests (Dockerfile, Kubernetes manifests, `docker-compose`, `.env` files, Helm charts) were included in the observations.

### What is missing

To fully inspect deployment/runtime configuration, these artifacts still need to be checked:

- `.github/workflows/tests.yml` for CI-level `OPENAI_BASE_URL`
- container/deployment files such as `Dockerfile`, `docker-compose.yml`, Kubernetes manifests, Helm values, or Terraform
- `.env`, `.env.example`, or secrets configuration
- the installed `openai` SDK version, to confirm `OpenAI()` honors `OPENAI_BASE_URL`
- any external API gateway or LiteLLM-style router that maps `rits/*` to provider endpoints

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only CI workflow; check whether it injects `OPENAI_BASE_URL` or test model aliases.
- [function] `reasons/llm.py:_invoke_openai` — Shows the OpenAI client construction and confirms no explicit `base_url` is passed.
- [function] `reasons/llm.py:invoke_model` — Central model dispatch point where `rits/*` would either be routed or rejected.
- [general] `deployment-env-config` — Search for Dockerfiles, compose files, Kubernetes manifests, and `.env` files that may define `OPENAI_BASE_URL`.
- [general] `rits-model-routing` — Look outside this repository for an API gateway or router that maps `rits/*` model names to provider-specific endpoints.

## Beliefs

- `openai-client-relies-on-sdk-env-resolution` — `_invoke_openai` constructs `OpenAI()` without an explicit `base_url`, so `OPENAI_BASE_URL` can only take effect through the OpenAI SDK's external environment handling.
- `rits-prefix-has-no-router-mapping` — No code in the repository recognizes `rits/` model names; dispatch only handles `api:`, `vertex:`, `openai:`, `claude`, `gemini`, and `ollama`.
- `openai-prefix-extracts-model-after-first-colon` — `openai:<model>` models have their prefix stripped with `split(":", 1)[1]`, and the remainder is sent verbatim as the OpenAI model id.
- `unknown-model-raises-valueerror` — A bare `rits/...` model name reaches `resolve_model_cmd` and raises `ValueError` because it matches no supported prefix or named model.
- `env-config-is-external-to-repo` — `OPENAI_BASE_URL` and `rits/` do not appear in Python code, README documentation, or searches, so any such configuration must reside in deployment/runtime environment files not included in the observations.
