---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Core patch rule: patch the module whose attribute is looked up at call time, not the module that originally defined the object.

# Core Patch Rule: Patch Where the Name Is Looked Up, Not Where It Was Defined

## The rule

When you monkeypatch a function, patch the namespace where the code under test resolves that name **at call time**. That is usually *not* the module that originally `def`'d it. The test suite in this repo is a textbook illustration of both the rule and one common exception.

## Why: two different binding semantics

Python's import machinery gives you two distinct binding behaviors:

1. **`from X import f`** — at import time, this copies a reference to `f` into the importer's module dict. `caller.f` and `X.f` are two separate entries pointing at the same object. Reassigning one **does not** affect the other. If the caller then does `f(...)`, the lookup happens in `caller.__dict__`.

2. **`import X` / `from . import X`** — this puts the *module object* in the caller's namespace. Both `caller.X` and `X` refer to the same module object, so mutating `X.attr` is visible through either name. If the caller does `X.attr(...)`, the lookup walks the shared module object at call time.

So the concrete rule is:

- `from X import f` → patch `caller_module.f` (a fresh binding was created at import time).
- `import X; X.f()` → patch `X.f` (equivalently `caller_module.X.f`, since they're the same module object).

## Evidence in this repo

### 1. `reasons/ask.py` binds `invoke_model` locally

`inspect_ask_imports` shows `reasons/ask.py` has:

```python
from llm import invoke_model
```

This is a `from … import …` — so at import time, `reasons.ask.invoke_model` is created as its own name pointing at the function object. `reasons.llm.invoke_model` still points at the same object *until someone reassigns it*, but the two dict entries are independent.

The observation also shows `from api import api` — which is `from . import api` (module import), so `reasons.ask.api` and `reasons.api` are *the same module object*. That's why patching `reasons.api.something` would work for code that goes through `api.something`, but patching `reasons.llm.invoke_model` would not affect `reasons.ask.invoke_model`.

### 2. Tests correctly patch `reasons.ask.invoke_model`

Almost every LLM mock in `tests/test_ask.py` uses the lookup-site path:

```python
# TestAskNoBeliefs.test_empty_network_llm_declines
with patch("reasons.ask.invoke_model", return_value=refusal):
    result = ask("what is the meaning of life", db_path=db_path)
```

```python
# TestAskNoBeliefs.test_timeout_after_successful_tool_search_returns_beliefs
with patch("reasons.ask.invoke_model", side_effect=mock_invoke):
    result = ask("zzzznothing", db_path=db_path)
```

```python
# TestAskWithMockedLLM.test_tool_call_then_answer
with patch("reasons.ask.invoke_model", side_effect=mock_invoke):
    result = ask("how does retraction work?", db_path=db_path)
```

If any of these had been written as `patch("reasons.llm.invoke_model", …)`, the patch would only mutate `reasons.llm.__dict__`. `ask()` still resolves `invoke_model` from `reasons.ask.__dict__`, finds the original function, and calls it. The test would appear to "pass" only if the real LLM happened to return the mock string — usually it would just hang or shell out to `claude`.

### 3. Tests correctly patch `reasons.llm.shutil.which` (the exception case)

```python
# TestInvokeClaude.test_claude_not_in_path
def test_claude_not_in_path(self):
    with patch("reasons.llm.shutil.which", return_value=None):
        with pytest.raises(FileNotFoundError, match="claude"):
            _invoke_claude("test prompt")
```

Here the target is the *definition-side* module, not `reasons.ask`. That is correct because `reasons/llm.py` imports `shutil` as a module and resolves `shutil.which(...)` via an attribute lookup at call time. The lookup happens in `reasons.llm`'s namespace, so that's what has to be patched. The rule is still satisfied: patch the module whose attribute is looked up at call time (which here happens to be `reasons.llm`).

Note the contrast with `invoke_model`: if `reasons/llm.py` had done `from shutil import which` and then called bare `which(...)`, the patch target would have to be `reasons.llm.which` — patching `shutil.which` would be a no-op.

### 4. `run_cli` patches `sys` at the module level

```python
# tests/test_ask.py, run_cli helper
with patch.object(sys, "argv", argv), \
     patch.object(sys, "stdout", stdout), \
     patch.object(sys, "stderr", stderr):
    try:
        main()
```

`reasons/cli.py`'s `main()` reads `sys.argv`, `sys.stdout`, `sys.stderr` at call time (the standard idiom), not via `from sys import argv`. So patching the `sys` module attributes is correct — again, "the module whose attribute is looked up at call time."

## What the observations don't cover (be careful)

- **`reasons/llm.py` source wasn't provided.** We infer `shutil.which` is looked up there because `TestInvokeClaude.test_claude_not_in_path` patches `reasons.llm.shutil.which`, but we don't see the exact call site. If that assumption is wrong, the test is arguably wrong; worth confirming.
- **The exact line in `reasons/ask.py` where `ask()` calls `invoke_model(...)` isn't visible** — only the import is shown. The rule's claim (that the call uses the local binding) is consistent with the test patches, not directly evidenced by the file.
- **`search_test_patching` returned `total_count: 0`** for `patch\(|monkeypatch|Mock|MagicMock`. That is clearly inconsistent with `read_test_ask`, which contains `from unittest.mock import patch` and several `with patch(...)` blocks. Treat that search result as unreliable (likely a scoping bug in the search) and rely on the file contents.
- **`.claude/skills/reasons/SKILL.md` was not read.** `search_patch_guidance` also found no matches for `patch|call time|looked up|monkeypatch`, so there's apparently no explicit guidance doc — the rule lives in the test code itself.
- **Line numbers.** The `tests/test_ask.py` content is provided from `start_line: 0`; patch calls appear starting around the `run_cli` helper (`~lines 24–37`) and inside `TestInvokeClaude`, `TestAskNoBeliefs`, and `TestAskWithMockedLLM`. Method names above are exact.

## The corollary a future refactor could break

If someone changes `reasons/ask.py` from:

```python
from llm import invoke_model
…
invoke_model(prompt)
```

to:

```python
from . import llm
…
llm.invoke_model(prompt)
```

then the *correct* patch target flips from `reasons.ask.invoke_model` to `reasons.llm.invoke_model` — because the lookup now goes through the shared `llm` module object at call time. Every test above would have to change in lockstep. The rule "patch where the name is looked up at call time" predicts this; a rule like "always patch `reasons.ask.*`" would not.

## Topics to Explore

- [file] `reasons/llm.py` — Verify the actual `shutil.which(...)` call site and confirm that `from unittest.mock import patch` targets (`reasons.llm.shutil.which`) match.
- [function] `reasons/ask.py:ask` — Locate the exact `invoke_model(...)` call to confirm it uses the module-level binding, not a nested alias.
- [file] `reasons/ask.py` — Compare the two import styles (`from llm import invoke_model` vs `from api import api`) and where each is used, to see which are patchable at the definition site vs. only at the call site.
- [file] `reasons/cli.py:main` — Confirm `sys.argv` / `sys.stdout` / `sys.stderr` are read via module attribute access, not via `from sys import …`.
- [general] `from-import-vs-import-patching` — Practice distinguishing the two cases on a scratch module to internalize the rule.

## Beliefs

- `ask-binds-invoke-model-at-import` — `reasons/ask.py` imports `invoke_model` via `from llm import invoke_model`, creating a separate binding in `reasons.ask.__dict__`; the correct patch target for LLM mocking is `reasons.ask.invoke_model`.
- `llm-resolves-shutil-which-at-call-time` — Tests patch `reasons.llm.shutil.which` because `reasons/llm.py` resolves `shutil.which` as a module attribute at call time.
- `run-cli-patches-sys-module-attributes` — `tests/test_ask.py::run_cli` patches `sys.argv`, `sys.stdout`, and `sys.stderr` via `patch.object(sys, …)`, matching `reasons/cli.py:main`'s call-time attribute reads.
- `pg-api-fixture-has-database-url` — `tests/conftest.py::pg_api` skips when `DATABASE_URL` is unset and deletes rows by `domain_id` across five tables for cleanup.
- `search-test-patching-is-unreliable` — `search_test_patching` reported zero matches despite `tests/test_ask.py` containing `from unittest.mock import patch` and multiple `patch(...)` calls, so its zero result should not be trusted.
