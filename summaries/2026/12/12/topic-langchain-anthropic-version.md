---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-12
---

# Topic: Check `importlib.metadata.version("langchain-anthropic")` in each deployment env; `>=0.3` has no upper bound today

# Checking `langchain-anthropic` version across deployment environments

## What the "check" is

The instruction is a recommended verification step, not an existing one. It says: in every deployment env, run `importlib.metadata.version("langchain-anthropic")` and confirm the installed version is `>=0.3`, because today the project declares only a lower bound and no upper bound. Below is what the observed code does (and does not) do relative to that instruction.

## What the code actually does today

### Declared dependency (lower bound only)

In `pyproject.toml` (lines 18–27 of the shown file), two optional-dependency groups pin `langchain-anthropic`:

- `api = ["langchain-anthropic>=0.3"]`
- `llm  = ["langchain-anthropic>=0.3", "langchain-google-vertexai>=2.0", "langfuse>=2.0"]`

Both use `>=0.3` with **no upper cap**. That is exactly the "no upper bound today" clause: at install time, pip can satisfy `>=0.3` with any future release (`0.4`, `1.0`, …). Different environments created at different times (dev laptop, CI runner, container image baked in January, prod baked in July) can therefore resolve different concrete versions — even though the requirement string is identical.

### Runtime detection is presence-only, not version-aware

`reasons/llm.py` (lines 19–23):

```python
try:
    from langchain_anthropic import ChatAnthropic
    _HAS_LANGCHAIN_ANTHROPIC = True
except ImportError:
    ChatAnthropic = None
    _HAS_LANGCHAIN_ANTHROPIC = False
```

This is a boolean "is it installed" flag. The only consumer, `_invoke_api` (around line 178 in `reasons/llm.py`), guards with:

```python
if not _HAS_LANGCHAIN_ANTHROPIC:
    raise ImportError(...)
llm = ChatAnthropic(model=name, timeout=float(timeout))
```

So the call goes straight into `ChatAnthropic(...)` with the `model=`/`timeout=` contract. There is **no** call to `importlib.metadata.version("langchain-anthropic")` anywhere in `reasons/llm.py`, and no version gate that could catch a future breaking change to the `ChatAnthropic` constructor signature.

### `importlib.metadata.version` is imported for a different purpose

The two matches for the version helper are:

- `reasons/metadata.py:17` — `from importlib.metadata import version`
- `reasons/cli.py:13`   — `from importlib.metadata import version as _pkg_version`

Given the module names and `_pkg_version` alias, these look like they report the `ftl-reasons` package's own version, not the version of `langchain-anthropic`. The observations don't show the call sites inside those files, so this needs confirming — but nothing suggests they check `langchain-anthropic`.

### Tests cover presence, not version

`tests/test_llm.py` (class `TestInvokeApi`) exercises `_invoke_api` by patching `llm_module._HAS_LANGCHAIN_ANTHROPIC` to `True`/`False` and mocking `ChatAnthropic` (e.g. `test_api_invokes_chat_anthropic`, `test_api_missing_dep_raises`). There is no test asserting that a version is inspected, and no test that would fail if the installed version drifted.

### CI does not install the extra (as far as the observations show)

`grep_workflow_dependency_installs` on `.github/workflows/tests.yml` returned zero matches for `langchain|anthropic|pip install|uv sync|poetry install|python-version`. Either the workflow installs via a path the regex missed, or the test workflow does not exercise the `api`/`llm` extras at all. Either way, CI is not currently a place where the deployed version is observed.

## Why the check is warranted

1. `>=0.3` is unbounded, so the resolved version is whatever the index had at install time.
2. The only failure mode in code — `_HAS_LANGCHAIN_ANTHROPIC` — cannot distinguish a compatible 0.3.x from an incompatible future release.
3. `_invoke_api` calls `ChatAnthropic(model=..., timeout=...)` with a specific keyword contract; a breaking change in that surface would surface only at runtime (the `test_api_error_reraises_as_runtime_error` path), not at install or unit-test time.
4. Because there is no upper bound, environments built months apart can silently diverge.

Adding the manual/CI check `python -c "import importlib.metadata as m; print(m.version('langchain-anthropic'))"` per environment is the practical way to see what actually landed. A follow-on improvement would be to either pin an upper bound in `pyproject.toml` or add a runtime guard alongside `_HAS_LANGCHAIN_ANTHROPIC`.

## Gaps and inconsistencies in the observations

- The pattern search `find_langchain_anthropic_references` returned **0 matches** for `langchain[-_]anthropic|ChatAnthropic|Anthropic`, yet `reasons/llm.py` clearly imports `langchain_anthropic` and `ChatAnthropic`. The search likely did not cover that file (or ran before it existed); treat the "0 references" number as unreliable and re-run scoped to `reasons/`.
- The call sites of `version` in `reasons/metadata.py` and `reasons/cli.py` are not shown, so it's an inference (not proven) that they report the package's own version rather than `langchain-anthropic`.
- `.github/workflows/tests.yml` content is not shown; only the grep result is. The absence of a dependency-install line may mean the workflow doesn't run the extras, or that the grep pattern missed the install mechanism.

## Topics to Explore

- [file] `pyproject.toml` — The exact declaration of `langchain-anthropic>=0.3` under `api` and `llm` extras; the place to add an upper bound or pin.
- [function] `reasons/llm.py:_invoke_api` — The only consumer of `ChatAnthropic`; the runtime point where a version drift would first bite.
- [file] `reasons/metadata.py` — Verify what `version` (imported at line 17) is called on, to confirm it reports the `ftl-reasons` package rather than `langchain-anthropic`.
- [general] `deployment-version-drift` — How `>=0.3` with no upper bound can produce different resolved versions across dev/CI/prod.
- [general] `ci-extras-installation` — Whether `.github/workflows/tests.yml` installs the `api`/`llm` extras, which determines if CI would even notice a version change.

## Beliefs

- `langchain-anthropic-has-lower-only-bound` — `pyproject.toml` declares `langchain-anthropic>=0.3` in both `api` and `llm` extras with no upper bound.
- `llm-py-detects-langchain-anthropic-by-import-only` — `reasons/llm.py` flags availability via `try/except ImportError` (`_HAS_LANGCHAIN_ANTHROPIC`) and never inspects the installed version.
- `invoke-api-requires-langchain-anthropic-presence-not-version` — `_invoke_api` raises `ImportError` only when `_HAS_LANGCHAIN_ANTHROPIC` is `False`; it has no version gate before constructing `ChatAnthropic`.
- `llm-tests-mock-presence-not-version` — `tests/test_llm.py` only patches `_HAS_LANGCHAIN_ANTHROPIC`/`ChatAnthropic`; no test asserts a version check exists.
- `ci-workflow-no-langchain-install-grep` — The grep for `langchain|pip install|uv sync|poetry install` in `.github/workflows/tests.yml` returned zero matches, so the tests workflow does not visibly install or exercise the `langchain-anthropic` extra.
