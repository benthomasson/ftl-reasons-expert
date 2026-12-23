---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Needed to identify the exact upstream release and date for the `callback` → `langchain` module rename.

# The `callback` → `langchain` Module Rename: What It Is, and Why the Repo Can't Date It

## TL;DR

The rename isn't a rename *in this codebase* — it's an upstream change in the **Langfuse Python SDK**, and the observations are **insufficient to identify the exact release and date from inside the repo**. The repo only ever shows the post-rename state, its changelog has a large documentation gap, and the dependency pin was never tightened to match the new import path.

## What the rename actually refers to

Look at `reasons/llm.py:35`:

```python
from langfuse.langchain import CallbackHandler as LangfuseCallbackHandler
```

This imports Langfuse's LangChain tracing integration. In the Langfuse SDK's v2 line, the canonical home for that class was `langfuse.callback` (`from langfuse.callback import CallbackHandler`). The v3 rewrite of the SDK (rebuilt on `langfuse-core`) moved it to `langfuse.langchain`. **That module move is the "`callback` → `langchain`" rename**, and "upstream" means the `langfuse` package on PyPI — not `langchain` / `langchain-anthropic` / `langchain-google-vertexai`, which this repo also imports (`reasons/llm.py:21`, `reasons/llm.py:28`) but whose module layout doesn't match the `callback` → `langchain` pattern.

From upstream knowledge (not present in the observations): the rename shipped with **langfuse 3.0.0, released October 2024**, as part of the Langfuse v3 launch. Treat the exact day as unverified until checked against PyPI's release history — and also check whether any late 2.x releases exposed `langfuse.langchain` as a deprecation alias before v3 made it canonical, since that would change "which release" even if v3 made it official.

## What the observations establish

1. **Only the post-rename path exists in the code.** The repo-wide `callback` search (21 hits) is entirely application-level: pubsub subscriber callbacks (`reasons/pubsub.py:38`, `:50`), batch hooks (`on_batch`, `on_result`), and the LangChain invocation config key `config["callbacks"] = [handler]` at `reasons/llm.py:236`. Zero traces of `langfuse.callback`.

2. **The handler is wired into LangChain calls.** `reasons/llm.py:236` injects the handler into `config["callbacks"]`, and `tests/test_llm.py:319`/`:334` verify it reaches `.invoke()`.

3. **Nothing in the docs.** `search_docs_for_rename_mentions` (`callback|langchain|rename`) returned **0 matches**.

4. **Nothing in the changelog.** `CHANGELOG.md` spans 0.1.0 → 0.18.0 (2026-03-23 → 2026-04-25) and records exactly one rename: the package-level `rms` → `reasons` rename in 0.3.0. No langfuse entry exists.

5. **The changelog is stale relative to the code.** `pyproject.toml` declares **version 0.59.0**, but the changelog stops at 0.18.0. Any commit touching the langfuse integration lives somewhere in the undocumented 0.19–0.59 range.

6. **The pin contradicts the import.** `pyproject.toml` pins `langfuse>=2.0` (in both the `langfuse` and combined `llm` extras). That floor admits pre-rename 2.x versions where `langfuse.langchain` doesn't exist. Pip resolves to latest by default so it "works," but it means the pin carries **zero signal about when the code adopted the v3 path**.

7. **Timeline makes a repo-side migration record unlikely.** The project's entire history starts 2026-03-23 — over a year after langfuse v3 shipped — so the integration was probably written against v3 from day one. There was never an in-repo `langfuse.callback` → `langfuse.langchain` migration to record.

8. **Contrast with this repo's own rename handling:** `reasons_lib/llm.py` is a three-line back-compat shim (`from reasons.llm import *`). Internal renames get shims; upstream renames are consumed silently — the code hard-codes the new path behind what appear to be try/except guards, judging by the `_HAS_LANGCHAIN_ANTHROPIC` flag patched in `tests/test_llm.py` and the tested `ImportError` messages (`reasons/llm.py:209`, `:216`, asserted at `tests/test_llm.py:238`, `:243`).

## Why the observations can't answer the question

Everything gathered is repo-local, current-state data. The exact upstream release and date live in the langfuse project's own artifacts:

- **PyPI release history for `langfuse`** (timestamped versions) — the authoritative answer,
- the **langfuse GitHub changelog / v3 migration guide** — documents the `langfuse.callback` → `langfuse.langchain` move,
- **this repo's git history** (`git log -S "langfuse.callback"`) — only bounds when *this repo* adopted the path, not when upstream shipped it,
- a **lockfile** — absent here (`dependencies = []` plus `>=`-only extras means no resolved-version record).

## Practical takeaways

1. **Verify upstream:** confirm langfuse 3.0.0's PyPI timestamp, and whether any 2.x release pre-exposed `langfuse.langchain`.
2. **Fix the pin:** `langfuse>=2.0` should almost certainly be `>=3.0` (or the verified earliest version exposing `langfuse.langchain`). Otherwise a 2.x resolution breaks `reasons/llm.py:35` — and depending on how `_get_langfuse_handler` swallows the `ImportError`, tracing may fail *silently* rather than crash.

---

## Topics to Explore

- [general] `langfuse-pypi-release-history` — PyPI's release history for the `langfuse` package and the langfuse GitHub changelog, to pin the exact version and timestamp where `CallbackHandler` moved from `langfuse.callback` to `langfuse.langchain`; check whether late 2.x releases exposed the new path as a deprecation alias.
- [diff] `git log -S "langfuse.langchain" -- reasons/llm.py` — The commit that introduced the post-rename import path; gives the earliest date this repo used the new path (a repo-side bound, not the upstream release date).
- [function] `reasons/llm.py:_get_langfuse_handler` — How the optional langfuse import is guarded; determines whether a langfuse 2.x install raises loudly or silently disables observability (tests patch `_langfuse_handler`/`_langfuse_checked` globals, suggesting lazy resolution).
- [file] `pyproject.toml` — The `langfuse>=2.0` pin vs. the v3-only import path at `reasons/llm.py:35`; decide whether to bump to `>=3.0`.
- [file] `CHANGELOG.md` — The 0.18.0 → 0.59.0 documentation gap; any langfuse-related change in this repo is unrecorded, which is why the rename can't be dated from the changelog.

## Beliefs

- `rename-is-upstream-langfuse-v3` — The `callback` → `langchain` module rename happened upstream in the Langfuse Python SDK (v3.0.0, released October 2024), not in this repo; the exact release timestamp is verifiable on PyPI.
- `langfuse-import-uses-post-rename-path` — `reasons/llm.py:35` imports `CallbackHandler` from `langfuse.langchain`, and the repo-wide "callback" search surfaces no reference to the older `langfuse.callback` path.
- `pyproject-langfuse-pin-admits-pre-rename-versions` — `pyproject.toml` pins `langfuse>=2.0` (in both the `langfuse` and `llm` extras) with no upper bound, admitting versions that predate the `langfuse.langchain` module and would break the import at `reasons/llm.py:35`.
- `changelog-has-version-gap` — `pyproject.toml` declares version 0.59.0 while `CHANGELOG.md`'s newest entry is 0.18.0 (2026-04-25), so any repo-side langfuse adoption is unrecorded.
- `langfuse-handler-injects-callbacks-config` — When a handler resolves, `reasons/llm.py:236` injects it into LangChain invocations via `config["callbacks"] = [handler]`, asserted by `tests/test_llm.py:334`.
