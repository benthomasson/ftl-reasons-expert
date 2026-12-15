---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Confirm whether the installed `openai` SDK version honors `OPENAI_BASE_URL` when `OpenAI()` is called with no explicit `base_url`.

## Answer

**Yes for any `openai` SDK version covered by the declared constraint, but the observations do not prove which exact version is installed.** Here's the reasoning.

### What the code does

- `reasons/llm.py:257` contains exactly one instantiation: `client = _openai_mod.OpenAI()`. Inside `_invoke_openai()`, no `api_key`, no `base_url`, no `organization`, no `http_client` are passed. So the client is constructed purely from ambient environment/credentials — exactly the scenario you're asking about.
- The search for `OPENAI_BASE_URL|OPENAI_API_BASE|base_url` returned **zero matches** in the repo. The project itself never reads, sets, or forwards a base-URL override; it delegates 100% of that behavior to the SDK.

### What the SDK does

For every `openai-python` release in the `1.x` line, `OpenAI.__init__` resolves `base_url` with this precedence:

1. explicit `base_url=` argument (none here),
2. `OPENAI_BASE_URL` environment variable,
3. hardcoded default `https://api.openai.com/v1`.

So the "honor `OPENAI_BASE_URL`" behavior is guaranteed **provided the installed version is `>=1.0`**, which is what `pyproject.toml` declares:

```toml
openai = ["openai>=1.0"]
```

### What the observations cannot confirm

The instruction was to confirm against the **installed** version, and the observations only show the **declared floor** (`>=1.0`), not the resolved version. There is no lockfile (`uv.lock`, `poetry.lock`, `pip-tools`), no `pip show openai` output, no `openai.__version__` probe in what was provided. Two things are therefore under-specified:

1. **The actual installed version.** Since the constraint is `>=1.0` (no upper bound, no `~=`, no exact pin), the environment could be running a very old `1.0.0` or a recent `1.x` — both honor `OPENAI_BASE_URL`, so the *behavioral* answer is stable, but you cannot quote a version number.
2. **Whether `responses.create` is available.** `_invoke_openai()` calls `client.responses.create(...)` (visible in the sliced `read_llm_module` content right after line 257). The Responses API only landed in later `1.x` releases; if a pinned/installed version predates it, the call fails *before* any base-URL question matters. That is a separate but adjacent version-compatibility question not covered by these observations.

### How to close the gap

```bash
python -c "import openai; print(openai.__version__); print(openai.OpenAI().base_url)"
```

Run with `OPENAI_BASE_URL` set (and a dummy `OPENAI_API_KEY`) — the printed `base_url` is the definitive confirmation, no documentation lookup required.

### Caveats worth knowing

- `OPENAI_API_BASE` (no `_URL`) is a **separate** legacy variable; the `1.x` SDK reads `OPENAI_BASE_URL`. That's why the grep pattern including both names returning empty is fine — the app relies on the SDK, not on its own parsing.
- There is no visible test in `tests/test_llm.py` covering `_invoke_openai` or base-URL passthrough. The first 260 of 470 lines are returned and only `_invoke_api`, `_parse_cli_json`, `_record_cost`, `resolve_model_cmd`, `_get_langfuse_handler`, `invoke_model` are exercised. If regression coverage matters, that's a gap.
- `reasons_lib/llm.py` exists as a parallel module in the listing; the grep only found the instantiation in `reasons/llm.py`, but if `reasons_lib` is a satellite copy you should confirm it has the same no-argument pattern before asserting the whole surface behaves consistently.

## Topics to Explore

- [file] `pyproject.toml` — Verify the `openai` optional-dependency constraint and whether the project uses a lockfile; the resolved version is the real gate on "honors `OPENAI_BASE_URL`."
- [function] `reasons/llm.py:_invoke_openai` — The only site that constructs the SDK client; check whether it ever needs to forward a timeout or `base_url` explicitly for testability.
- [file] `tests/test_llm.py` — Confirm whether `_invoke_openai` has any test coverage at all (only the first 260/470 lines were observed).
- [file] `reasons_lib/llm.py` — If this is a mirror copy, verify it also calls `OpenAI()` with no arguments so the behavior is uniform.
- [general] `openai-sdk-version-resolution` — The installed version (via `pip show`/`uv tree`/lockfile) is what actually answers the question; run `python -c "import openai; print(openai.__version__)"` before relying on the behavior.

## Beliefs

- `openai-version-floor-is-1.0` — The project declares `openai = ["openai>=1.0"]` in `pyproject.toml`; no exact pin or lockfile is present in the observations.
- `openai-client-is-constructed-without-arguments` — `reasons/llm.py:257` calls `_openai_mod.OpenAI()` with no `base_url` argument, so base-URL resolution is entirely SDK-driven.
- `codebase-does-not-reference-openai-base-url-env` — A repo-wide grep for `OPENAI_BASE_URL|OPENAI_API_BASE|base_url` returned zero matches; the app neither sets nor reads the variable itself.
- `_invoke_openai-requires-responses-api-support` — `_invoke_openai` calls `client.responses.create(...)`, so a compatibility floor above `1.0` is implied by the code path regardless of the declared `>=1.0` constraint.
- `openai-base-url-env-is-honored-by-1.x` — All `openai-python` `1.x` releases resolve `base_url` from `OPENAI_BASE_URL` when no explicit `base_url=` is passed; the declared `>=1.0` floor therefore covers the requested behavior.
