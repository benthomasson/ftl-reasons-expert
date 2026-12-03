---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-03
---

# Topic: Design the shared helper and parameterized tests that enforce `input_tokens`, `output_tokens`, and `total_cost_usd` across all backends.

# Designing the Shared Helper and Parameterized Tests for Token/Cost Enforcement

## 1. What "enforcement" means in this codebase

There is no `Backend`/`Client` hierarchy here — the `backend_classes` probe returned `total_count: 0`. "Backend" is purely a **dispatch branch** inside `invoke_model()` keyed off a model-prefix string:

- `claude`, `claude:<m>` → CLI subprocess, JSON parsed by `_parse_cli_json` (`reasons/llm.py:128-153`)
- `gemini`, `gemini:<m>` → CLI subprocess, JSON parsed by `_parse_cli_json` (`reasons/llm.py:137-147`)
- `ollama:<m>` → CLI subprocess, raw text (no JSON parse) — `reasons/llm.py:317-319`
- `api:<m>`, `vertex:<m>` → `_invoke_api` (`reasons/llm.py:194-244`)
- `openai:<m>` → `_invoke_openai` (`reasons/llm.py:246-273`)

The contract we want to *enforce* is: after **any** of these returns, `get_cost_summary()` must expose `input_tokens`, `output_tokens`, and `total_cost_usd`, both globally and under `by_model[<the model string>]`.

## 2. The shared helper — `_record_cost` (`reasons/llm.py:103-121`)

This is the single, backend-agnostic writer. Design properties worth calling out:

- **One funnel**: all cost tracking flows through it. It holds `_cost_lock` (`reasons/llm.py:69`) so the tracker is thread-safe across concurrent CLI/API invocations.
- **Two levels written atomically**: it bumps `_cost_tracker["calls"]`, `["input_tokens"]`, `["output_tokens"]`, `["total_cost_usd"]` (lines 106-109) **and** lazily materializes `_cost_tracker["by_model"][model]` (lines 112-116) with the same three fields plus `elapsed_seconds`.
- **Uniform schema**: whether the caller is a Gemini CLI, a Claude CLI, or OpenAI API, the per-model dict always has the exact same keys (`calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`). That is what lets a parameterized test assert the same shape for every backend.
- **Schema is created at reset**: `reset_cost_tracker()` (lines 70-79) establishes both the top-level fields and empties `by_model = {}`, so `get_cost_summary()` (line 82, deep-copies under the lock) always returns the full shape.

The helper is therefore *already* the right enforcement point. The question is which backends actually call it.

## 3. Current coverage — who calls `_record_cost`

| Backend | Path | Calls `_record_cost`? | Reported values |
|---|---|---|---|
| `claude` / `claude:<m>` | `_parse_cli_json` (`reasons/llm.py:150-153`) | ✅ | real `input_tokens` (incl. cache_creation + cache_read), `output_tokens`, `total_cost_usd` from JSON |
| `gemini` / `gemini:<m>` | `_parse_cli_json` (`reasons/llm.py:139-147`) | ✅ | `input`, `candidates`, cost hard-coded `0.0` |
| `openai:<m>` | `_invoke_openai` (`reasons/llm.py:269-271`) | ✅ | `response.usage.input_tokens/output_tokens`, cost hard-coded `0.0` |
| `api:<m>` / `vertex:<m>` | `_invoke_api` (`reasons/llm.py:194-244`) | ❌ | **returns `response.content` with no `_record_cost` call** |
| `ollama:<m>` | `invoke_model` raw-text branch (`reasons/llm.py:317-319`) | ❌ | returns raw text; no JSON, no usage, no cost |

So the three fields are *tracked* for claude/gemini/openai but the contract is *broken* for `api:`/`vertex:` and `ollama:`. The single-line `finally` block in `invoke_model` (lines 323-327) only accumulates `elapsed_seconds` — it does not fill in tokens or cost. That means a `get_cost_summary()` after a `vertex:` call reports a `by_model` entry with `input_tokens=0, output_tokens=0, total_cost_usd=0.0` **only because the finally block touches it**, but no tokens are actually extracted.

This is the gap the parameterized tests must catch.

## 4. Designing the parameterized tests

The existing tests in `tests/test_llm.py` are **class-per-scenario** with no `@pytest.mark.parametrize`. To "enforce across all backends" you want a table-driven suite with three properties asserted per row:

1. **Schema presence** — `by_model[model]` contains `input_tokens`, `output_tokens`, `total_cost_usd`.
2. **Value propagation** — the numbers matched what the mocked backend returned.
3. **Top-level rollup** — `get_cost_summary()` mirrors the per-model totals.

### 4a. A shared fixture (`tests/conftest.py`)

`TestCostTracker.setup_method` (`tests/test_llm.py`) already calls `reset_cost_tracker()`. Promote that to a fixture so every parameterized row starts clean and the suite doesn't bleed state:

```python
@pytest.fixture(autouse=True)
def _reset_cost(monkeypatch):
    from reasons.llm import reset_cost_tracker
    reset_cost_tracker()
    yield
    reset_cost_tracker()
```

### 4b. Parameterized test over CLI JSON backends

Covers `claude`, `claude:<m>`, `gemini`, `gemini:<m>` — all go through `_parse_cli_json`, so the test targets that function directly. This is a pure refactor of `TestParseCliJson` into one table.

```python
@pytest.mark.parametrize(
    "model, payload, expected",
    [
        (
            "claude",
            {"result": "ok",
             "usage": {"input_tokens": 100, "output_tokens": 50},
             "total_cost_usd": 0.0021},
            {"input_tokens": 100, "output_tokens": 50, "total_cost_usd": 0.0021},
        ),
        (
            "claude:sonnet",
            {"result": "ok",
             "usage": {"input_tokens": 50, "output_tokens": 30,
                       "cache_creation_input_tokens": 200,
                       "cache_read_input_tokens": 100},
             "total_cost_usd": 0.01},
            {"input_tokens": 350, "output_tokens": 30, "total_cost_usd": 0.01},
        ),
        (
            "gemini",
            {"response": "ok",
             "stats": {"models": {"gemini-2.5-flash":
                                  {"tokens": {"input": 80, "candidates": 40}}}}},
            {"input_tokens": 80, "output_tokens": 40, "total_cost_usd": 0.0},
        ),
        (
            "gemini:flash",
            {"response": "ok",
             "stats": {"models": {"flash":
                                  {"tokens": {"input": 10, "candidates": 5}}}}},
            {"input_tokens": 10, "output_tokens": 5, "total_cost_usd": 0.0},
        ),
    ],
    ids=["claude", "claude-cache", "gemini", "gemini-submodel"],
)
def test_cli_backend_records_token_cost_contract(model, payload, expected):
    _parse_cli_json(json.dumps(payload), model)

    summary = get_cost_summary()
    per = summary["by_model"][model]

    for key in ("input_tokens", "output_tokens", "total_cost_usd"):
        assert key in per, f"{model} missing {key} in by_model"
        assert key in summary, f"{model} missing {key} in totals"

    assert per["input_tokens"] == expected["input_tokens"]
    assert per["output_tokens"] == expected["output_tokens"]
    assert per["total_cost_usd"] == pytest.approx(expected["total_cost_usd"])

    # Rollup invariant
    assert summary["input_tokens"] == per["input_tokens"]
    assert summary["output_tokens"] == per["output_tokens"]
    assert summary["total_cost_usd"] == pytest.approx(per["total_cost_usd"])
```

This single test replaces four near-duplicates and makes the contract explicit.

### 4c. Parameterized test over `invoke_model` dispatch (the "all backends" test)

This is the test that *fails today* for `api:`/`vertex:`/`ollama:` — which is exactly why it's worth writing. Each row patches the underlying transport (real HTTP is never hit) and asserts the three fields after `invoke_model` returns.

```python
_API_CASES = [
    pytest.param("api:claude-sonnet-4-20250514", id="api"),
    pytest.param("vertex:claude-sonnet-4-20250514", id="vertex"),
]

@pytest.mark.parametrize("model", _API_CASES)
def test_api_backend_records_token_cost_contract(model, monkeypatch):
    # Fake a LangChain response that carries usage_metadata
    resp = MagicMock()
    resp.content = "hi"
    resp.usage_metadata = {"input_tokens": 7, "output_tokens": 3}

    llm = MagicMock()
    llm.invoke.return_value = resp

    monkeypatch.setattr(llm_module, "_HAS_LANGCHAIN_ANTHROPIC", True)
    monkeypatch.setattr(llm_module, "_HAS_LANGCHAIN_VERTEX", True)
    monkeypatch.setattr(llm_module, "ChatAnthropic", MagicMock(return_value=llm))
    monkeypatch.setattr(llm_module, "ChatAnthropicVertex",
                        MagicMock(return_value=llm))
    monkeypatch.setattr(llm_module, "_langfuse_checked", True)
    monkeypatch.setattr(llm_module, "_langfuse_handler", None)
    monkeypatch.setenv("GOOGLE_CLOUD_PROJECT", "p")

    invoke_model("hello", model=model)

    per = get_cost_summary()["by_model"][model]
    assert per["input_tokens"] == 7
    assert per["output_tokens"] == 3
    assert per["total_cost_usd"] == 0.0


def test_ollama_backend_records_zero_usage(monkeypatch):
    result = type("R", (), {"returncode": 0, "stdout": "hello", "stderr": ""})()
    monkeypatch.setattr("shutil.which", lambda _: "/usr/bin/ollama")
    monkeypatch.setattr("subprocess.run", lambda *a, **kw: result)

    invoke_model("hello", model="ollama:gemma3:4b")

    per = get_cost_summary()["by_model"]["ollama:gemma3:4b"]
    # Contract: fields must be present, even if backend can't report them
    for key in ("input_tokens", "output_tokens", "total_cost_usd"):
        assert key in per
    assert per["input_tokens"] == 0 and per["output_tokens"] == 0
```

### 4d. `_record_cost` unit contract test (accumulation + shape)

`TestCostTracker.test_record_accumulates` already covers accumulation. Extend it to a small parameterized matrix so it proves the helper enforces the contract regardless of caller:

```python
@pytest.mark.parametrize(
    "calls, expected",
    [
        ([("claude", 100, 50, 0.01)], (100, 50, pytest.approx(0.01))),
        ([("claude", 100, 50, 0.01), ("claude", 200, 100, 0.02)],
                                                    (300, 150, pytest.approx(0.03))),
        ([("gemini", 80, 40, 0.0), ("gemini", 20, 10, 0.0)],
                                                    (100, 50, pytest.approx(0.0))),
    ],
    ids=["single", "multi-claude", "multi-gemini"],
)
def test_record_cost_accumulates_three_fields(calls, expected):
    for model, i, o, c in calls:
        _record_cost(model, i, o, c)
    s = get_cost_summary()
    assert (s["input_tokens"], s["output_tokens"], s["total_cost_usd"]) == expected
```

## 5. What still needs to change for enforcement to pass

Two real code changes are implied by the tests above — the observations do **not** show these existing:

1. **`_invoke_api` must call `_record_cost`** using token metadata off the LangChain response. Today (`reasons/llm.py:236-244`) it just returns `response.content`. Without a `usage_metadata` (or `response.response_metadata["usage"]`) extraction, `vertex:`/`api:` will always violate the contract.
2. **The `ollama:` branch in `invoke_model`** (`reasons/llm.py:317-319`) must either parse a JSON mode of `ollama run` or at least call `_record_cost(model, 0, 0, 0.0)` so `by_model` gets a *fully-shaped* entry without relying on the `finally` block's incidental `elapsed_seconds` touch (lines 323-327).

## Missing information

The observations don't show:
- What `usage_metadata` shape LangChain `ChatAnthropic`/`ChatAnthropicVertex` responses expose (needed for the fix in `_invoke_api`).
- Whether the `ollama` CLI has a JSON output mode with token counts (needed for full parity rather than zeros).
- Whether `_cost_tracker` is part of any public API surface beyond `get_cost_summary()`/`format_cost_summary()` that a downstream consumer relies on the exact shape of.

## Topics to Explore

- [file] `reasons/llm.py` — The single module where every backend dispatch branch and the cost tracker live; the fix must land here.
- [function] `reasons/llm.py:_record_cost` — The one shared helper every backend should funnel into; understand its lock + two-level schema.
- [function] `reasons/llm.py:_invoke_api` — The backend path that currently returns `response.content` without recording tokens; the primary gap.
- [file] `tests/test_llm.py` — Existing `TestParseCliJson` / `TestCostTracker` show the assertions to convert into a `@pytest.mark.parametrize` matrix.
- [general] `langchain-usage-metadata` — Determines whether `api:`/`vertex:` can report `input_tokens`/`output_tokens` without a workaround.

## Beliefs

- `_record-cost-is-the-single-writer` — Every backend that wants to report token/cost stats must call `_record_cost` in `reasons/llm.py:103`; there is no other write path to `_cost_tracker`.
- `cost-tracker-requires-lock-protection` — `_record_cost`, `reset_cost_tracker`, `get_cost_summary`, and `format_cost_summary` all acquire `_cost_lock`; any new writer that bypasses it would break thread safety.
- `parse-cli-json-produces-cost-records` — `_parse_cli_json` is the only dispatch path that extracts real `total_cost_usd`, and only for `claude*`; `gemini*` records cost as `0.0` by design.
- `invoke-api-does-not-record-tokens` — `_invoke_api` (reasons/llm.py:194-244) returns `response.content` without calling `_record_cost`, so `api:`/`vertex:` currently violate the three-field contract.
- `cost-tracker-has-two-levels` — `_cost_tracker` maintains both a global rollup and a per-model dict under `by_model[<model string>]`, each carrying `calls`, `input_tokens`, `output_tokens`, `total_cost_usd`, `elapsed_seconds`.
