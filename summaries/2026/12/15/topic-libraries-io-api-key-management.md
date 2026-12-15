---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-15
---

# Topic: Where a secret/config would live, and why the current `pyproject.toml` has no `[tool.*]` section to hold it.

## Where secrets live in this codebase

There is no single "config file" holding secrets. Every credential and environment-specific setting is read **at the call site** via `os.environ.get(...)`, with explicit arguments taking priority and (for HuggingFace) a cached-credential file fallback.

Concrete entry points from the observations:

| What | Where it's read | Fallback order |
|---|---|---|
| HuggingFace token | `reasons/hf.py:18` (`_resolve_token`) | explicit `token` arg → `HF_TOKEN` env → `~/.cache/huggingface/token` (`hf.py:23–24`) |
| HuggingFace default org | `reasons/hf.py:45` | `REASONS_HF_ORG` env → hard-coded `DEFAULT_HF_ORG = "EEM-Hub"` (`hf.py:11`) |
| Langfuse tracing key | `reasons/llm.py:164` | presence of `LANGFUSE_PUBLIC_KEY` enables the callback handler |
| Google Cloud (Vertex) | `reasons/llm.py:219` and `:225` | `GOOGLE_CLOUD_PROJECT` is required; `GOOGLE_CLOUD_REGION` defaults to `us-east5` |
| Mind service | `reasons/mind_service.py:15–17` | `MIND_SERVICE_URL`, `MIND_AGENT_ID`, `MIND_API_KEY` env, or `--api-key` CLI flag |
| Postgres / DB | `reasons/mcp_server.py:32–33` | `REASONS_DB` env |

CLI flags can also override: e.g. `reasons/api.py:2440` tells the user to “Run 'huggingface-cli login', set HF_TOKEN, or pass --token.” That is the whole config story — **`.env`-style environment variables, CLI flags, or tool-managed credential caches**, never `pyproject.toml`.

## Why `pyproject.toml` doesn't hold them

The premise needs a small correction first: `pyproject.toml` *does* contain `[tool.*]` sections today —

```toml
[tool.setuptools]
packages = ["reasons", "reasons_lib"]

[tool.pytest.ini_options]
testpaths = ["tests"]
```

What it does *not* contain is a `[tool.reasons]` (or similar) section for application configuration or secrets. That's because of three structural facts:

1. **`pyproject.toml` is tracked source, not a runtime credential store.** It ships in the wheel and is committed to git. Anything written into it is public. Secrets like `MIND_API_KEY` or `LANGFUSE_PUBLIC_KEY` cannot go there without leaking. Notice `.gitignore` lists `*.db`, `.sdlc-loop/`, `network.json`, etc., but patterns for runtime caches are not needed because credentials are kept *outside* the source tree (env vars or `~/.cache/...`).

2. **The existing `[tool.*]` sections are for tools that read `pyproject.toml` by convention** (`setuptools` build backend at `pyproject.toml:1–2`, `pytest` test discovery). `setuptools` and `pytest` are *consumers* of `pyproject.toml`. There is no equivalent consumer for `[tool.reasons]` in the codebase — the config-loading symbol search only turns up `reasons/mind_service.py:_resolve_config` (line 9), and that function takes parameters and falls back to `os.environ`, not to a TOML file.

3. **Package-level dependency configuration already lives in `[project.optional-dependencies]`** (`pyproject.toml`, lines under that key). Those extras (`api`, `vertex`, `langfuse`, `openai`, `mcp`, `pg`, `cluster`, `llm`) select *which code paths become importable* — they don't carry credentials. For example, `reasons/llm.py:207–210` raises an `ImportError` pointing at `pip install 'ftl-reasons[api]'` if `langchain-anthropic` is missing, and `llm.py:219–223` raises a `RuntimeError` if `GOOGLE_CLOUD_PROJECT` is unset. Extras are the “can this feature run?” gate; env vars are the “who is this feature acting as?” gate. Two different files, two different concerns.

If you ever wanted a `[tool.reasons]` block, the only things that would be safe there are **non-secret defaults** (e.g. a default `REASONS_HF_ORG`, default CLI timeout). Even then, it would only be honored after someone writes a loader that reads it — and no such loader exists today. Secrets would still have to route through `os.environ` / CLI flags, because they must never be committed.

**Gap in the observations:** there is no `.env.example`, no `README` section, and `search_markdown_config_docs` returned zero matches. So the codebase has a hidden contract (“set these env vars”) with no documented surface. If you're auditing secrets, that absence — rather than the missing `[tool.reasons]` — is the more interesting finding.

## Topics to Explore

- [file] `reasons/hf.py` — The `_resolve_token` chain (explicit → `HF_TOKEN` → `~/.cache/huggingface/token`) is the only place in the code with a non-env credential store; worth understanding before adding any other provider.
- [function] `reasons/mind_service.py:_resolve_config` — Shows how CLI flags merge with env vars; the only “config resolver” function in the repo and a template for what a `[tool.reasons]` loader would look like.
- [file] `reasons/llm.py` — Contains four of the seven secret-consuming code paths (`LANGFUSE_PUBLIC_KEY`, `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_REGION`, and the OpenAI-subprocess env filter at line 300).
- [file] `.gitignore` — `.env` is absent, so any future `.env`-based workflow should add it here; the current entries show the project's convention of ignoring runtime artifacts rather than secrets.
- [general] `config-documentation-gap` — No markdown file in the repo documents the required env vars, so the “where does config live” answer is currently discoverable only by grepping `os.environ`.

## Beliefs

- `secrets-read-from-env-not-pyproject` — All runtime credentials (`HF_TOKEN`, `MIND_API_KEY`, `LANGFUSE_PUBLIC_KEY`, `GOOGLE_CLOUD_PROJECT`, `REASONS_DB`) are read via `os.environ` at their call sites; none are stored in `pyproject.toml`.
- `pyproject-has-tool-sections-but-no-app-config` — `pyproject.toml` contains exactly two `[tool.*]` sections (`[tool.setuptools]`, `[tool.pytest.ini_options]`) — both consumed by build/test tooling, neither bearing a `[tool.reasons]` application-config block.
- `hf-token-resolution-requires-explicit-or-env-or-cache` — HuggingFace authentication resolves in the order explicit `token` arg → `HF_TOKEN` env → `~/.cache/huggingface/token`, per `reasons/hf.py:15–24`.
- `optional-dependencies-enable-code-paths-not-credentials` — Optional extras such as `api` and `vertex` gate whether imports succeed (see `reasons/llm.py:207–217`) but never supply the credentials those code paths then read from `os.environ`.
- `vertex-models-require-google-cloud-project-env` — Invoking a `vertex:<model>` LLM raises `RuntimeError` if `GOOGLE_CLOUD_PROJECT` is unset (`reasons/llm.py:219–223`), and `GOOGLE_CLOUD_REGION` falls back to `us-east5` (`reasons/llm.py:225`).
