---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Explores the risk of returning shared lists from `MODEL_COMMANDS` and whether callers copy before modification.

## Risk of shared lists from `MODEL_COMMANDS`

`MODEL_COMMANDS` is a module-level dict defined at `reasons/llm.py:49`. The accessor around `reasons/llm.py:181-182` does:

```python
if model in MODEL_COMMANDS:
    return MODEL_COMMANDS[model]
```

That returns the exact object stored in the dict. If `MODEL_COMMANDS[model]` is a list, every caller receives the same shared list. There is no defensive copy at the return site.

The practical risk is aliasing:

- A caller that does `commands = get_model_commands(model)` and then mutates `commands` — for example `commands.append(...)`, `commands.remove(...)`, or `commands[0] = ...` — mutates the process-wide registry.
- Later callers for the same model would observe the mutation.
- Tests could leak state across cases unless the registry is reset.
- Even read-only callers are safe only by convention; the API does not enforce it.

The other observed usage, `list(MODEL_COMMANDS)` at `reasons/llm.py:195`, is a shallow copy of the dictionary’s **keys**, not a copy of the per-model command lists. That is safe if the intent is to enumerate model names, but it does not mitigate the shared-list risk from `MODEL_COMMANDS[model]`.

Whether callers copy before modification is **not established by the observations**. The grep for `MODEL_COMMANDS` only shows direct symbol references inside `reasons/llm.py`; it does not show calls to the accessor at lines 181–182, because those calls would use the function name rather than `MODEL_COMMANDS`. `reasons/cli.py` and `reasons_lib/cli.py` do not show `MODEL_COMMANDS` usage in the observed portions, but the accessor callers and mutation behavior are still missing.

What is missing to fully answer the question:

- The full definition of `MODEL_COMMANDS` at `reasons/llm.py:49` onward, to confirm whether values are mutable lists.
- The name and callers of the function containing `reasons/llm.py:181-182`.
- Caller code that receives `MODEL_COMMANDS[model]`, to see whether it does `list(...)`, `tuple(...)`, or mutates in place.
- Tests covering model-command access, especially for global-state contamination.

## Topics to Explore

- [file] `reasons/llm.py` — Inspect the full `MODEL_COMMANDS` definition and the accessor at lines 181–182 to confirm value types and return behavior.
- [general] `model-command-accessor-callers` — Find callers of the function that returns `MODEL_COMMANDS[model]` and check whether they copy or mutate the returned list.
- [general] `model-command-immutability` — Determine whether `MODEL_COMMANDS` values are lists, tuples, or other containers, since mutation risk depends on mutability.
- [file] `reasons/cli.py` — Review the full CLI file for any model-command consumption paths that may mutate shared state.
- [general] `model-command-tests` — Look for tests that exercise model command retrieval and global registry isolation.

## Beliefs

- `model-commands-is-module-level-mapping` — `MODEL_COMMANDS` is defined as a module-level dict at `reasons/llm.py:49`.
- `model-commands-accessor-returns-shared-value` — The code at `reasons/llm.py:182` returns `MODEL_COMMANDS[model]` directly without copying.
- `list-model-commands-copies-keys-not-values` — `list(MODEL_COMMANDS)` at `reasons/llm.py:195` creates a new list of dictionary keys and does not copy per-model command lists.
- `model-commands-direct-references-are-in-llm-py` — All observed direct `MODEL_COMMANDS` references are in `reasons/llm.py`.
- `model-command-mutation-risk-requires-mutable-values` — The shared-list mutation risk exists only if `MODEL_COMMANDS[model]` values are mutable containers; the provided observations do not show the value definitions.
