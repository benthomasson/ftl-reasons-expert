---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Determine whether `MODEL_COMMANDS` values are lists, tuples, or other containers, since mutation risk depends on mutability.

## Answer: The values are plain lists — fully mutable

At `reasons/llm.py:49-52`:

```python
MODEL_COMMANDS = {
    "claude": ["claude", "-p", "--output-format", "json"],
    "gemini": ["gemini", "--skip-trust", "-o", "json", "-p", ""],
}
```

Both values are Python **lists**, not tuples or any frozen container type. That means there are two layers of mutability in play:

1. **The dict itself** — entries could be added, removed, or rebound at runtime.
2. **Each value** — a list whose elements can be appended to, replaced, or reordered in place.

Since the name `MODEL_COMMANDS` appears exactly four times, all in `reasons/llm.py` (lines 49, 181, 182, 195), and is never rebound, layer 1 is dormant. The interesting question is layer 2.

## Where the shared references escape

`resolve_model_cmd()` is the only code that hands these lists to callers:

```python
if model in MODEL_COMMANDS:          # line 181
    return MODEL_COMMANDS[model]     # line 182 — by reference, no copy
```

Line 182 returns the **same list object** stored in the module-level dict. If a caller does `cmd.append(...)` or `cmd += flags`, that mutation writes through to `MODEL_COMMANDS` and silently changes what every *subsequent* call to `resolve_model_cmd("claude")` returns — including from other threads, which matters because this module is clearly built for concurrent use (it imports `threading` and guards `_cost_tracker` with `_cost_lock`).

Contrast the neighboring patterns in the same function:

- The `claude:`, `gemini:`, and `ollama:` submodel branches construct **fresh list literals** on every call, so they carry no cross-call state. The sharing risk is confined to exactly the two dict entries.
- Line 195, `list(MODEL_COMMANDS)`, copies the *keys* into a new list for the error message — safe. It's specifically the un-copied `MODEL_COMMANDS[model]` at line 182 that exposes the mutable value.

## Does anything actually mutate today?

No. The repo-wide sweep for subscript-assignment and mutating method calls (`.append`, `.extend`, `.update`, `.pop`, etc.) on `MODEL_COMMANDS` produced exactly one match: the read at line 182. The test suite never references `MODEL_COMMANDS` by name either. So the risk is **latent, not active** — it hinges entirely on what consumers do with the returned list.

Two contract details make the latent risk more plausible than it sounds:

- The signature is `def resolve_model_cmd(model: str) -> list[str]` — the annotation is the *mutable* `list[str]`, not `Sequence[str]` or `tuple[str, ...]`. Callers reading that type will reasonably assume in-place mutation is fair game.
- `reasons_lib/llm.py` is a one-line shim: `from reasons.llm import *`. `MODEL_COMMANDS` is a public (non-underscore) name, so unless `reasons/llm.py` defines an `__all__` excluding it, external code can import and mutate the table directly from either module path.

## What the observations don't cover

Only the first 200 of 327 lines of `reasons/llm.py` are shown. The docstring says "CLI-based models pipe prompts to stdin and read responses from stdout" — the subprocess invocation code that consumes `resolve_model_cmd`'s return value almost certainly lives in the unseen lines 200-327. That's the deciding evidence: if it does `cmd = resolve_model_cmd(model)` followed by `cmd.append(prompt_arg)` before spawning the process, the mutation risk is real; if the list is passed to `subprocess` untouched, it's currently hypothetical. Also unseen: whether `__all__` exists, which settles the re-export question above.

If the risk turns out to be real, the fixes are cheap: make the values tuples and tighten the annotation to `Sequence[str]`, return `list(MODEL_COMMANDS[model])` per call, or wrap the whole table in `types.MappingProxyType`.

## Topics to Explore

- [file] `reasons/llm.py` — The unseen lines 200-327 contain the CLI/subprocess invocation path; verify whether the list returned by `resolve_model_cmd` gets appended to or extended before a process is spawned.
- [function] `reasons/llm.py:resolve_model_cmd` — The mutation boundary: line 182 returns shared dict values by reference while every submodel branch returns fresh lists.
- [file] `reasons_lib/llm.py` — The `import *` shim; check whether `reasons/llm.py` defines `__all__` and whether `MODEL_COMMANDS` is exposed to package consumers.
- [general] `immutability-hardening` — Compare tuple values, per-call `list(...)` copies, and `types.MappingProxyType` as ways to make the command table tamper-proof.
- [general] `thread-safety-of-module-state` — The module locks `_cost_tracker` with `_cost_lock` but `MODEL_COMMANDS` is unguarded; assess whether concurrent LLM calls could race on the shared command lists.

## Beliefs

- `model-commands-values-are-mutable-lists` — `MODEL_COMMANDS` (reasons/llm.py:49) maps model names to Python lists, not tuples, so both the dict and its values are mutable.
- `resolve-model-cmd-returns-shared-reference` — `resolve_model_cmd` (reasons/llm.py:182) returns the stored list by reference rather than a copy, so caller-side mutation persists in module state for all future calls.
- `no-code-mutates-model-commands` — A repo-wide search for assignment and mutating method calls on `MODEL_COMMANDS` found no matches; the only subscript access is the read at line 182.
- `resolve-model-cmd-produces-fresh-lists-for-submodels` — The `claude:`, `gemini:`, and `ollama:` branches in `resolve_model_cmd` build new list literals per call, so only the two dict entries are shared across calls.
- `resolve-model-cmd-annotated-as-mutable-list` — `resolve_model_cmd`'s return annotation is `list[str]`, signaling to callers and type checkers that in-place mutation of the returned command is permissible.
