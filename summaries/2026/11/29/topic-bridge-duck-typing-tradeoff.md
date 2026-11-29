---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-29
---

# Topic: Whether introducing a `typing.Protocol` (with `@runtime_checkable`) plus a `hasattr` pre-flight check at `ask()`'s entry would catch the `AttributeError` earlier without breaking the `FakeBridge` and monkeypatch tests.

## Short answer

Yes — for the specific failure mode of an MCP bridge missing one of the methods that `ask()` later calls (`list_tools`, `get_instructions`, or `call_tool`), a pre-flight contract check at `ask()` entry would move the failure earlier and make it clearer.

Based on the observed tests, it should **not** break `FakeBridge` or the monkeypatch-style tests, because:

- `FakeBridge` in `tests/test_ask_mcp.py` already implements `list_tools`, `get_instructions`, and `call_tool`.
- The dispatch tests monkeypatch `bridge.call_tool` by assigning an instance attribute; `hasattr(bridge, "call_tool")` still returns `True`.
- Tests that patch `reasons.ask.invoke_model` do not involve the bridge contract at all.
- Tests without `mcp_servers` would be unaffected if the pre-flight is guarded by `if mcp_servers:`.

However, the observations are incomplete: only the first 300 of 566 lines of `reasons/ask.py` were returned, and only the first 300 of 840 lines of `tests/test_ask.py` were returned. The body of `ask()` at `reasons/ask.py:383` was not visible. So this conclusion is strong for the observed tests but not provably exhaustive for the whole suite.

## Why it would catch the `AttributeError` earlier

`ask()` is defined at `reasons/ask.py:383`. The observed MCP tests call it as:

```python
ask("run a query", db_path=db_path, mcp_servers=[bridge])
```

and later expect `bridge.call_tool(...)` to be invoked. The MCP bridge also appears to be used by `_build_tools_section()` and `_build_mcp_instructions()` in `reasons/ask.py`, which are imported and tested directly in `tests/test_ask_mcp.py`.

So if a bridge missing `list_tools` or `get_instructions` is passed to `ask()`, the current code likely raises `AttributeError` somewhere inside `_build_tools_section()` or `_build_mcp_instructions()`, or later during dispatch when `bridge.call_tool()` is called.

A pre-flight such as:

```python
_REQUIRED_BRIDGE_ATTRS = ("list_tools", "get_instructions", "call_tool")

def _validate_mcp_bridges(mcp_servers):
    if not mcp_servers:
        return
    for i, bridge in enumerate(mcp_servers):
        missing = [name for name in _REQUIRED_BRIDGE_ATTRS if not hasattr(bridge, name)]
        if missing:
            raise TypeError(
                f"mcp_servers[{i}] is missing required attributes: {missing}"
            )
```

called at the top of `ask()` would detect the problem before database work, prompt construction, or LLM invocation.

A `@runtime_checkable` protocol would express the same contract structurally:

```python
from typing import Protocol, runtime_checkable

@runtime_checkable
class McpBridge(Protocol):
    def list_tools(self): ...
    def get_instructions(self): ...
    def call_tool(self, name, arguments): ...
```

But note: `@runtime_checkable` only enables `isinstance()`/`issubclass()` checks. It checks **attribute presence**, not method signatures. So it is roughly equivalent to the `hasattr` pre-flight for this purpose. Using both is redundant; one or the other is enough.

## Why `FakeBridge` and observed monkeypatch tests survive

`tests/test_ask_mcp.py` defines:

```python
class FakeBridge:
    def list_tools(self):
        return self._tools

    def get_instructions(self):
        return self._instructions

    def call_tool(self, name, arguments):
        return json.dumps(...)
```

That satisfies both a `hasattr` check and a runtime-checkable protocol `isinstance()` check.

The dispatch tests then do things like:

```python
bridge.call_tool = tracking_call
```

or:

```python
bridge.call_tool = lambda name, args: (_ for _ in ()).throw(...)
```

Those assignments add or replace an instance attribute. `hasattr(bridge, "call_tool")` remains `True`, so the pre-flight passes.

Tests such as `TestAskWithMcpDispatch::test_mcp_tool_dispatched`, `test_mcp_tool_error_handled`, and `test_max_iterations_bumped_with_mcp` should therefore continue to work.

Tests in `tests/test_ask.py` patch `reasons.ask.invoke_model` via `unittest.mock.patch`; they do not exercise the MCP bridge contract. Also, the observation `find_ask_monkeypatch_tests` returned no matches because those tests use `unittest.mock.patch`, not pytest’s `monkeypatch` fixture. So the “monkeypatch tests” in the question likely refers to `patch(...)`-based tests, not pytest `monkeypatch`.

## Caveats

1. **It only catches missing bridge methods.**  
   If the `AttributeError` is caused by something else — malformed tool dictionaries, missing `input_schema`, a bad `invoke_model` mock, or another internal object — the bridge pre-flight will not catch it. The observations do not identify the exact traceback.

2. **It changes the exception type if you raise `TypeError`.**  
   Current code may raise `AttributeError` deep inside `ask()`. A pre-flight that raises `TypeError` is arguably better, but any unseen test expecting `AttributeError` specifically would break. No such test is visible in the observed test fragments.

3. **`@runtime_checkable` does not validate signatures.**  
   An object with `call_tool(self)` but no `arguments` parameter would pass `hasattr`/`isinstance` and fail later with `TypeError`. If signature validation matters, use `inspect.signature()` or rely on the actual call.

4. **Be careful with iterables.**  
   If `mcp_servers` is a generator, a pre-flight that iterates it will consume it before `ask()` uses it. The observed tests pass lists, so this is fine there. To be safe, normalize once: `mcp_servers = list(mcp_servers or [])`.

5. **The search observations are inconsistent.**  
   `find_FakeBridge_usage` reported no matches, but `read_test_ask_mcp` clearly shows `FakeBridge` defined and used. Rely on the file content, not that search result.

## Topics to Explore

- [function] `reasons/ask.py:ask` — Read the full `ask()` body at line 383 to confirm exactly where bridge methods are first accessed and where the `AttributeError` currently originates.
- [file] `tests/test_ask_mcp.py` — Review the `FakeBridge` implementation and dispatch tests to verify the required bridge contract and monkeypatch patterns.
- [file] `tests/test_ask.py` — Inspect the remaining 540 lines, which were not returned, for any tests that expect `AttributeError` or pass invalid `mcp_servers`.
- [general] `mcp-bridge-contract` — Define the minimum bridge interface and decide whether runtime checking should validate only attribute presence or also method signatures.
- [general] `exception-semantics` — Decide whether invalid bridges should raise `TypeError`, `ValueError`, or preserve `AttributeError`, and whether callers depend on that behavior.

## Beliefs

- `ask-entrypoint-accepts-mcp-servers` — `ask()` at `reasons/ask.py:383` is called with `mcp_servers=[bridge]` in `tests/test_ask_mcp.py`.
- `fakebridge-implements-mcp-bridge-contract` — `FakeBridge` in `tests/test_ask_mcp.py` defines `list_tools`, `get_instructions`, and `call_tool`.
- `mcp-dispatch-invokes-bridge-call-tool` — Observed dispatch tests assert that `ask(..., mcp_servers=[bridge])` calls `bridge.call_tool(name, arguments)`.
- `runtime-checkable-protocol-checks-attribute-presence` — `@runtime_checkable` protocol `isinstance()` checks only attribute presence, not method signatures.
- `observed-tests-patch-invoke-model` — The visible `ask` tests replace `reasons.ask.invoke_model` with `unittest.mock.patch`, not pytest’s `monkeypatch` fixture.
