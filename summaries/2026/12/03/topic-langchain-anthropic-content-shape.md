---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Check the installed `langchain-anthropic` version and whether `AIMessage.content` returns `str` or `list[dict]` for the specific models used (Sonnet 4, etc.) by capturing a live response.

# Checking `langchain-anthropic` Version and `AIMessage.content` Runtime Type

## What the observations establish

The codebase **does not** currently verify the installed `langchain-anthropic` version, nor does it capture or inspect a live `AIMessage` to determine whether `.content` is `str` or `list[dict]`. What we can see:

- `pyproject.toml` only constrains the dependency as `langchain-anthropic>=0.3` (under `[project.optional-dependencies]` `api = [...]` and `llm = [...]`). There is **no upper bound and no pin**, so the actual version is environment-dependent and unknowable from the repo alone.
- `reasons/llm.py:21-24` imports `ChatAnthropic` behind a `try/except ImportError`, but there is no call to `importlib.metadata.version(...)` or `langchain_anthropic.__version__` anywhere.
- `reasons/llm.py:210-212` splits `api:claude-sonnet-4-20250514` on the first `:` and passes `model=name` directly to `ChatAnthropic(model=..., timeout=...)`. No server-side flags (thinking, tools, structured output) are set — so the only thing controlling block-vs-string emission is whatever `langchain-anthropic` does by default for that version.
- `reasons/llm.py:246` returns `response.content` **directly**, with `_invoke_api(...) -> str`. If a live response is a `list[dict]`, the function returns a list while its annotation, and every downstream consumer, assumes a string.
- `reasons/llm.py:226-231` does the same via `ChatAnthropicVertex` — same risk on the Vertex path.
- `tests/test_llm.py:184-195` and `:200-215` set `mock_response.content = "test response"` / `"vertex response"` — so the suite **cannot** detect a `list[dict]` runtime response because both paths are mocked to be strings.

So the observations are **insufficient to answer the question definitively**. They establish that the code assumes `str`, but they do not show what the installed package actually does. A live probe is required.

## How to check the installed version

Run this in the same environment that will execute `_invoke_api` (the CLI subprocess at `reasons/llm.py:333+` shells out, but `_invoke_api` runs in-process, so the Python env matters there):

```bash
python - <<'PY'
import importlib.metadata as md
for pkg in ("langchain-anthropic", "langchain-core", "anthropic"):
    try:
        print(f"{pkg}=={md.version(pkg)}")
    except md.PackageNotFoundError:
        print(f"{pkg}: NOT INSTALLED")
PY
```

Also confirm the import actually resolves to the path you expect — `reasons/llm.py:21` uses a `try/except ImportError`, so a globally installed copy can mask the project install:

```python
import langchain_anthropic, langchain_core
print(langchain_anthropic.__file__)
print(getattr(langchain_anthropic, "__version__", "<no __version__>"))
```

Because `pyproject.toml` only declares `>=0.3`, two machines can legitimately produce different content types. Anything <0.3.x from before content-block emission behaves differently from 0.3.x+.

## How to capture a live response and inspect its type

This is the only way to answer the "for the specific models used (Sonnet 4, etc.)" part — **the model string itself is the only thing passed through** (`reasons/llm.py:210-212`), so behavior is whatever the installed adapter does for that model name.

```python
from langchain_anthropic import ChatAnthropic
from langchain_core.messages import AIMessage

MODELS = [
    "claude-sonnet-4-20250514",   # Sonnet 4 — matches tests/test_llm.py:144+
    "claude-sonnet-4-6",          # matches tests/test_llm.py:52
    "claude-3-5-sonnet-latest",   # baseline control
]

for name in MODELS:
    llm = ChatAnthropic(model=name, timeout=120.0)  # mirror reasons/llm.py:212
    msg: AIMessage = llm.invoke("Reply with exactly: ok")
    print(f"--- {name} ---")
    print("  type(msg)        :", type(msg).__name__)
    print("  type(msg.content) :", type(msg.content).__name__)
    print("  repr(content)[:200]:", repr(msg.content)[:200])
    # Prefer this accessor if your langchain-core is new enough:
    blocks = getattr(msg, "content_blocks", None)
    if blocks is not None:
        print("  block types        :", [b.get("type") for b in blocks])
```

What to expect, and why it matters for this repo:

| Scenario | Typical `.content` | Downstream safety in `_invoke_api` |
|---|---|---|
| Plain text, no tools, no thinking (the current setup at `reasons/llm.py:212`) | `str` | Safe |
| Extended thinking enabled (`model_kwargs={"thinking": {...}}`) | `list[dict]` with `thinking` + `text` blocks | **Unsafe** — `return response.content` returns a list |
| Tool calling / `bind_tools` | `list[dict]` with `tool_use` blocks | **Unsafe** |
| Structured output via `.with_structured_output(...)` | Usually a `dict`, not `.content` | N/A |

The current instantiation only passes `model` and `timeout`, so for plain text on Sonnet 4 with a compatible installed version you'd normally get a `str` — but that is an inference from the call shape, **not** something the observations prove, and it will change the moment anyone adds `thinking`, tools, or caching to `reasons/llm.py:212`.

## What this means for `reasons/llm.py`

- `_invoke_api` at **line 246** (`return response.content`) is the single choke point. Either:
  - add an explicit type check + normalizer, e.g.
    ```python
    content = response.content
    if isinstance(content, list):
        content = "".join(
            b.get("text", "") for b in content if b.get("type") == "text"
        )
    return content
    ```
  - or change the return annotation to `str | list[dict]` and update every caller.
- The Vertex branch at **line 226** uses `ChatAnthropicVertex` — verify it independently; its sealed `AIMessage` construction can differ from `ChatAnthropic` for the same model name.
- `tests/test_llm.py:184-195` and `:200-215` should be extended with a case where `mock_response.content` is a `list[dict]`, otherwise regressions go undetected.
- `tests/test_llm.py:220` (`mock_response.content = "ok"`) is a third site where the str assumption is baked in.

## Topics to Explore

- [file] `reasons/llm.py` — The `_invoke_api` body at lines 200-246 is the sole place that converts `AIMessage` to text; every `api:` and `vertex:` call passes through here
- [function] `reasons/llm.py:_invoke_api` — Instrument this function to log `type(response.content).__name__` per model name to get a production-truth histogram
- [function] `tests/test_llm.py:TestInvokeApi` — Add `list[dict]` fixtures to `test_api_invokes_chat_anthropic` and the vertex variants so the assumed return type is actually asserted
- [general] `langchain-anthropic-version` — Check `importlib.metadata.version("langchain-anthropic")` in each deployment env; `>=0.3` has no upper bound today
- [general] `content-block-normalization` — Decide whether `_invoke_api` should flatten `thinking`/`tool_use`/`text` blocks or refuse them, and how `vertex:` should mirror the same policy

## Beliefs

- `langchain-anthropic-version-is-unpinned` — `pyproject.toml` constrains `langchain-anthropic` only to `>=0.3`, so the runtime version is environment-dependent and can differ across installations.
- `invoke-api-assumes-string-content` — `reasons/llm.py:246` returns `response.content` from `_invoke_api` with a `-> str` annotation, so a `list[dict]` response would silently violate the declared contract.
- `tests-mask-content-type` — `tests/test_llm.py:184-195` and `:200-215` set `mock_response.content` to a string, so the test suite cannot detect a real `list[dict]` runtime response.
- `invoke-api-covers-both-chat-anthropic-and-vertex` — `_invoke_api` handles both `api:` and `vertex:` prefixes (`reasons/llm.py:210-231`), so any content-type fix must apply to `ChatAnthropic` and `ChatAnthropicVertex` identically.
- `sonnet-4-model-string-passes-through-unchanged` — Model identifiers like `api:claude-sonnet-4-20250514` are split on the first colon at `reasons/llm.py:210` and passed verbatim as `model=name` to `ChatAnthropic(model=...)`, delegating all model-specific content behavior to `langchain-anthropic`.
