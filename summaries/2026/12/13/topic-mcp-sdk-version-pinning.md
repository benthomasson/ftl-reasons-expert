---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-13
---

# Topic: `pyproject.toml` only requires `mcp>=1.0`; emission range is a function of the actual installed version, so tests should record or constrain it.

## Explanation

### What the code actually pins

In `pyproject.toml`, the MCP dependency is declared as an optional extra with only a lower bound:

```toml
mcp = ["mcp>=1.0"]
```

(`pyproject.toml`, `[project.optional-dependencies]` — the only MCP-related line; there is no upper bound, no `~=`, no `==`). Whatever `pip`/`uv` resolves at install time — `1.0`, `1.10`, `1.25`, or a future `2.x` — satisfies this constraint.

### What "emitted" means here

`reasons/mcp_server.py` builds its protocol surface at import time:

- Lines 12–17 import `FastMCP` from `mcp.server.fastmcp`, and raise an actionable `ImportError` if it isn't installed.
- Line 19 instantiates `mcp = FastMCP("reasons")`.
- Each `@mcp.tool()` decorator (e.g. `search` at line ~62, `show` at ~73, `explain` at ~84, `list_beliefs` at ~93, `add` at ~118, `retract` at ~136, `assert_belief` at ~150, `what_if` at ~162) causes the SDK to **introspect the function signature and docstring** and emit a tool entry (`name`, `description`, `inputSchema`) plus the `initialize` handshake (protocol version, capabilities).

That emitted payload — schema shape, `title`/`annotations` fields, protocol version negotiation, instruction handling — is produced by whatever `mcp` version is installed. With `mcp>=1.0`, the "emission range" is therefore *unbounded*: behavior is a function of the resolved SDK version, not of the codebase.

### Why tests should record or constrain it

`tests/test_mcp_server.py` gates on presence, not version:

```python
pytest.importorskip("mcp")   # line 9
```

`importorskip` skips the module only when `mcp` is *unimportable*; it does **not** skip or assert on a specific `mcp` version. So:

1. A new `mcp` release that changes schema generation (e.g. how `Optional[str]` maps to `anyOf`, extra `"title"`, different protocol version) could change what the server emits without any test failing at import — or could break assertions that were written against the old shape.
2. `grep_mcp_version_handling` in the observations returns **zero** matches for `__version__`, `mcp.*version`, or `installed` checks inside tests (the 8 hits shown are all unrelated `sentence-transformers` skips in cluster/derive/api tests). So today, nothing constrains or records the emitted surface.
3. `tests/test_ask_mcp.py` uses a hand-rolled `FakeBridge` (`tools=` list of pre-shaped dicts at lines 22–33), so the client-side `ask()` tests also exercise *no* real `mcp` SDK behavior — that path is insulated from version drift by construction, but that also means it can't detect drift.

The two mitigations named in the statement are the standard ones:

- **Record** — add a snapshot/golden test that captures `mcp.list_tools()` (or whatever API the installed SDK exposes) and asserts it byte-for-byte; regenerate deliberately on upgrade.
- **Constrain** — tighten `mcp>=1.0` to a bounded range (`mcp>=1.0,<2`) so an SDK bump is a conscious dependency change rather than a silent behavior change.

### What the observations do *not* show (caveats)

- **"Emission" is used ambiguously in the codebase.** The only literal match — `tests/test_pubsub.py:342`, *"the exception must prevent both save and event emission"* — refers to **pubsub event emission**, not MCP protocol emission. `locate_emission_range_tests` returns `0` matches, so **no test currently asserts an emission range at all**. If the statement is about MCP payloads, it is a proposed change, not a described existing test.
- **`reasons/mcp_server.py` is only shown through line 200 of 600**, so the bottom (likely `if __name__ == "__main__": mcp.run()` and more `@mcp.tool` registrations) is not observed. The emitted surface is therefore larger than what's shown.
- **`McpBridge` is not shown.** `tests/test_ask_mcp.py` imports `_build_tools_section`, `_build_mcp_instructions`, `extract_tool_call` from `reasons.ask`, and uses `FakeBridge` as a stand-in — but the real `McpBridge` implementation (which would show how emitted schemas are actually consumed) is absent from the observations.
- **No CI config or lockfile is shown**, so whether `mcp` is actually pinned transitively (e.g. `uv.lock`, `requirements*.txt`, tox constraints) cannot be confirmed — the statement's premise ("only requires `mcp>=1.0`") is true of `pyproject.toml` but may not be true of the resolved environment.

## Topics to Explore

- [file] `reasons/mcp_server.py` — Read lines 200–600 to see the full set of `@mcp.tool()` registrations and the `__main__`/`mcp.run()` entrypoint; that surface is what a snapshot test would need to capture.
- [function] `reasons/ask.py:_build_tools_section` — The client-side consumer of emitted tool schemas; useful to know exactly which fields (`name`, `description`, `input_schema.properties`) the tests already depend on.
- [file] `reasons/ask.py` — Locate the real `McpBridge` that `FakeBridge` in `tests/test_ask_mcp.py` substitutes; it defines what "emitted payload" means on the client side.
- [general] `mcp-version-pin` — Decide whether to bound the extra (`mcp>=1.0,<2`) or add a golden test capturing the SDK's emitted tool list; these are the two mitigations the statement proposes.
- [file] `tests/test_mcp_server.py` — Existing coverage of the tool functions is a natural place to add a snapshot/`list_tools` assertion that records the emitted server surface.

## Beliefs

- `mcp-dependency-is-unbounded` — `pyproject.toml`'s `mcp` extra declares `mcp>=1.0` with no upper bound or `~=` pin.
- `mcp-server-emits-tools-via-fastmcp` — `reasons/mcp_server.py` instantiates `FastMCP("reasons")` and registers each tool with `@mcp.tool()`, so the emitted `name`/`description`/`inputSchema` payload is generated by the installed `mcp` SDK.
- `mcp-tests-gated-by-presence-not-version` — `tests/test_mcp_server.py:9` uses `pytest.importorskip("mcp")`, which skips only when unimportable and asserts no version.
- `emission-range-tests-absent` — The observation `locate_emission_range_tests` returned zero matches, so no existing test records or asserts an "emission range" for MCP.
- `pubsub-emission-is-unrelated` — The sole literal `emission` match, `tests/test_pubsub.py:342`, refers to pubsub event emission, not MCP protocol emission.
- `fakebridge-isolates-ask-tests` — `tests/test_ask_mcp.py` exercises `ask()` against a hand-built `FakeBridge` whose `tools` list is pre-shaped, so client-side tests do not exercise the real `mcp` SDK.
