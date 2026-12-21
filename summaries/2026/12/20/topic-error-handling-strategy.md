---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Decide whether bridge protocol mismatches should be validated centrally or remain natural `AttributeError`s.

# Bridge protocol mismatches: centralize validation, or trust the natural `AttributeError`?

## 1. What the "bridge protocol" actually is

There is no declared protocol. The search for `protocol|Protocol` across the repo returned **zero matches**, and there is no `__getattr__` forwarding anywhere. The bridge contract exists only as a set of call sites — it's a purely implicit, structural (duck-typed) interface:

| Method | Call site | When it fires | Failure consequence |
|---|---|---|---|
| `connect()` | `reasons/cli.py:1559` | startup/registration | immediate, cheap |
| `list_tools()` | `reasons/ask.py:356`, `ask.py:487` | discovery + prompt building | run aborts before model call |
| `get_instructions()` | `reasons/ask.py:377` | prompt building | run aborts before model call |
| `call_tool(name, args)` | `reasons/ask.py:539` | **mid-dispatch** | run aborts after the model chose a tool |
| `close()` | `reasons/cli.py:1578` | teardown | leak, but run already finished |

The only production implementation is `McpBridge` (`reasons/mcp_client.py:30`, "Synchronous bridge to an MCP server over stdio"), and the only place a bridge enters the system is `reasons/cli.py:1558–1560` (`McpBridge(cmd)` → `connect()` → `mcp_servers.append(bridge)`). The de facto spec is `FakeBridge` in `tests/test_ask_mcp.py`.

## 2. What happens today on a mismatch

A non-conforming object in `mcp_servers` raises a bare `AttributeError` at whichever call site it hits first — e.g. `'X' object has no attribute 'get_instructions'` at `ask.py:377`. Three properties of this behavior matter:

1. **It is uncaught.** The only `AttributeError` handler in the entire codebase is `reasons/build_wiki.py:379` (`except (OSError, ValueError, AttributeError)`), which is in the wiki-build path, not the ask/MCP path. A bridge mismatch crashes the whole `ask` run with a traceback.

2. **It can fire very late.** The nasty case is a bridge that has `list_tools` but not `call_tool`: it sails through discovery (`ask.py:486–488`), gets registered in `mcp_tool_map` (`ask.py:488`), and only explodes at `ask.py:539` — *after* prompt construction, *after* the model has emitted a tool call. Worst possible failure point.

3. **The error is locally true but globally unhelpful.** `'X' object has no attribute 'call_tool'` names the missing method but not the contract. An integrator fixes `call_tool`, then trips over `get_instructions` at `ask.py:377` on the next run — one attribute at a time.

One point in favor of the status quo: because there is **no `__getattr__` anywhere** (search returned 0 matches), an `AttributeError` from a bridge call site is an *unambiguous* "method missing" signal. Nothing forwards attribute access, so the error can't be a masked failure from inside a forwarding layer. Natural duck typing is honest here.

## 3. Where central validation could live

`cli.py:1558–1560` is the single ingestion point — the natural chokepoint for a fail-fast check ("validate at the door, not in every room"). Crucially, **tests bypass it**: `FakeBridge` instances are injected directly into `_build_tools_section` (`tests/test_ask_mcp.py:56`), `_build_mcp_instructions` (`:85`), and `ask()` (`:163`). So registration-time validation in `cli.py` would not constrain test doubles at all — partial fakes like `FakeBridge(instructions="")` (`:84`) would keep working. Also note the test at `:168` (`orig_call = bridge.call_tool`) shows tests already monkeypatch the interface method-by-method, which per-call-site guards would interfere with.

## 4. The decision

**Keep `AttributeError` as the runtime enforcement mechanism, but centralize the *contract* — and if any runtime check is added, put it exactly once, at registration in `cli.py:1558–1560`.** Concretely:

- **Do:** declare the five-method contract as a `typing.Protocol` (statically checked, structurally compatible with `FakeBridge` — no inheritance needed, no test changes). Optionally add one `hasattr`-style or `runtime_checkable isinstance` check at `cli.py:1560` so future non-`McpBridge` producers fail at startup with an error that lists the full contract, not one attribute.
- **Don't:** scatter `hasattr` guards or try/except across the call sites in `ask.py`. That duplicates the contract five ways, drifts from usage, and breaks the monkeypatching pattern the tests rely on.

Honest caveat: today this is a *latent* design decision, not a live bug — there is exactly one producer (`cli.py:1558`) and one implementation (`McpBridge`), so in production both options behave identically. The choice is entirely about error quality and future extension points. The one scenario that justifies the registration check is the `list_tools`-without-`call_tool` trap at `ask.py:539`.

## 5. Disambiguation and gaps in the observations

- `reasons/review.py:77/91/106` and `cli.py:3472/3487` mention `"missing-bridge"` — that is an **argumentation-review finding** (a gap between subsystems not connected by antecedents), completely unrelated to MCP bridges. Don't conflate the two senses of "bridge".
- `CLAUDE.md`'s project structure does not list `mcp_client.py`, `ask.py`, or `review.py` at all — the MCP integration is undocumented, which is itself an argument that the contract deserves a written form.
- **Missing evidence that could flip the decision:** (a) the body of `reasons/mcp_client.py` — we only have docstrings, so we can't confirm `McpBridge` implements all five methods or how it wraps transport errors; (b) the exception handling around `ask.py:539` — if `call_tool` failures are already caught and returned as error results, an `AttributeError` there may be handled today; (c) how `ask()` receives `mcp_servers` — if it's exposed via `api.py` to external/LangGraph callers, the trust boundary widens beyond `cli.py` and registration-time validation stops being optional; (d) the full `FakeBridge` definition; (e) the searches only looked for literal `AttributeError` — `hasattr`/`getattr(..., default)` defensive code or broad `except Exception` handlers would not have been caught.

## Topics to Explore

- [file] `reasons/mcp_client.py` — The sole production bridge; verify `McpBridge` implements all five methods and whether it wraps transport errors or lets them raise
- [file] `reasons/ask.py` — Read around lines 350–540 to see whether bridge calls are wrapped in try/except and how `mcp_servers` enters `ask()`
- [function] `tests/test_ask_mcp.py:FakeBridge` — The de facto protocol spec; check which methods each fake implements and whether partial fakes are used per test
- [general] `registration-time-validation` — Whether `cli.py:1558–1560` is the right single chokepoint for fail-fast checks, given that tests bypass it entirely
- [general] `typing-protocol-adoption` — How a `runtime_checkable` Protocol would document the five-method contract without breaking the duck-typed fakes or the monkeypatching at `test_ask_mcp.py:168`

## Beliefs

- `bridge-contract-has-no-protocol` — The bridge contract (connect, list_tools, get_instructions, call_tool, close) exists only as call-site usage; the repo contains zero Protocol definitions and no `__getattr__` forwarding.
- `cli-is-sole-bridge-producer` — `cli.py:1558–1560` is the only place a bridge is constructed and appended to `mcp_servers`; `ask.py` only consumes the list.
- `bridge-mismatch-crashes-uncaught` — The repo's only `AttributeError` handler (`build_wiki.py:379`) is outside the ask/bridge path, so a bridge mismatch propagates unhandled from `ask.py:356`, `377`, `487`, or `539`.
- `call-tool-failure-surfaces-late` — A bridge implementing `list_tools` but not `call_tool` passes discovery (`ask.py:486–488`) and only fails at dispatch (`ask.py:539`), after prompt construction.
- `test-fakes-bypass-registration` — `FakeBridge` instances are injected directly into `_build_tools_section`, `_build_mcp_instructions`, and `ask()` (`test_ask_mcp.py:56/85/163`), so validation at `cli.py:1560` would not constrain test doubles.
