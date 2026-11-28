---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-28
---

# Topic: Design cross-layer tests that exercise the prompt → parser → caller path end-to-end so phrase drift is caught in CI.

# Designing cross-layer tests for prompt → parser → caller

## The path and where drift hides

In `reasons/ask.py`, the "prompt → parser → caller" path is three separate pieces of code that only agree by convention:

1. **Prompt.** `ASK_PROMPT` (near the top of `reasons/ask.py`) and `_DEFAULT_TOOLS_SECTION` tell the model to emit a *single JSON line* containing `{"tool": "search_beliefs", "query": "..."}`. `_build_tools_section` appends additional MCP tool examples in the same shape.
2. **Parser.** `extract_tool_call(text)` scans lines, requires each candidate to `.startswith("{")`, calls `json.loads`, and returns the dict only if `"tool" in obj`. A pretty-printed multi-line JSON block would never be parsed.
3. **Caller.** `ask(...)` (signature visible at the end of the excerpt; body truncated at line ~400 of 566) is what threads output of the model into `extract_tool_call`, executes the tool, appends the result to `tool_history`, and later builds either another `ASK_PROMPT` or a `FINAL_ASK_PROMPT`/`SIMPLE_ASK_PROMPT`.

Drift occurs whenever *only one* of these changes:

- Someone edits `ASK_PROMPT` to say "respond with a JSON object" but forgets that `extract_tool_call` rejects pretty-printed JSON.
- Someone edits `_DEFAULT_TOOLS_SECTION` to `{"action": ...}` while `extract_tool_call` still looks for `"tool"`.
- Someone edits the refusal phrase in `ASK_PROMPT` while downstream code (or `SIMPLE_ASK_PROMPT` / `FINAL_ASK_PROMPT`) still uses the old literal `"I don't have enough beliefs in the network to answer this question."`.
- `_build_tools_section` starts emitting `{"name": ...}` for MCP tools; the parser silently skips them.

None of these will fail today's tests.

## What current tests cover — and miss

In `tests/test_ask.py`:

- `TestExtractToolCall` exercises `extract_tool_call` with **hard-coded** strings (`{"tool": "search_beliefs", "query": "..."}`). This validates the parser in isolation, not that the prompt can produce input it accepts.
- `TestBuildAskPrompt` asserts the prompt contains substrings like `"search_beliefs"` and `'"tool"'` — a good removed-sentinel check, but it doesn't verify `extract_tool_call` can actually parse the tool example that the prompt advertises.
- `TestAskWithMockedLLM` patches `reasons.ask.invoke_model` with **pre-baked response strings**. Those mocks are not derived from the prompt, so if the prompt changes the model's output shape, every test still passes.
- `TestAskNoBeliefs` and `TestAskSourcesPreserved` likewise use literal mocks.

So the test suite has three layers that never touch each other. That is precisely the gap that lets phrase drift ship.

## A cross-layer test design

Put the new suite in `tests/test_ask_contracts.py` (or a new class in `tests/test_ask.py`). The core technique is to make every layer read from the layer above instead of using literals.

### 1. Contract test: prompt examples must be parsable

```python
from reasons.ask import (
    ASK_PROMPT, _DEFAULT_TOOLS_SECTION, extract_tool_call,
    _build_tools_section,
)

def _tool_example_lines(text):
    return [l.strip() for l in text.splitlines()
            if l.strip().startswith("{") and '"tool"' in l]

@pytest.mark.parametrize("example",
    _tool_example_lines(_DEFAULT_TOOLS_SECTION) + _tool_example_lines(ASK_PROMPT))
def test_prompt_tool_examples_are_parsable(example):
    parsed = extract_tool_call(example)
    assert parsed is not None and "tool" in parsed
```

This closes the loop: if `_DEFAULT_TOOLS_SECTION` is edited to `{"action": ...}` (and the parser is not updated), this test fails. Run the same parametrization over `_build_tools_section([fake_bridge])` so MCP tool examples are also required to round-trip through `extract_tool_call`.

### 2. Obedient fake model — end-to-end through `ask()`

The key move is a fake LLM whose output is *derived from the prompt it received*, not from hard-coded strings:

```python
def _obedient_model(prompts):
    def _invoke(prompt, model="claude", timeout=300):
        prompts.append(prompt)
        example = next((l.strip() for l in prompt.splitlines()
                        if l.strip().startswith("{") and '"tool"' in l), None)
        if example and "Additional search results" not in prompt:
            return example                      # behave as the prompt instructs
        return "Alpha is answered by belief [a]."
    return _invoke

def test_tool_loop_end_to_end(db_path):
    run_cli("init", db_path=db_path)
    run_cli("add", "a", "Alpha belief", db_path=db_path)
    prompts = []
    with patch("reasons.ask.invoke_model", side_effect=_obedient_model(prompts)):
        result = ask("alpha", db_path=db_path)

    # Two prompts => the tool call was parsed, the tool ran, and a second
    # synthesis pass occurred. One prompt would mean extraction silently failed.
    assert len(prompts) >= 2
    assert "Additional search results" in prompts[1]
    assert "Alpha is answered" in result
```

Because the mock reads its prompt, it stands in for a *well-behaved* model. If the prompt drifts and `extract_tool_call` no longer matches, the tool-loop terminates after one call and the assertion on `prompts[1]` fails — reproducing the production bug in CI.

Add a twin test where the fake model returns `json.dumps({...}, indent=2)`. This documents the current single-line constraint and will fail loudly if someone "loosens" the prompt to allow pretty-printed JSON without updating the parser.

### 3. Refusal-phrase drift test

The phrase `"I don't have enough beliefs in the network to answer this question."` currently appears verbatim in three separate templates (`ASK_PROMPT`, `FINAL_ASK_PROMPT`, `SIMPLE_ASK_PROMPT`). Pin it:

```python
REFUSAL = "I don't have enough beliefs in the network to answer this question."

@pytest.mark.parametrize("template",
    [ASK_PROMPT, FINAL_ASK_PROMPT, SIMPLE_ASK_PROMPT])
def test_refusal_phrase_pinned(template):
    assert f'"{REFUSAL}"' in template
```

If a future edit rewords the refusal in one template only, this test fails. Bonus: extract the phrase into a module constant (`REFUSAL_PHRASE`) and interpolate it into all three templates; the test then guarantees the constant is honored everywhere and no template reintroduces a literal.

### 4. Final-prompt has no tool schema

`test_final_prompt_has_no_tool_definition` already exists. Extend it so that after `build_final_prompt(...)` is generated with a `tool_history` that contains past results, running `extract_tool_call` over the rendered final prompt returns `None`:

```python
prompt = build_final_prompt("q", "ctx",
    tool_history=[{"tool_label": "search_beliefs('x')", "result": "r"}])
assert extract_tool_call(prompt) is None
```

This ensures final synthesis cannot accidentally re-trigger a tool loop.

### 5. MCP example round-trip

Define a fake `McpBridge`, call `_build_tools_section([bridge])`, and feed every `{...}` line to `extract_tool_call`. This pins the shape emitted by `_build_tools_section` (currently `{"tool": "<name>", "<param>": "<desc>"}`) to the parser's `"tool" in obj` check.

### 6. Citation-format pairing

`_CITE_RULE` says "Cite belief IDs in [brackets]", while `_CITE_RULE_NATURAL` flips it, and `MERGE_PROMPT` says "Preserve all citations (belief IDs in [brackets] from Answer A, [filenames] from Answer B)". Add a parametrized test that `build_ask_prompt(..., natural=True)` contains the natural rule and *not* "Cite belief IDs in [brackets]", and vice versa. If someone edits one rule but leaves a stale reference in `MERGE_PROMPT`, this fails.

## CI characteristics

- **No external binaries.** Every test patches `reasons.ask.invoke_model`, so `reasons.llm.shutil.which` is never consulted and no `claude`, `gemini`, or `ollama` binary is required (contrast with `tests/test_llm.py::TestInvokeModel::test_invokes_subprocess`, which mocks `subprocess.run`).
- **Deterministic.** All prompt strings come from the module constants, all model output comes from functions of the prompt, all beliefs come from the temp DB fixture in `tests/test_ask.py` (`db_path`).
- **Fast.** Reuses the in-process `run_cli` helper from `tests/test_ask.py`, which patches `sys.argv` / `sys.stdout` / `sys.stderr` around `reasons.cli.main`.
- **Signal.** Add a `@pytest.mark.contract` marker in `tests/conftest.py` next to the existing `pg` marker registration so the cross-layer suite can be filtered or required separately.

## Gaps in the observations

- The body of `ask()` past line ~400 (of 566) is not returned, so the exact call sites of `extract_tool_call` and how `tool_history` entries are constructed (`tool_label` format, `result` shape) are inferred only from tests such as `test_tool_call_then_answer` and `test_extra_synthesis_tool_call_returns_beliefs`.
- `locate_parser_definitions` found **no** parsers besides what's inferred from `extract_tool_call`; if a structured answer parser (`Answer:` / `Justification:` markers) is planned, it does not yet exist in the excerpted code — the equivalent contract test would need to be written alongside it.

## Topics to Explore

- [function] `reasons/ask.py:ask` — The caller loop that stitches prompt → `extract_tool_call` → `tool_history`; verify the exact truncation at line ~400 and where `MAX_ITERATIONS` is checked.
- [function] `reasons/ask.py:_build_tools_section` — Generates MCP tool examples; every emitted `{...}` line must remain parseable by `extract_tool_call`.
- [file] `tests/test_ask.py` — Extend with `test_ask_contracts.py`-style tests; the existing `TestExtractToolCall` and `TestAskWithMockedLLM` are the natural neighbors.
- [general] `refusal-phrase-constant` — Decide whether to hoist the duplicated refusal phrase into a single module constant to eliminate drift at the source.
- [general] `multi-line-json-tolerance` — Decide whether `extract_tool_call` should tolerate pretty-printed JSON; today it silently returns `None` for it, which is a drift hazard if the prompt is ever relaxed.

## Beliefs

- `extract-tool-call-requires-single-line-json` — `extract_tool_call` only parses lines that both start with `{` and decode as complete JSON, so a pretty-printed multi-line tool call is silently ignored.
- `ask-prompt-instructs-single-line-json` — `ASK_PROMPT` and `_DEFAULT_TOOLS_SECTION` both illustrate the tool call as `{"tool": "search_beliefs", "query": "..."}` on a single line.
- `final-prompt-omits-tool-schema` — `build_final_prompt` renders `FINAL_ASK_PROMPT`, which contains no `"tool"` example (asserted by `test_final_prompt_has_no_tool_definition`).
- `refusal-phrase-duplicated-across-three-prompts` — The literal `"I don't have enough beliefs in the network to answer this question."` appears identically in `ASK_PROMPT`, `FINAL_ASK_PROMPT`, and `SIMPLE_ASK_PROMPT` with no shared constant.
- `ask-tests-mock-invoke-model` — Every end-to-end `ask()` test in `tests/test_ask.py` patches `reasons.ask.invoke_model`, so caller behavior is covered but the prompt→parser boundary is not.
