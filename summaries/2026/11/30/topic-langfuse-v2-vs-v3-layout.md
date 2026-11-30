---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Topic: Confirm the module path each major version exposes (`langfuse.callback` vs `langfuse.langchain`) and when the move landed.

## Conclusion

The observed codebase confirms only the **current** import path, not the full Langfuse version-by-version mapping.

- Current code imports from `langfuse.langchain`:
  - `reasons/llm.py:35`
  - `from langfuse.langchain import CallbackHandler as LangfuseCallbackHandler`
- The older-looking path `langfuse.callback` is not present in the observed repo:
  - `search_langfuse_callback_all` returned `0` matches.
- There is no documentation or changelog evidence for the migration:
  - `search_langfuse_in_markdown` returned `0` matches.
  - `search_langfuse_in_json` returned `0` matches.
  - `CHANGELOG.md` contains no Langfuse entry and documents `ftl-reasons` versions up to `0.18.0`, while `pyproject.toml` declares version `0.58.0`.
- `pyproject.toml` only gives a lower bound:
  - `langfuse = ["langfuse>=2.0"]`
  - `llm` also includes `langfuse>=2.0`
  - This does not establish which Langfuse major exposes which module path, nor when the move landed.

So: **this repo confirms that the current import is `langfuse.langchain`, and that `langfuse.callback` is not used here.** It does **not** contain enough evidence to confirm “version X used `langfuse.callback`; version Y moved to `langfuse.langchain`; the move landed in release Z.” That requires Langfuse upstream release history, tags, or a lockfile/installed-version check.

## Topics to Explore

- [general] `langfuse-sdk-release-notes` — Confirm the exact upstream Langfuse version and date where `langfuse.callback` became `langfuse.langchain`.
- [file] `reasons/llm.py` — Check whether there is any compatibility fallback for older Langfuse versions beyond the direct import at line 35.
- [file] `pyproject.toml` — Reconcile the `langfuse>=2.0` lower bound with the current `langfuse.langchain` import; the range may be broader than the code actually supports.
- [general] `resolved-langfuse-version` — Inspect the actual installed/locked Langfuse version in test or production to see which path is exercised.
- [file] `CHANGELOG.md` — Investigate why the changelog stops at `0.18.0` while `pyproject.toml` says `0.58.0`, and whether dependency/import migrations are tracked elsewhere.

## Beliefs

- `langfuse-langchain-is-observed-import-path` — `reasons/llm.py:35` imports `CallbackHandler` from `langfuse.langchain`, and no observed file imports from `langfuse.callback`.
- `langfuse-callback-search-is-empty` — A repository-wide search for `langfuse.callback` returned zero matches in the observations.
- `pyproject-declares-langfuse-minimum-2` — `pyproject.toml` lists `langfuse>=2.0` in both the `langfuse` and `llm` optional dependency extras with no upper bound.
- `changelog-does-not-document-langfuse-move` — `CHANGELOG.md` contains no `langfuse` references and does not state when the import path changed.
- `changelog-version-lags-pyproject` — `CHANGELOG.md`’s latest entry is `0.18.0`, while `pyproject.toml` declares version `0.58.0`.
