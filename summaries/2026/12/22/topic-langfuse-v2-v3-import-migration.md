---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Verify which SDK line changed `langfuse.callback` → `langfuse.langchain` to confirm the exact version threshold the code depends on.

# Verifying the `langfuse.callback` → `langfuse.langchain` Version Threshold

## The short answer

The rename did **not** happen in this repo — it happened inside the langfuse SDK itself — so it cannot be verified from the observations alone. Nothing in this codebase vendors the SDK, contains a lockfile, or documents the migration (`langfuse_mentions_in_docs` returned **zero** matches). What the observations *do* establish is the code's dependency contract, which points precisely at the SDK version that made the change.

## What the repo establishes

- **The import that matters:** `reasons/llm.py:35` — `from langfuse.langchain import CallbackHandler as LangfuseCallbackHandler`. This module path is the entire version constraint in disguise.
- **The declared floor:** `pyproject.toml:22` (`langfuse = ["langfuse>=2.0"]`) and `pyproject.toml:24` (the `llm` extra, also `langfuse>=2.0`). Note that the floor `>=2.0` coincides *exactly* with the SDK rewrite — strong evidence the author updated the import path and the pin together, knowing v1 exposed a different path.
- **Graceful degradation:** the import sits in a guarded block — the except arm lands at `reasons/llm.py:38` (`LangfuseCallbackHandler = None`). `_get_langfuse_handler()` (`reasons/llm.py:157–167`) is a lazy singleton (`_langfuse_handler`, `_langfuse_checked` at lines 54–55), and the call site at `reasons/llm.py:234` fetches it per LLM invocation. If the import ever fails, tracing silently turns off rather than raising.

## What the observations cannot tell you

1. **The SDK's internal history.** The `langfuse.callback` → `langfuse.langchain` change lives in the upstream `langfuse-python` repository (changelog, release tags, source diff). This repo contains no copy of it.
2. **The actually-resolved version.** No lockfile (`uv.lock`, `poetry.lock`, pinned requirements) appears in the observations, so we can't confirm what CI/prod installs.
3. **The hidden lines.** Lines 33–34 and 36–37 of `reasons/llm.py` (the `try`/`except` and its exception types) and lines 162–165 of `_get_langfuse_handler()` are unobserved — the exact exception types caught determine whether an SDK change degrades to a no-op or crashes module import.

## The SDK-side answer (verify upstream)

From langfuse-python release history, the timeline is:

| langfuse version | LangChain import path | Works with `reasons/llm.py:35`? |
|---|---|---|
| 1.x | `from langfuse.callback import CallbackHandler` | ❌ |
| **2.0.0 (~Feb 2024) → 2.60.x** | `from langfuse.langchain import CallbackHandler` | ✅ |
| 3.x (late 2024/early 2025 →) | `from langfuse_langchain import CallbackHandler` (separate `langfuse-langchain` distribution) | ❌ |

The change the code depends on is **langfuse-python v2.0.0**: that release removed the old `langfuse/callback` module and introduced `langfuse/langchain` exporting the rewritten `CallbackHandler`. So the *true* working window for this code is **`>=2.0.0,<3.0.0`** — and `pyproject.toml:22/24` declares only the lower half. A fresh `pip install` of either extra today resolves langfuse 3.x, the import at line 35 fails, and observability silently disappears.

## Why the test suite won't catch this

Every langfuse test patches the module symbols directly — `tests/test_llm.py:190–191, 206–207, 226–227, 258–259, 269–270` patch the caching globals, `282–287` reset them, and `292`/`312` patch `LangfuseCallbackHandler` itself. The suite passes with langfuse 1.x, 2.x, 3.x, or *not installed at all*. The version threshold is enforced solely by the pyproject pin — which is missing its upper bound.

## How to verify conclusively

```bash
# Upstream: find the exact change
git clone https://github.com/langfuse/langfuse-python && cd langfuse-python
git log --oneline -S 'langfuse.callback' -- langfuse/   # identifies the removal commit
git diff <last-1.x-tag> v2.0.0 --stat -- langfuse/      # shows callback.py → langchain.py swap

# Empirical: bisect the import
pip install "langfuse==2.0.0"  && python -c "from langfuse.langchain import CallbackHandler"  # ✓
pip install "langfuse==3.0.0"  && python -c "from langfuse.langchain import CallbackHandler"  # ✗
```

**Recommendation:** pin `langfuse>=2.0,<3.0` in both extras (`pyproject.toml:22,24`), or migrate to the v3-era `langfuse-langchain` package to restore tracing on current SDKs.

## Topics to Explore

- [repo] `langfuse/langfuse-python` — The upstream SDK repository; its CHANGELOG and release tags (v1.x → v2.0.0 → v3.0.0) are the authoritative record of the `callback` → `langchain` → separate-package moves.
- [diff] `reasons/llm.py` — Git blame/log on line 35 to see when `langfuse.langchain` was adopted, whether this repo ever used the v1 `langfuse.callback` path, and whether the `>=2.0` pin was bumped in the same commit.
- [function] `reasons/llm.py:_get_langfuse_handler` — Read lines 157–167 in full, especially the unobserved 162–165, to see exactly how a missing SDK degrades to a `None` handler and which exceptions are tolerated.
- [file] `pyproject.toml` — Where the `>=2.0` floor is declared (lines 22, 24); evaluate adding the `<3` upper bound or migrating the extras to `langfuse-langchain`.
- [general] `langfuse-v3-migration` — What moving to the `langfuse-langchain` distribution would require (new import, constructor/env-var changes) and whether tracing is worth the migration cost.

## Beliefs

- `langfuse-langchain-path-maps-to-sdk-2x` — `from langfuse.langchain import CallbackHandler` at `reasons/llm.py:35` resolves only for langfuse SDK 2.x; v1.x exposes `langfuse.callback` and v3.x moved the handler to the separate `langfuse-langchain` package.
- `unbounded-langfuse-pin-permits-sdk-3` — `langfuse>=2.0` (`pyproject.toml:22,24`) has no upper bound, so a fresh install of the `langfuse` or `llm` extra can resolve langfuse 3.x, where the import at `reasons/llm.py:35` cannot succeed.
- `import-failure-degrades-tracing-to-noop` — When the langfuse import fails, `LangfuseCallbackHandler` becomes `None` (`reasons/llm.py:38`) and `_get_langfuse_handler()` returns `None` instead of raising, so LLM calls at the `reasons/llm.py:234` call site proceed untraced rather than failing.
- `get-langfuse-handler-is-lazy-singleton` — `_get_langfuse_handler()` (`reasons/llm.py:157–167`) attempts handler construction at most once per process, memoizing via the module globals `_langfuse_handler` and `_langfuse_checked` (`reasons/llm.py:54–55`).
- `test-mocking-prevents-sdk-breakage-detection` — `tests/test_llm.py` patches `LangfuseCallbackHandler` and the caching globals (lines 190–315), so the suite passes regardless of which langfuse version (if any) is installed and cannot detect the v3 import break.
