---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Look for tests that exercise model command retrieval and global registry isolation.

# Model command retrieval and global state isolation in `tests/test_llm.py`

## Direct answer

Both concerns are covered in `tests/test_llm.py` (470 lines total; the observation captured lines 0–400):

1. **Model command retrieval** — `TestResolveModelCmd` (≈ lines 23–55) and `TestResolveModelCmdApiModels` (≈ lines 139–153) test `resolve_model_cmd` as a pure spec→argv mapping, and `TestInvokeModel` (≈ lines 58–136) re-exercises the retrieved argv end-to-end against a mocked `subprocess.run`.
2. **Global state isolation** — there is **no model registry** in `reasons/llm.py` (greps for `registry`, `command`, and `global |_MODELS|_COMMANDS|_CONFIG` all returned zero matches there). What the tests actually isolate is module-global state in `reasons.llm`: the Langfuse handler singleton (`_langfuse_handler` / `_langfuse_checked`), the cost tracker, and the process environment.

## 1. Model command retrieval

`TestResolveModelCmd` pins the full mapping from model spec string to argv list:

| Spec | Expected argv |
|---|---|
| `claude` | `["claude", "-p", "--output-format", "json"]` |
| `claude:sonnet` / `claude:claude-sonnet-4-6` | inserts `--model <name>` |
| `gemini` | `["gemini", "--skip-trust", "-o", "json", "-p", ""]` |
| `gemini:flash` | inserts `-m flash` |
| `ollama:gemma3:4b` | `["ollama", "run", "gemma3:4b"]` (colon-tag intact) |
| `gpt-4` (unknown) | `ValueError` matching `"Unknown model"` |

Two things make this suite more than a happy-path table:

- **Boundary tests** (`TestResolveModelCmdApiModels`): `api:` and `vertex:` prefixed specs are deliberately *not* resolvable to CLI commands — they raise the same `ValueError`, and `test_error_message_lists_api_models` asserts the error message itself advertises the `api:<model>` and `vertex:<model>` alternatives.
- **Dispatch split** (`TestInvokeModelApiDispatch`): `invoke_model` routes `api:`/`vertex:` specs to `_invoke_api` (default timeout **300**, asserted via `mock.assert_called_once_with("hello", "api:...", 300)`), while `test_claude_still_uses_subprocess` confirms plain `claude` keeps going through the CLI path.

Retrieval is verified end-to-end in `TestInvokeModel`: `test_invokes_subprocess` asserts `mock_run.call_args[0][0] == ["claude", "-p", "--output-format", "json"]` and `test_ollama_command` asserts `["ollama", "run", "gemma3:4b"]` — i.e., the command `invoke_model` retrieved was exactly what reached `subprocess.run`, with the right `input` and `timeout` kwargs. Note the mocking discipline: `patch("reasons.llm.shutil.which", ...)` patches the name *where it's used*, not the stdlib globally.

## 2. Global state isolation

Three distinct isolation mechanisms are on display:

**a) Manual setup/teardown — `TestLangfuseHandler`.** `reasons.llm` lazily caches a Langfuse callback handler in module attributes `_langfuse_handler` / `_langfuse_checked`. The class scrubs both around every test:

```python
def setup_method(self):
    llm_module._langfuse_handler = None
    llm_module._langfuse_checked = False
```

The caching semantics themselves are the subject of `test_handler_singleton` (`first is second`, constructor `assert_called_once()`). Notably, `TestInvokeApi` uses a different mechanism — `patch.object(llm_module, "_langfuse_checked", True)` and `patch.object(llm_module, "_langfuse_handler", None)` — which both isolates the test *and* prevents the real lazy-init from running mid-test, with automatic restore on exit. `test_langfuse_callback_passed_to_invoke` goes further and injects a mock handler, asserting it lands in `invoke(config={"callbacks": [mock_handler]})`.

**b) Reset-before-assert — `TestParseCliJson`.** The token/cost accumulator read via `get_cost_summary()` is module-global. Every test calls `reset_cost_tracker()` *before* invoking `_parse_cli_json`, then asserts exact tallies (e.g., `input_tokens == 350` = 50 + 200 cache-creation + 100 cache-read). This makes the tests order-independent even though the earlier `TestInvokeModel` claude tests push (zero-cost) usage payloads through the same parsing path without ever resetting.

**c) Environment isolation.** The environment is treated as global state too: `patch.dict("os.environ", ...)` for `LANGFUSE_PUBLIC_KEY`, `GOOGLE_CLOUD_PROJECT`/`GOOGLE_CLOUD_REGION` (including a nested double-`patch.dict` dance in `test_vertex_default_region` to delete the region var), and `test_strips_claudecode_env`, which verifies `invoke_model` strips `CLAUDECODE` from the subprocess env while preserving `HOME`.

**What's absent:** `tests/conftest.py` has *no autouse fixture* resetting `reasons.llm` state. Its isolation guarantees live at a different level — `pytest_sessionstart`/`pytest_sessionfinish` (≈ lines 25–40) snapshot the repo root and fail the session if tests leave new files behind, and `pg_api` (≈ line 47) gives each PG test a unique `domain_id` with table cleanup. So llm global-state isolation rests entirely on per-class discipline in `test_llm.py`; a new test elsewhere that triggers `_get_langfuse_handler()` without patching could pollute subsequent tests.

## 3. Disambiguation: "registry" means something else here

The repo-wide grep for `registry|REGISTRY` (9 matches) hits only the **beliefs.md registry** domain: `reasons/import_beliefs.py:209–211` (`deps_in_registry`), `reasons/api.py:1966` ("Import a beliefs.md registry into the RMS network"), `reasons/cli.py:3786` (`import-beliefs` subparser), `reasons/pg.py:2423–2424`, plus `tests/test_import_beliefs.py:265` (`test_import_real_registry`) and `tests/test_import_json.py:147`. If "global registry isolation" referred to *those*, the relevant tests weren't observed beyond these line references.

## 4. Gaps in the observations

- `tests/test_llm.py` was read only to line 400 of 470. `_record_cost` and `format_cost_summary` are imported (lines 14–15) but never referenced in the visible portion — their tests are presumably in the truncated tail, which also cuts off mid-`TestParseCliJson` (`test_gemini_submodel_json`).
- `reasons/llm.py` itself was never read, and its greps are oddly empty: `command` → 0 matches (consistent with `resolve_model_cmd`/"cmd" naming), but `global |_MODELS|_COMMANDS|_CONFIG` → 0 matches is surprising given the tests prove `_langfuse_handler`/`_langfuse_checked` exist as module attributes and get reassigned. Either the singleton is managed without a `global` statement (mutable container, `globals()` access) or the grep was mis-scoped — reading the module is the only way to settle it.

## Topics to Explore

- [function] `reasons/llm.py:resolve_model_cmd` — The spec→argv mapping under test; confirm whether it's hard-coded branching or a lookup table, and why `api:`/`vertex:` are deliberately excluded from it.
- [file] `reasons/llm.py` — See how `_langfuse_handler`/`_langfuse_checked` and the cost tracker are actually stored and mutated; the empty `global `-keyword grep is inconsistent with the tests reassigning them.
- [file] `tests/test_llm.py` — The unobserved tail (≈ lines 400–470) should contain the `_record_cost` and `format_cost_summary` tests that are imported but never exercised in the visible portion.
- [file] `tests/test_import_beliefs.py` — Home of `test_import_real_registry` (line 265) and the only tests exercising the actual "registry" concept in this repo (beliefs.md import).
- [general] `global-state-reset-strategy` — Whether the manual setup/teardown plus reset-before-assert pattern should be centralized into an autouse conftest fixture for `reasons.llm` module state.

## Beliefs

- `resolve-model-cmd-is-pure-mapping` — `resolve_model_cmd` translates model specs (claude, gemini, ollama, with optional `:submodel` suffixes) into argv lists with no side effects, raising `ValueError("Unknown model ...")` for anything else.
- `invoke-model-dispatches-api-and-vertex-prefixes` — `invoke_model` routes `api:`/`vertex:`-prefixed models to `_invoke_api` (default timeout 300) and all other models through `resolve_model_cmd` plus `subprocess.run`.
- `langfuse-handler-is-module-global-singleton` — `reasons.llm` caches its Langfuse callback handler in module attributes `_langfuse_handler`/`_langfuse_checked`, and `TestLangfuseHandler` resets both in `setup_method` and `teardown_method` to keep the singleton from leaking between tests.
- `cost-tracker-reset-is-manual` — The token/cost accumulator in `reasons.llm` is module-global and only cleared by an explicit `reset_cost_tracker()` call; `tests/conftest.py` provides no autouse reset for it.
- `registry-term-scoped-to-beliefs` — The term "registry" in this codebase refers exclusively to beliefs.md registries (`reasons/api.py:1966`, `reasons/cli.py:3786`, `reasons/import_beliefs.py:209`), never to model or command configuration.
