---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Topic: Trace a single prompt constant (e.g., `VERIFY_PROMPT`) from definition to the LLM request to confirm where `{{`/`}}` becomes `{`/`}`.

# Tracing `VERIFY_PROMPT`: Definition → LLM Request

## 1. Definition (`reasons/verify.py:15`)

`VERIFY_PROMPT` is a module-level triple-quoted string constant declared at **`reasons/verify.py:15`**:

```python
VERIFY_PROMPT = """\
You are verifying whether beliefs in a knowledge base are supported by their \
source documents.
...
```

Two brace styles coexist inside it:

| Location | Literal text in source | Purpose |
|---|---|---|
| `reasons/verify.py:32-33` | `{{ ... }}`, `"belief-id": {{` | **Escaped** braces that should appear as literal `{`/`}` in the final prompt (the JSON example). |
| (near end of constant) | `{beliefs}` | The **single** placeholder that will be substituted with the formatted belief list. |

The reason for the double braces is that this constant is later consumed by Python's `str.format()`, which treats every *single* `{...}` as a field placeholder. To keep a literal brace in the rendered output you must write `{{` / `}}`. This is purely a Python `str.format` convention — nothing in the string itself is special.

## 2. Formatting call — where the conversion happens (`reasons/verify.py:135`)

Inside `verify_beliefs`:

```python
beliefs_text = "\n\n---\n\n".join(
    format_belief_for_verify(b, src)
    for b, src in beliefs_with_sources
)
prompt = VERIFY_PROMPT.format(beliefs=beliefs_text)          # line 135
response = invoke_model(prompt, model=model, timeout=timeout)
```

**This single line is the exact location where `{{`/`}}` becomes `{`/`}`.** `str.format()` does two things in one pass:

1. Replaces `{beliefs}` with the joined belief text.
2. Collapses each escaped `{{` → `{` and `}}` → `}`.

So the JSON block from the template:

```
{{
  "belief-id": {{
```

is emitted as:

```
{
  "belief-id": {
```

…and that is the form the LLM eventually sees.

## 3. Confirming there is no manual replace anywhere

The observations explicitly show that the two searches for a manual unescape both return zero matches:

- `replace("{{"` → 0 matches
- `replace('{{'` → 0 matches

This confirms the transformation is **entirely carried by `str.format()`** at `reasons/verify.py:135`. Any other hypothesis (a `replace` helper, a sanitising step inside `invoke_model`, a template engine) is ruled out by the codebase evidence.

The only brace-related test in the repo, `tests/test_ask_mcp.py:102` (`assert '{{' not in prompt`), is a regression check for a *different* prompt (`reasons/ask.py`) — but it demonstrates the same invariant the project expects: double braces must never reach the LLM request stage.

## 4. Downstream: how the prompt reaches the model (`reasons/llm.py`)

`invoke_model(prompt, model=..., timeout=...)` in **`reasons/llm.py`** performs **no brace processing** whatsoever. It dispatches based on the model string:

- **CLI models** (`claude`, `gemini`, `ollama:*`, `claude:*`, `gemini:*`):
  `resolve_model_cmd(model)` builds the argument list, then
  `subprocess.run(cmd, input=prompt, capture_output=True, text=True, ...)`
  pipes the *already-formatted* prompt to stdin.
- **API models** (`api:*`, `vertex:*`): `_invoke_api(prompt, model, timeout)` calls `llm.invoke(prompt, config=config)` (LangChain `ChatAnthropic` / `ChatAnthropicVertex`).
- **OpenAI** (`openai:*`): `_invoke_openai(prompt, model, timeout)` calls `client.responses.create(model=..., input=prompt, ...)`.

In every branch the prompt string is forwarded verbatim. There is no re-escaping, no re-templating, and no second `str.format` call. The only transformation of the prompt text happens once, at `reasons/verify.py:135`.

Note also that `reasons_lib/verify.py` and `reasons_lib/llm.py` are trivial re-export shims (`from reasons.verify import *` / `from reasons.llm import *`); they do not alter the path.

## 5. End-to-end summary

```
reasons/verify.py:15   VERIFY_PROMPT = """...{{ ... }}...{beliefs}..."""   (source text)
        │
        ▼
reasons/verify.py:135  VERIFY_PROMPT.format(beliefs=beliefs_text)         ◄── {{ → {, }} → }, {beliefs} → text
        │
        ▼
reasons/llm.py         invoke_model(prompt, ...)                          (verbatim pass-through)
        │
        ├─ CLI: subprocess.run(cmd, input=prompt, ...)   (stdin)
        ├─ api/vertex: llm.invoke(prompt)                (LangChain)
        └─ openai:     client.responses.create(input=prompt)
```

**Answer to the question:** the `{{`/`}}` → `{`/`}` conversion happens exactly once, inside `str.format()` at **`reasons/verify.py:135`**. Everything downstream (including `reasons/llm.py`) receives a prompt that already contains single braces.

## Topics to Explore

- [function] `reasons/verify.py:verify_beliefs` — The only caller that formats and dispatches `VERIFY_PROMPT`; following it end-to-end shows the whole lifecycle in one function.
- [file] `reasons/llm.py` — Multi-backend dispatch layer; verify that no branch performs any brace or template transformation on the prompt.
- [general] `double-brace-escaping-across-prompts` — Other prompts (`reasons/repair.py`, `reasons/review.py`, `reasons/propose_update.py`) use the same `{{ ... }}` convention; confirming the pattern reveals whether it's an invariant or an ad-hoc habit.
- [file] `tests/test_ask_mcp.py` — Line 102 asserts `'{{' not in prompt`; useful as the existing regression guard for the “no double braces reach LLM” invariant.
- [file] `reasons_lib/verify.py` — A one-line `import *` shim; confirms the public module aliases `reasons/verify.py` rather than shadowing behaviour.

## Beliefs

- `VERIFY_PROMPT-is-a-str-format-template` — `VERIFY_PROMPT` is a Python `str.format` template whose only field placeholder is `{beliefs}`; all literal JSON braces are escaped as `{{`/`}}`.
- `brace-unescaping-happens-in-str-format` — The `{{`/`}}` → `{`/`}` conversion happens exclusively inside `str.format()` at `reasons/verify.py:135`; the codebase contains no manual `.replace("{{", ...)` for this purpose.
- `invoke-model-receives-preformatted-prompt` — `invoke_model` receives an already format-substituted prompt and forwards it verbatim to `subprocess.run(input=...)`, `llm.invoke(...)`, or `client.responses.create(input=...)` without further brace processing.
- `cli-models-send-prompt-via-stdin` — CLI-backed models (`claude`, `gemini`, `ollama:*`) deliver the prompt to the binary via `subprocess.run(..., input=prompt, text=True)` on stdin.
- `reasons-lib-verify-is-a-shim` — `reasons_lib/verify.py` is a one-line `from reasons.verify import *` re-export and does not alter the prompt path.
