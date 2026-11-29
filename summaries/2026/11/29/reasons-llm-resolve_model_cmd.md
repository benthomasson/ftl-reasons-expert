---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Function: resolve_model_cmd in reasons/llm.py

# `resolve_model_cmd`

## Purpose

`resolve_model_cmd` converts a model identifier string into an argument vector for a local CLI subprocess.

It exists to separate **model-name parsing** from **process execution** and **API dispatch**:

- CLI-backed models such as `claude`, `gemini`, and `ollama:<model>` are mapped to command lists.
- API-backed models such as `api:<model>`, `vertex:<model>`, and `openai:<model>` are handled elsewhere in `invoke_model`.
- The returned command does **not** include the prompt; callers pass the prompt separately, typically through `subprocess.run(..., input=prompt)`.

## Contract

### Preconditions

- `model` is expected to be a `str`.
- The caller should pass either:
  - an exact named model in `MODEL_COMMANDS`, currently `"claude"` or `"gemini"`,
  - a supported CLI prefix: `claude:`, `gemini:`, or `ollama:`,
  - or an API model only if the caller is prepared to handle a `ValueError`.
- API-based model specs are expected to be intercepted by `invoke_model` before this function is called.

### Postconditions

- For recognized CLI models, returns a `list[str]` suitable as `argv` for `subprocess.run`.
- The first element is the intended executable name, e.g. `"claude"`, `"gemini"`, or `"ollama"`.
- The returned command does **not** contain the prompt text.
- For exact named models, the returned list is the **same mutable list object** stored in the global `MODEL_COMMANDS` dict, not a copy.
- For prefixed models, a new list is constructed.

### Invariants / assumptions

- Matching is case-sensitive.
- Whitespace is not stripped.
- Submodel parsing uses `split(":", 1)`, so additional colons remain in the submodel/model name.
- Empty submodels are not rejected. For example, `"claude:"` returns a command with an empty `--model` argument.
- The function does not verify that the CLI binary exists.
- The function does not verify that the CLI flags are valid for the installed CLI version.
- The function does not validate that `model` is actually a string.

## Parameters

### `model: str`

A model selector string.

Supported and recognized forms:

- `"claude"` — returns the predefined Claude CLI command from `MODEL_COMMANDS`.
- `"gemini"` — returns the predefined Gemini CLI command from `MODEL_COMMANDS`.
- `"claude:<submodel>"` — returns a Claude command with `--model <submodel>`.
- `"gemini:<submodel>"` — returns a Gemini command with `-m <submodel>`.
- `"ollama:<model>"` — returns `["ollama", "run", "<model>"]`.

Notable edge cases:

- `"ollama:gemma3:4b"` works because only the first colon is split; the model name becomes `"gemma3:4b"`.
- `"claude:foo:bar"` produces submodel `"foo:bar"`.
- `"claude:"` produces submodel `""`.
- `"openai:<model>"` raises a specific `ValueError`.
- `"openai"` without a colon is not special; it falls through to the unknown-model error.
- `"api:<model>"` and `"vertex:<model>"` are not handled here; direct calls fall through to the unknown-model error.
- `" claude"` or `"claude "` are unknown because no whitespace normalization occurs.

## Return Value

Returns a `list[str]` containing the CLI command and arguments.

Examples:

```python
resolve_model_cmd("claude")
# ["claude", "-p", "--output-format", "json"]

resolve_model_cmd("claude:sonnet")
# ["claude", "-p", "--model", "sonnet", "--output-format", "json"]

resolve_model_cmd("gemini:gemini-2.5-flash")
# ["gemini", "--skip-trust", "-m", "gemini-2.5-flash", "-o", "json", "-p", ""]

resolve_model_cmd("ollama:gemma3:4b")
# ["ollama", "run", "gemma3:4b"]
```

The caller must still:

- supply the prompt through stdin,
- verify that the executable exists in `PATH`,
- handle missing binaries,
- parse command output according to the model family,
- avoid mutating the returned list when it came from `MODEL_COMMANDS`.

## Algorithm

1. Check whether `model` is an exact key in `MODEL_COMMANDS`.
   - If yes, return the mapped command list directly.
2. If `model` starts with `"claude:"`:
   - Extract everything after the first colon.
   - Return a Claude command with `--model <submodel>` and JSON output.
3. If `model` starts with `"gemini:"`:
   - Extract everything after the first colon.
   - Return a Gemini command with `-m <submodel>`, JSON output, and `-p ""`.
4. If `model` starts with `"ollama:"`:
   - Extract everything after the first colon.
   - Return `["ollama", "run", <model>]`.
5. If `model` starts with `"openai:"`:
   - Raise `ValueError`, because OpenAI models are invoked through the API path, not a CLI subprocess.
6. Otherwise:
   - Build an “available models” list.
   - Raise `ValueError(f"Unknown model: {model}. Available: {available}")`.

The order matters:

- `"openai:"` is checked before the generic unknown fallback.
- `"api:"` and `"vertex:"` are not checked explicitly.
- `"openai:<model>"` gets a specific error, while `"api:<model>"` and `"vertex:<model>"` get the generic unknown-model error if passed directly.

## Side Effects

The function performs no I/O and spawns no subprocesses.

It does read the global `MODEL_COMMANDS` dictionary. For exact named models, it returns the stored list object directly. That means:

```python
cmd = resolve_model_cmd("claude")
cmd.append("--something")
# This mutates MODEL_COMMANDS["claude"] for all future calls.
```

This is a real side effect risk even though the function itself does not mutate anything.

No cost tracking, environment mutation, file access, or network access occurs here.

## Error Handling

Raises:

- `ValueError` for `"openai:<model>"`:

  ```python
  ValueError(f"OpenAI models use the API directly: {model}")
  ```

- `ValueError` for unknown models:

  ```python
  ValueError(f"Unknown model: {model}. Available: {available}")
  ```

Does not raise:

- `FileNotFoundError` if the CLI binary is missing. That check happens later in `invoke_model` via `shutil.which(binary)`.
- `subprocess.TimeoutExpired`. That also happens later during invocation.

Potential unhandled type errors:

- If `model` is `None`, `model.startswith(...)` raises `AttributeError`.
- If `model` is an unhashable type such as a list, `model in MODEL_COMMANDS` raises `TypeError`.
- If the caller passes a non-string object that happens to implement `__eq__`/`startswith`, behavior depends on that object.

No exceptions are swallowed.

## Usage Patterns

Typical use in `invoke_model`:

```python
cmd = resolve_model_cmd(model)
binary = cmd[0]
if not shutil.which(binary):
    raise FileNotFoundError(f"'{binary}' CLI not found in PATH")

result = subprocess.run(
    cmd,
    input=prompt,
    capture_output=True,
    text=True,
    timeout=timeout,
)
```

Important caller obligations:

- Handle `api:`, `vertex:`, and `openai:` models before calling this function.
- Treat the returned list as read-only, especially for exact named models.
- Supply the prompt separately through stdin.
- Check executable availability separately.
- For Claude/Gemini commands, expect JSON output because the command includes JSON output flags.
- For Ollama, expect plain command output and handle its output differently.

## Dependencies

The function itself depends only on:

- the module-level `MODEL_COMMANDS` dictionary,
- built-in string methods `startswith` and `split`,
- built-in list/dict operations.

It does not directly import or call any external library. The broader module depends on external CLI tools being installed:

- `claude`
- `gemini`
- `ollama`

but `resolve_model_cmd` does not resolve or validate those binaries.

## Assumptions Not Enforced by the Type System

- The type annotation `model: str` does not prevent `None` or other objects from being passed at runtime.
- `list[str]` does not encode that the first element is an executable, or that later elements are CLI-specific flags.
- Empty submodels are accepted even though they likely produce invalid CLI invocations.
- The function assumes the Gemini CLI accepts an empty `-p ""` argument while the actual prompt is supplied through stdin.
- Exact named model results are mutable aliases into global configuration.
- API prefixes are not structurally distinguished from unknown model strings except for `openai:`.
- The error message’s “Available” list includes API-style entries that this function does not actually resolve.

## Topics to Explore

- [function] `reasons/llm.py:invoke_model` — Shows how the returned command is executed, how prompts are supplied via stdin, and how API models are intercepted before this function is called.
- [function] `reasons/llm.py:_parse_cli_json` — Explains how Claude and Gemini JSON output is parsed and how token/cost data is recorded.
- [file] `tests/test_llm.py` — Contains direct expectations for supported model strings, command construction, and error behavior.
- [general] `gemini-cli-stdin-contract` — Worth verifying how the Gemini CLI handles `-p ""` together with stdin input, since this function relies on that behavior.
- [general] `mutable-model-commands` — Explores the risk of returning shared lists from `MODEL_COMMANDS` and whether callers copy before modification.

## Beliefs

- `named-models-return-shared-list` — For exact keys in `MODEL_COMMANDS`, `resolve_model_cmd` returns the global dictionary’s list object rather than a copy.
- `resolve-model-cmd-does-not-include-prompt` — The returned command list never contains the user prompt; the prompt is supplied later through subprocess stdin.
- `openai-prefix-is-rejected-by-resolver` — Any `openai:<model>` string passed directly to `resolve_model_cmd` raises `ValueError`, because OpenAI is handled by the API path before this function in normal dispatch.
- `empty-submodel-not-validated` — Inputs such as `claude:`, `gemini:`, and `ollama:` are accepted and produce commands containing empty model arguments.
- `api-and-vertex-prefixes-fall-through` — Direct calls with `api:<model>` or `vertex:<model>` do not get a special API error; they hit the generic unknown-model `ValueError`.
