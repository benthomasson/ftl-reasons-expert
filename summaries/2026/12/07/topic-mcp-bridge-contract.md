---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Define the minimum bridge interface and decide whether runtime checking should validate only attribute presence or also method signatures.

## Minimum bridge interface

There is no explicit `Bridge` abstraction in the codebase: `find_bridge_symbol` found **0** definitions. The bridge contract is currently duck-typed and inferred from call sites.

The minimum interface required by `reasons/ask.py` is:

```python
class Bridge(Protocol):
    def list_tools(self) -> Iterable[Mapping[str, Any]]: ...
    def get_instructions(self) -> str: ...
    def call_tool(self, name: str, arguments: dict[str, Any]) -> str: ...
```

Why these methods:

- `reasons/ask.py:356` and `reasons/ask.py:487` call `bridge.list_tools()`.
- `reasons/ask.py:488` indexes the returned tools as `tool["name"]`, so each tool entry must at least be a mapping with a `"name"` key.
- `reasons/ask.py:377` calls `bridge.get_instructions()`.
- `reasons/ask.py:539` calls `bridge.call_tool(tool_name, args)`.

The concrete implementation is `McpBridge` at `reasons/mcp_client.py:30`. It already provides `list_tools`, `get_instructions`, and `call_tool`, and `list_tools` returns dicts with `"name"`, `"description"`, and `"input_schema"`.

There is a second, lifecycle-oriented contract used by the CLI:

```python
class ManagedBridge(Bridge, Protocol):
    def connect(self) -> None: ...
    def close(self) -> None: ...
```

This is needed because `reasons/cli.py:1432-1434` constructs `McpBridge(cmd)`, calls `bridge.connect()`, and appends it to `mcp_servers`, while `reasons/cli.py:1451-1452` later calls `bridge.close()`.

So I would define two levels:

- `Bridge`: the minimum required by `ask.py` and its tests.
- `ManagedBridge`: `Bridge` plus `connect()` and `close()` for CLI lifecycle management.

Do **not** require `connect()` / `close()` in `ask.py` validation. The test fake in `tests/test_ask_mcp.py:45`, `:84`, and `:163` is used for `ask()` behavior and likely does not need the lifecycle methods.

## Runtime check: presence/callability only, not signatures

Runtime checking should validate **only required attribute presence and callability**, not full method signatures.

Recommended runtime check:

```python
REQUIRED_BRIDGE_METHODS = ("list_tools", "get_instructions", "call_tool")

def validate_bridge(bridge: object) -> None:
    missing = [
        name for name in REQUIRED_BRIDGE_METHODS
        if not callable(getattr(bridge, name, None))
    ]
    if missing:
        raise TypeError(
            f"Bridge {bridge!r} is missing callable method(s): {', '.join(missing)}"
        )
```

`typing.Protocol` and `@runtime_checkable` are still useful for static typing, but note that `@runtime_checkable` checks only attribute presence, not signatures. It also does not reliably guarantee that a protocol “method” attribute is actually callable, so the explicit `callable(...)` check is better if runtime validation is needed.

Do **not** use `inspect.signature` in production bridge validation. Signature inspection is brittle here:

- The interface is duck-typed and internal; `McpBridge` is the only real implementation, and tests use `FakeBridge`.
- Parameter names are not part of the actual contract at the call site. `reasons/ask.py:539` calls `bridge.call_tool(tool_name, args)` positionally, so `call_tool(self, name, arguments)` from `McpBridge` and `call_tool(self, name, args)` from a fake should both be valid.
- Signature checking commonly breaks with decorated methods, `*args` / `**kwargs`, `functools.partial`, builtins, C extensions, and dynamic `__getattr__`.
- Return types such as `list_tools()` and `call_tool()` cannot be meaningfully enforced by `inspect.signature` anyway.

The stronger enforcement should happen at development time:

1. Define `Bridge` as a `typing.Protocol` in a shared module, for example `reasons/protocols.py`.
2. Annotate `mcp_servers` and `_build_tools_section`, `_build_mcp_instructions`, and the dispatch path with the protocol type.
3. Rely on mypy/pyright and contract tests to catch signature mismatches.
4. Use runtime `callable` presence checks only at the boundary where untrusted/injected bridges enter, if you need a clear early error.

If a wrong-signature bridge slips through runtime presence checks, the call will fail at `bridge.list_tools()`, `bridge.get_instructions()`, or `bridge.call_tool(...)`. That is acceptable for this internal, small interface; wrapping the first call in a clear `TypeError` / `BridgeContractError` is more robust than full signature validation.

## What is missing from the observations

The exact `FakeBridge` definition is not shown, only its usages in `tests/test_ask_mcp.py`. The observations also do not show the full implementations of `_build_tools_section`, `_build_mcp_instructions`, or the `ask()` dispatch path. Those would confirm whether tool entries require `"description"` or `"input_schema"` in addition to `"name"`. Based on the observed calls, however, the minimum dispatch contract is clearly `list_tools()`, `get_instructions()`, and `call_tool(name, args)`.

## Topics to Explore

- [file] `tests/test_ask_mcp.py` — Read `FakeBridge` and the MCP tests to confirm the exact fake contract and whether lifecycle methods are intentionally absent.
- [function] `reasons/ask.py:_build_tools_section` — Shows which fields of each tool mapping are actually consumed beyond `"name"`.
- [function] `reasons/ask.py:_build_mcp_instructions` — Confirms the expected return type and behavior of `get_instructions()`.
- [file] `reasons/cli.py` — Inspect lines around `1432-1452` to see where `connect()` / `close()` are required and whether validation should be lifecycle-aware.
- [general] `python-runtime-protocol-validation` — Explore `typing.Protocol`, `@runtime_checkable`, and why Python runtime protocol checks do not validate signatures.

## Beliefs

- `bridge-core-interface-requires-list-tools-get-instructions-call-tool` — The minimum bridge contract used by `reasons/ask.py` is `list_tools()`, `get_instructions()`, and `call_tool(name, args)`.
- `bridge-lifecycle-interface-requires-connect-close` — CLI-managed bridges additionally require `connect()` and `close()` as shown in `reasons/cli.py:1433` and `reasons/cli.py:1452`.
- `mcp-bridge-implements-core-and-lifecycle-interface` — `McpBridge` in `reasons/mcp_client.py:30` implements `list_tools`, `get_instructions`, `call_tool`, `connect`, and `close`.
- `ask-py-does-not-require-bridge-lifecycle-methods` — `reasons/ask.py` only calls `list_tools`, `get_instructions`, and `call_tool`, so validation there should not require `connect` or `close`.
- `runtime-protocol-checks-do-not-validate-signatures` — Python `@runtime_checkable` protocol checks validate presence only, so production runtime checks should not rely on them for method signature enforcement.
