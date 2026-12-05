---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Pattern of mapping each optional extra (`cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`) to one audited import

## Pattern observed

The codebase appears to follow a **“declare extra in `pyproject.toml`, isolate the dependency import, and convert import failure into an actionable install message”** pattern. I do **not** see evidence of a shared “audited import” helper in the gathered observations: `find_audit_refs` only finds domain-level audit wording in prompts/logs, not dependency-import auditing.

The strongest concrete example is `vertex`:

1. `pyproject.toml` declares the `vertex` optional dependency:
   ```toml
   vertex = ["langchain-google-vertexai>=2.0"]
   ```
2. `reasons/llm.py:28` imports the provider adapter:
   ```python
   from langchain_google_vertexai.model_garden import ChatAnthropicVertex
   ```
3. `reasons/llm.py:213-223` handles the `vertex:` model prefix and raises a user-facing dependency error that names the extra:
   ```text
   "langchain-google-vertexai is required for vertex: models. "
   "Install with: pip install 'ftl-reasons[vertex]'"
   ```

So the mapping is effectively:

```text
optional extra name -> optional dependency family -> single provider-specific import/accessor -> actionable install hint
```

The `langfuse` extra shows the same idea, but through a cached accessor:

- `pyproject.toml` declares:
  ```toml
  langfuse = ["langfuse>=2.0"]
  ```
- `reasons/llm.py:35` imports:
  ```python
  from langfuse.langchain import CallbackHandler as LangfuseCallbackHandler
  ```
- `reasons/llm.py:157-167` defines `_get_langfuse_handler()`, using `_langfuse_checked` and `_langfuse_handler` to lazily initialize and cache the handler.
- `tests/test_llm.py:190-191`, `206-207`, etc. patch those module-level cache fields, confirming that the handler import/initialization is intentionally isolated and test-controlled.

For the other extras, the observations are incomplete:

| Extra | Declared in `pyproject.toml` | Observed import/audit mapping |
|---|---:|---|
| `cluster` | Yes | No import site observed |
| `mcp` | Yes | No import site observed |
| `api` | Yes | Only model-prefix handling observed in `reasons/llm.py:197`, `reasons/llm.py:289`; no import site observed |
| `vertex` | Yes | Import at `reasons/llm.py:28`; guarded error at `reasons/llm.py:213-223` |
| `langfuse` | Yes | Import at `reasons/llm.py:35`; cached accessor at `reasons/llm.py:157-167` |
| `openai` | Yes | Only model-prefix reference at `reasons/llm.py:197`; no import site observed |

`reasons/llm.py:197` lists recognized prefixes:

```python
["openai:<model>", "api:<model>", "vertex:<model>"]
```

and `reasons/llm.py:289` routes `api:`/`vertex:` models through `_invoke_api`. That suggests provider-specific import/error handling exists or should exist for `api` and `openai`, but the actual import and install-hint code is not present in the observations.

### Bottom line

The intended pattern is likely:

- Each optional extra maps to one isolated optional import or accessor.
- Missing optional dependencies are translated into an error message naming the extra, e.g. `pip install 'ftl-reasons[vertex]'`.
- Tests patch the isolated cache/import boundary rather than importing the real optional dependency.

However, the observations are only sufficient to confirm that pattern for `vertex` and partially for `langfuse`. To confirm `cluster`, `mcp`, `api`, and `openai`, we would need their actual import/error-handling sites.

## Topics to Explore

- [file] `reasons/llm.py` — Contains the observable optional-dependency mapping for `vertex` and `langfuse`, plus model-prefix dispatch for `api`, `vertex`, and `openai`.
- [function] `reasons/llm.py:_invoke_api` — Shows how `vertex:` models reach the provider-specific import and dependency-error path.
- [function] `reasons/llm.py:_get_langfuse_handler` — Demonstrates the lazy/cached optional-import accessor pattern.
- [file] `reasons/cluster.py` — Needed to verify whether the `cluster` extra uses the same guarded-import/install-hint pattern.
- [file] `reasons/mcp_server.py` — Needed to verify whether the `mcp` extra has a single isolated import and actionable error path.

## Beliefs

- `optional-extras-are-declared-in-pyproject` — `pyproject.toml` declares `cluster`, `mcp`, `api`, `vertex`, `langfuse`, and `openai` under `[project.optional-dependencies]`.
- `vertex-extra-maps-to-chat-anthropic-vertex-import` — `reasons/llm.py:28` imports `ChatAnthropicVertex` from `langchain_google_vertexai.model_garden`, and `reasons/llm.py:213-223` reports `pip install 'ftl-reasons[vertex]'` when that dependency is missing.
- `langfuse-extra-maps-to-langfuse-callback-handler` — `reasons/llm.py:35` imports `CallbackHandler as LangfuseCallbackHandler`, and `reasons/llm.py:157-167` exposes it through the cached `_get_langfuse_handler()` accessor.
- `llm-module-dispatches-on-model-prefix` — `reasons/llm.py:197` recognizes `openai:`, `api:`, and `vertex:` prefixes, and `reasons/llm.py:289` routes `api:`/`vertex:` models through `_invoke_api`.
- `audit-refs-do-not-show-dependency-import-audit-helper` — The observed `audit` matches are domain prompt text and `network.py` propagation-log text, not a shared dependency-import auditing utility.
