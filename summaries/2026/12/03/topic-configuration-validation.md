---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Decide whether invalid environment configuration should fail fast or fall back to defaults.

# Decision: fail fast for invalid/required config, fall back only for absent optional config

The codebase currently uses a **hybrid, lazy configuration policy**, and that is the right direction: **optional integrations should fall back or disable themselves, but required feature configuration should fail fast when the feature is first used.** The key distinction is:

- **Absent optional env var** → safe default or disable feature.
- **Absent required env var** → fail fast with a clear error.
- **Present but invalid env var** → fail fast, do not silently replace with a default.

This matches the existing pattern in the code, but the code is inconsistent about validating “set but invalid” values because environment reads are scattered rather than centralized.

## What the code currently does

### Fail-fast for required feature config

`reasons/llm.py:_invoke_api` requires `GOOGLE_CLOUD_PROJECT` for `vertex:` models:

```python
project = os.environ.get("GOOGLE_CLOUD_PROJECT")
if not project:
    raise RuntimeError(
        "GOOGLE_CLOUD_PROJECT environment variable is required "
        "for vertex: models"
    )
```

This is the correct behavior: the error is raised only when the Vertex backend is actually selected, not at import time. That avoids failing CLI users who only use `claude` or `gemini`.

Similarly, `reasons/mind_service.py` defaults `MIND_*` env vars to empty strings, then raises when required config is missing:

- lines 15–17: `url`, `agent_id`, `api_key` fall back to `""`
- line 27: `raise RuntimeError(f"Missing required config: {', '.join(missing)}")`

That is effectively fail-fast at the service boundary.

### Safe defaults for optional config

`reasons/llm.py:_get_langfuse_handler` disables tracing when `LANGFUSE_PUBLIC_KEY` is absent:

```python
if not os.environ.get("LANGFUSE_PUBLIC_KEY"):
    return None
```

This is a good optional-feature fallback: Langfuse is not required for core LLM calls.

`reasons/llm.py:_invoke_api` also defaults the Vertex region:

```python
location = os.environ.get("GOOGLE_CLOUD_REGION", "us-east5")
```

`reasons/hf.py:resolve_repo_id` defaults the HuggingFace org:

```python
default_org = os.environ.get("REASONS_HF_ORG", DEFAULT_HF_ORG)
```

with `DEFAULT_HF_ORG = "EEM-Hub"` at line 9.

`reasons/hf.py:_resolve_token` treats `HF_TOKEN` as optional and falls back to the cached HuggingFace token file, then to `None`. If the token is invalid, the failure happens later at the HTTP boundary with an authentication error, not during config parsing.

### Configuration is decentralized

There is no central env/config parsing module. Variables are read directly via `os.environ.get` across:

- `reasons/hf.py`
- `reasons/llm.py`
- `reasons/mcp_server.py`
- `reasons/mind_service.py`
- `reasons/cli.py`
- tests such as `tests/conftest.py` and `tests/test_llm.py`

That makes a global “fail fast at startup” policy risky. A startup validator would force every process to define every optional integration’s env vars, even when that integration is unused.

## Recommendation

Adopt this explicit policy:

1. **Required for selected backend/feature**  
   Fail fast when the feature is invoked. Example: `GOOGLE_CLOUD_PROJECT` for `vertex:` models in `reasons/llm.py`.
2. **Optional with a safe default**  
   Use the default only when the variable is absent. Example: `GOOGLE_CLOUD_REGION` defaulting to `us-east5`.
3. **Optional feature switch**  
   Treat missing or empty as “disabled.” Example: `LANGFUSE_PUBLIC_KEY` disabling Langfuse.
4. **Present but malformed**  
   Fail fast with a clear error naming the env var. This is the main gap: `REASONS_HF_ORG`, `GOOGLE_CLOUD_REGION`, `REASONS_PG_CONNINFO`, and similar values are not centrally validated.
5. **Treat empty string consistently**  
   `os.environ.get("GOOGLE_CLOUD_REGION", "us-east5")` returns `""` if the variable is set to an empty string, not `"us-east5"`. Decide whether empty means “unset” or “invalid,” and apply it consistently.

The practical answer is therefore: **do not globally fall back on invalid configuration, and do not globally fail fast at process startup either.** Fall back only for absent optional values; fail fast at the point where a required value is consumed or where a set value is clearly malformed.

## What is missing from the observations

- No documented environment configuration policy was found in `README.md`, `CLAUDE.md`, or `.claude/skills/reasons/SKILL.md`; the matches are about domain concepts like default premises, not env config.
- The test search for environment behavior returned no matches, although `tests/test_llm.py` does use `patch.dict` for env setup. There is no visible test asserting invalid env behavior.
- Full behavior around `REASONS_DB`, `REASONS_PG_CONNINFO`, and `_invoke_openai` is not fully shown, so those connection/openai credential paths need separate inspection.

## Topics to Explore

- [file] `reasons/llm.py` — Contains the clearest current split between required `GOOGLE_CLOUD_PROJECT` and optional `GOOGLE_CLOUD_REGION`/Langfuse config.
- [function] `reasons/llm.py:_invoke_api` — Shows how required env validation is deferred until a specific model backend is used.
- [file] `reasons/cli.py` — Shows how `REASONS_PG_CONNINFO`, `REASONS_DOMAIN_ID`, and `REASONS_PROJECT_ID` select backend behavior without central validation.
- [file] `tests/test_llm.py` — Patches `os.environ` for model/config tests; good place to add invalid-env coverage.
- [general] `environment-config-policy` — Decide whether to introduce a small config helper that distinguishes absent, empty, and malformed env values.

## Beliefs

- `env-config-is-decentralized` — Environment variables are read directly via `os.environ` across multiple modules rather than through a central config object.
- `vertex-requires-google-cloud-project` — `reasons/llm.py:_invoke_api` raises `RuntimeError` when `GOOGLE_CLOUD_PROJECT` is unset for `vertex:` models.
- `langfuse-key-is-optional` — `reasons/llm.py:_get_langfuse_handler` disables Langfuse and returns `None` when `LANGFUSE_PUBLIC_KEY` is absent.
- `mind-service-missing-config-raises-runtimeerror` — `reasons/mind_service.py` defaults `MIND_*` env vars to empty strings and raises `RuntimeError` if required config remains missing.
- `hf-org-defaults-to-eem-hub` — `reasons/hf.py:resolve_repo_id` uses `EEM-Hub` when `REASONS_HF_ORG` is unset.
