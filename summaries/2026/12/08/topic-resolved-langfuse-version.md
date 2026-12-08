---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Inspect the actual installed/locked Langfuse version in test or production to see which path is exercised.

# Inspecting the Actual Installed/Locked Langfuse Version

## Why the version matters here

The relevant code path is version-sensitive. In `reasons/llm.py` the Langfuse integration is imported as:

```python
try:
    from langfuse.langchain import CallbackHandler as LangfuseCallbackHandler
    _HAS_LANGFUSE = True
except ImportError:
    LangfuseCallbackHandler = None
    _HAS_LANGFUSE = False
```

- `reasons/llm.py:33–38` — the import is wrapped in `try/except ImportError`. If it fails, `_HAS_LANGFUSE` is set to `False` **silently**.
- The LangChain callback handler moved between Langfuse SDK major lines (v2 used `langfuse.callback.CallbackHandler`; v3 exposes `langfuse.langchain.CallbackHandler`). The exact boundary should be confirmed against the Langfuse changelog, but the point is that **this import only works on the SDK line that exposes `langfuse.langchain`**.
- `reasons/llm.py:53–54` — `_langfuse_handler = None` and `_langfuse_checked = False` are module-level singletons.
- `reasons/llm.py:156–166` — `_get_langfuse_handler()` is the single gate: it caches one check, returns `None` if `_HAS_LANGFUSE` is false, and returns `None` again if `LANGFUSE_PUBLIC_KEY` is unset, before finally instantiating `LangfuseCallbackHandler()`.

So "which path is exercised" is a two-axis decision: **import success** (version-dependent) **and** `LANGFUSE_PUBLIC_KEY` being set (runtime-dependent). The code never branches on a version string — `version_branch_search` (`langfuse.*version|__version__`) returned 0 matches, so there is no `if langfuse.__version__ >= ...:` logic to inspect.

## What the declared dependency allows

`pyproject.toml` (inside the 34-line snippet) declares:

```toml
langfuse = ["langfuse>=2.0"]
...
llm = ["langchain-anthropic>=0.3", "langchain-google-vertexai>=2.0", "langfuse>=2.0"]
```

There is **no upper bound and no exact pin**. The lower bound `>=2.0` is looser than what `from langfuse.langchain import ...` actually supports. That means the installed version — not the declared one — determines whether tracing works, and a v2 install would silently degrade to `_HAS_LANGFUSE = False` at `reasons/llm.py:35`.

## Where to look in test

The only observed CI file is `.github/workflows/tests.yml`, and `workflow_langfuse_references` reports **0 matches** for `langfuse`. Combined with `test = ["pytest", "pytest-cov", "pyyaml"]` (which does not include `langfuse`), the observed test workflow does **not** install the Langfuse SDK. That means in CI:

1. `from langfuse.langchain import ...` raises `ImportError`,
2. `_HAS_LANGFUSE = False` (`reasons/llm.py:38`),
3. `_get_langfuse_handler()` returns `None` at `reasons/llm.py:162`,
4. the `config = {"callbacks": [handler]}` branch in `_invoke_api` is never reached.

In other words, **the Langfuse path is not exercised in any observable test run**. To confirm on a given branch/pr, add a step to the workflow such as:

```yaml
- run: pip install '.[langfuse]' '.[test]'
- run: python -c "import langfuse; print('langfuse', getattr(langfuse, '__version__', 'unknown'))"
- run: python -c "import reasons.llm as l; print('HAS_LANGFUSE =', l._HAS_LANGFUSE)"
```

## Where to look in production

Since no lock file (`uv.lock`, `poetry.lock`, `requirements*.txt`, `pdm.lock`) appears in the observations, the observations **are insufficient to name the resolved version**. You must inspect the deployed environment:

| Layer | Command |
|---|---|
| Image / venv | `pip show langfuse` or `pip list --format=json \| jq '.[] \| select(.name=="langfuse")'` |
| Runtime | `python -c "import langfuse; print(langfuse.__version__)"` |
| Resolution | `pip freeze > requirements.resolved.txt` and diff against the lock file |
| Behavior | `python -c "import reasons.llm as l; print(l._HAS_LANGFUSE, l._get_langfuse_handler())"` |

Note that `reasons_lib/llm.py` uses `from reasons.llm import *` (a star re-export), so `_HAS_LANGFUSE`, `_langfuse_checked`, and `_langfuse_handler` are reachable via either module. That gives you a runtime probe without changing the code.

Also check the production environment for `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY`. Even a correctly-installed v3 install returns `None` from `_get_langfuse_handler()` at `reasons/llm.py:164` if the public key is absent. A useful decision matrix:

| langfuse installed | `LANGFUSE_PUBLIC_KEY` | `_HAS_LANGFUSE` | `_get_langfuse_handler()` |
|---|---|---|---|
| absent / import fails | any | `False` | `None` (line 162) |
| import succeeds | unset | `True` | `None` (line 164) |
| import succeeds | set | `True` | `CallbackHandler()` (line 165) |

And, critically, **only `api:` and `vertex:` models consume the handler**. The handler is wired up inside `_invoke_api` (`reasons/llm.py:233–235`), while `_invoke_openai` (`reasons/llm.py:248+`) and the CLI paths (`resolve_model_cmd`, `invoke_model`) never call `_get_langfuse_handler()`. So even a correctly-installed v3 install with the key set does nothing if production runs `claude:` / `openai:` / `ollama:` CLI models.

## Data quality caveat

`all_langfuse_references` reports `"total_count": 0` even though `pyproject.toml` clearly contains `langfuse`. That means the search was scoped to a subset of files (likely excluding `pyproject.toml`, lockfiles, or hidden files). Treat the zero as "not enough evidence" rather than "no references exist," and re-run the search including `pyproject.toml`, `*.lock`, and `requirements*.txt`.

## What is missing from the observations

- Contents of any lock file (`uv.lock` / `poetry.lock` / `pdm.lock` / `requirements*.txt`) — the actual "locked" version.
- Full `.github/workflows/tests.yml` body (only the count of `langfuse` matches was reported).
- Deployed image manifest or `pip freeze` from production.
- Whether `LANGFUSE_PUBLIC_KEY` / `LANGFUSE_SECRET_KEY` are configured per environment.
- The Langfuse changelog entry that pins down which SDK line introduced `langfuse.langchain`.

## Topics to Explore

- [file] `pyproject.toml` — Consider adding a lower bound (and possibly an upper bound) that matches the `langfuse.langchain` import, e.g. `langfuse>=3.0`, since `>=2.0` permits installs that silently disable tracing.
- [function] `reasons/llm.py:_get_langfuse_handler` — The only gate that decides whether a `CallbackHandler` is ever attached; instrument it to log when it returns `None` and why (`_HAS_LANGFUSE` vs `LANGFUSE_PUBLIC_KEY`).
- [file] `.github/workflows/tests.yml` — Confirm what extras are installed; add `pip install '.[llm]'` plus an assertion that `reasons.llm._HAS_LANGFUSE` is `True` so CI actually exercises the path.
- [general] `lockfile-inventory` — Locate and read the lock file actually consumed at deploy time (no lock file appears in the observations).
- [general] `langfuse-v2-v3-import-migration` — Verify which SDK line changed `langfuse.callback` → `langfuse.langchain` to confirm the exact version threshold the code depends on.

## Beliefs

- `langfuse-import-is-version-sensitive` — The import at `reasons/llm.py:34` (`from langfuse.langchain import CallbackHandler`) only succeeds on Langfuse SDK lines that expose `langfuse.langchain`, and an `ImportError` is swallowed at lines 33–38 by design.
- `langfuse-extra-declares-loose-lower-bound` — `pyproject.toml` declares `langfuse>=2.0` with no upper bound or exact pin, so the installed version is not constrained to the one the import path expects.
- `langfuse-tracing-requires-public-key` — `_get_langfuse_handler()` returns `None` when `LANGFUSE_PUBLIC_KEY` is unset (`reasons/llm.py:163–164`), regardless of whether the SDK is installed.
- `langfuse-handler-only-used-by-api-prefixes` — The Langfuse callback handler is only attached in `_invoke_api` for `api:` and `vertex:` models (`reasons/llm.py:232–235`); CLI and `openai:` paths never call `_get_langfuse_handler()`.
- `ci-does-not-install-langfuse-extra` — `.github/workflows/tests.yml` contains zero `langfuse` references, so the observed test workflow does not exercise the Langfuse code path.
- `code-does-not-branch-on-langfuse-version` — No `__version__` checks or version-conditional logic exist for Langfuse (`version_branch_search` = 0); behavior is determined solely by import success and the env var.
