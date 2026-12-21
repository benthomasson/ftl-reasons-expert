---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Find callers of the function that returns `MODEL_COMMANDS[model]` and check whether they copy or mutate the returned list.

# Callers of `resolve_model_cmd()` and the `MODEL_COMMANDS[model]` aliasing question

**Short answer:** The function is `resolve_model_cmd()` in `reasons/llm.py` (defined at line 170; the shared-list return is `reasons/llm.py:182`). It returns the **live list object** from the module-level `MODEL_COMMANDS` dict — no copy — but only for the two bare names `"claude"` and `"gemini"`. Every caller visible in the observations treats that list as read-only: the tests only do `==` comparisons, and the production caller `invoke_model()` passes it straight to `subprocess.run()` with the prompt on stdin. **Nobody copies, nobody mutates — today.** It's a latent hazard, not an active bug.

One honest caveat up front: `invoke_model()`'s body lives in lines 200–327 of `reasons/llm.py`, which the observations didn't capture, so the production-path verdict rests on test assertions rather than direct reading.

## 1. The function: two branches share state, three don't

```python
# reasons/llm.py:49-52
MODEL_COMMANDS = {
    "claude": ["claude", "-p", "--output-format", "json"],
    "gemini": ["gemini", "--skip-trust", "-o", "json", "-p", ""],
}
```

```python
# reasons/llm.py:181-182
if model in MODEL_COMMANDS:
    return MODEL_COMMANDS[model]      # ← alias, not a copy
```

The other success paths construct fresh list literals per call (`claude:<model>`, `gemini:<model>`, `ollama:<model>` — llm.py:183–191). So the exposure is narrow and specific:

- `resolve_model_cmd("claude")` returns **the same object** on every call (`x is y` → True).
- `resolve_model_cmd("claude:sonnet")` returns a brand-new list each time.

The concrete failure mode: any caller doing `cmd = resolve_model_cmd("claude"); cmd.append(...)` — or `+=`, or index assignment — permanently poisons the dict for every subsequent `invoke_model("claude")` in the process.

## 2. Direct `MODEL_COMMANDS` usage: exhaustively ruled out as mutation sites

The repo-wide grep found exactly **four** occurrences, all in `reasons/llm.py`:

| Line | Code | Mutates? |
|---|---|---|
| 49 | `MODEL_COMMANDS = {` (definition) | — |
| 181 | `if model in MODEL_COMMANDS:` | no (membership test) |
| 182 | `return MODEL_COMMANDS[model]` | no (read) |
| 195 | `list(MODEL_COMMANDS)` | no — copies the **keys** |

Line 195 is the only "write-adjacent" usage: it builds the `available` list for the `ValueError` message. Iterating a dict yields keys, so `list(MODEL_COMMANDS)` produces a fresh `["claude", "gemini"]`, then `+`-concatenation builds yet another fresh list with the placeholder strings. The value lists are never touched. **No direct mutation of `MODEL_COMMANDS` exists anywhere in the repo.**

## 3. The callers

### 3a. Production: `invoke_model()` — body not observed

`invoke_model` and `_invoke_api` live past line 200 (file is 327 lines; only the first 200 were read). The observations never show `invoke_model` calling `resolve_model_cmd` directly — it could theoretically inline the command. But the evidence strongly implies delegation: the docstring's stated purpose ("Resolve a model name to a CLI command list"), and the exact-match test assertions. Those assertions pin the behavior:

- **`TestInvokeModel.test_invokes_subprocess`** asserts `mock_run.call_args[0][0] == ["claude", "-p", "--output-format", "json"]` — the canonical list reaches `subprocess.run` as the command. If `invoke_model` appended flags or spliced the prompt into argv, this would fail.
- **The prompt travels over stdin**: `args[1]["input"] == "hello"`. The module docstring confirms ("CLI-based models pipe prompts to stdin"), and the gemini command even carries an explicit empty placeholder — `[..., "-p", ""]` — consistent with stdin piping rather than in-place prompt insertion (which would be an index-assignment mutation).
- **`test_missing_binary_raises`** patches `reasons.llm.shutil.which`, implying a `shutil.which(cmd[0])` existence check — a read.
- **`test_ollama_command`** (tests/test_llm.py:86) pins `["ollama", "run", "gemma3:4b"]` — though the ollama path returns a fresh list anyway.

So for the tested paths (`claude`, `ollama`), `invoke_model` **neither copies nor mutates**. Unverifiable from the observations: untested branches inside `invoke_model` (notably, there's no gemini invoke test in the captured 200 lines of `tests/test_llm.py`).

### 3b. Tests: read-only

`TestResolveModelCmd` (tests/test_llm.py, from ~line 24) is nine tests of pure `==` comparisons against fresh list literals, plus `pytest.raises(ValueError)` checks. Equality comparison doesn't mutate. Note these tests also act as tripwires: a poisoned `MODEL_COMMANDS` would fail `test_resolve_claude` / `test_resolve_gemini` — but only if the poisoning happened before them in test order. Also, since they compare by `==` (not `is`), a defensive-copy change at line 182 would be invisible to them.

### 3c. The shim: `reasons_lib/llm.py`

A 3-line backwards-compatibility shim: `from reasons.llm import *`. No `__all__` is defined in the first 200 lines of `reasons/llm.py`, so the public `resolve_model_cmd` is re-exported. Any consumer importing through the shim gets the **same module object**, hence the same shared lists. Whether such callers exist is unknown.

### 3d. The search that found nothing — and what that actually means

The `command(` call-site grep returned **0 matches**, but that proves nothing about our question: the function is named `resolve_model_cmd`, and `resolve_model_cmd(` contains the substring `cmd(`, not `command(`. (The `def .*[Cc]ommand` hits — `reasons/mcp_client.py:36`'s `__init__(self, command)` and `reasons/cli.py:1399`'s `_require_sqlite(args, command_name)` — are red herrings: MCP server commands and CLI subcommand names, not model command lists.) What's genuinely missing is a repo-wide grep for `resolve_model_cmd(`.

## 4. Verdict table

| Caller | Copies? | Mutates? | Evidence |
|---|---|---|---|
| `invoke_model` (claude/ollama paths) | no | no | test assertions pin exact argv + stdin prompt |
| `invoke_model` (gemini path) | ? | ? | body unobserved; no gemini invoke test visible |
| `TestResolveModelCmd` | no | no | `==` comparisons only |
| error path in `resolve_model_cmd` (llm.py:195) | copies keys only | no | builds the "Available: [...]" message |
| shim consumers (`reasons_lib/llm.py`) | ? | ? | not enumerated |

## 5. Risk and the cheap fix

Two things make this sharper than a style nit:

1. **Blast radius**: corruption is process-wide and persistent — every later `claude`/`gemini` invocation would run a subtly wrong command.
2. **Threads**: the module is explicitly written for concurrent use — `_cost_lock = threading.Lock()` guards all `_cost_tracker` access across `reset_cost_tracker`, `get_cost_summary`, `format_cost_summary`, and `_record_cost`. `MODEL_COMMANDS` gets no equivalent protection.

The one-line fix makes the bare-name branches consistent with the prefixed branches:

```python
# reasons/llm.py:182
return list(MODEL_COMMANDS[model])
```

Tuples would also work (`subprocess.run` accepts any sequence) but would break the `== [...]` assertions in `TestResolveModelCmd`, since `list == tuple` is `False`. `list(...)` is the zero-test-churn option.

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — The primary production caller sits in the unread lines 200–327; read it to confirm it delegates to `resolve_model_cmd` and to rule out mutation in untested branches (especially any gemini-specific handling).
- [general] `resolve-model-cmd-call-sites` — Grep the repo for `resolve_model_cmd(` (and `from reasons_lib.llm import`) to enumerate every caller; the earlier `command(` search returned 0 matches because the name ends in `_cmd(`, so it proved nothing.
- [file] `reasons/cli.py` — A 1400+-line CLI module that's unexamined; check whether it resolves model names directly (e.g., validating a `--model` flag) or only goes through `invoke_model`.
- [general] `thread-safety-of-llm-module` — `reasons/llm.py` already locks `_cost_tracker`; assess whether concurrent `invoke_model` calls make the unlocked, shared `MODEL_COMMANDS` lists a real race risk or merely a theoretical one.
- [general] `shared-constant-hygiene` — Decide whether module-level constant lists returned by reference should be defensively copied at `reasons/llm.py:182` or converted to tuples; note the tuple route breaks the `== [...]` assertions in `TestResolveModelCmd`.

## Beliefs

- `resolve-model-cmd-aliases-model-commands` — For the bare names "claude" and "gemini", `resolve_model_cmd` (reasons/llm.py:182) returns the live list object stored in `MODEL_COMMANDS`, not a copy; all prefixed model strings get freshly constructed lists.
- `model-commands-has-no-direct-mutators` — The only four repo-wide references to `MODEL_COMMANDS` (reasons/llm.py:49, 181, 182, 195) are read-only; line 195's `list(MODEL_COMMANDS)` copies the dict's keys to build the ValueError message.
- `cli-prompts-travel-via-stdin` — `invoke_model` passes the prompt via `subprocess.run`'s `input=` kwarg (stdin) rather than splicing it into the command list, so callers never need to mutate the resolved list.
- `reasons-lib-shim-reexports-resolve-model-cmd` — `reasons_lib/llm.py` re-exports all public names from `reasons.llm` via `import *`, including `resolve_model_cmd`, so shim consumers share the same `MODEL_COMMANDS` list objects.
- `cost-lock-signals-concurrent-callers` — `reasons/llm.py` serializes all `_cost_tracker` access with a module-level `threading.Lock`, so LLM calls are expected from multiple threads; the shared `MODEL_COMMANDS` lists have no equivalent protection.
