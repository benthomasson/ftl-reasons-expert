---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: TestProposeUpdateTool in tests/test_mcp_server.py

# `TestProposeUpdateTool` — Test Class Explanation

## Purpose

`TestProposeUpdateTool` is a unit-test class for the MCP server tool `mcp_server.propose_update`. It exists to verify the behavior of the "propose update" tool when its underlying LLM call is stubbed out. Specifically, it validates three behaviors of `propose_update`:

1. **Default (store=True)**: LLM proposals are persisted as pending proposals and returned with a `stored_count`.
2. **`store=False`**: LLM proposals are *not* persisted; they are returned inline with an `llm_proposals` count and no `stored_count`.
3. **Empty LLM result (`[]`)**: Zero proposals → `llm_proposals == 0` and nothing is stored.

The tests use `unittest.mock.patch` to intercept the actual LLM call at `reasons.propose_update.invoke_model`, so no network/LLM is required.

## Contract

**Preconditions (of the tests / implied contract on `propose_update`):**
- The `db` fixture has initialized the DB and created nodes `premise-a`, `premise-b`, and `derived-c`, and set `mcp_server._db` to that path.
- `reasons.propose_update.invoke_model` is patchable — i.e., it must be a module-level symbol imported by value (`from ... import invoke_model`) or accessed via the module attribute so the patch target resolves. *(Patch target `reasons.propose_update.invoke_model` implies the symbol exists at that path in the `propose_update` module.)*
- `mcp_server.propose_update` and `mcp_server.list_proposals` both return JSON-serializable strings (they are parsed with `json.loads`).

**Postconditions:**
- When `store=True` (default): a proposal is written to the underlying proposal store; `list_proposals()["count"]` reflects it.
- When `store=False`: no proposal is written; `list_proposals()["count"] == 0`.
- The returned JSON in store mode contains `stored_count` (int) and `stored` (list of dicts with at least `action`).
- The returned JSON in non-store mode contains `proposals` and `llm_proposals`, and **must not** contain `stored_count`.
- `llm_proposals` equals the number of items parsed from the mocked LLM response.

**Invariants:**
- `propose_update` never mutates node truth values directly (it only creates proposals, not applied changes).
- Graceful degradation: an empty LLM response is not treated as an error.

## Parameters

The tests exercise `mcp_server.propose_update` with:

| Parameter | Type | Meaning in tests | Edge cases |
|-----------|------|------------------|------------|
| `belief_ids` | `list[str]` | Node IDs to consider for update proposals (`["premise-a"]`) | Not tested: empty list, nonexistent IDs. |
| `proposer` | `str` (optional) | Optional label attached to stored proposals (`"test-llm"`), omitted in some tests | Omitted in `test_propose_update_no_store` and `test_propose_update_empty_result`. |
| `store` | `bool` (default `True`) | Whether to persist LLM output as proposals | Must be honored — tested explicitly. |

**The mocked LLM response shape** (`json.dumps` of a list of dicts) is the effective input contract for the downstream parsing:
- `id` — target node id
- `action` — one of `retract`, `update`, etc.
- `proposed_text` — optional replacement text (None for retract)
- `failure_mode` — categorization (`stale`, `smuggled-premise`, …)
- `basis`, `evidence`, `comment` — provenance fields

Note: the tests never assert on `failure_mode`/`basis`/`evidence`/`comment`, so those fields are assumed to be passed through into the stored proposal but are not pinned by these tests.

## Return Value

`propose_update` returns a JSON string (parsed via `json.loads`). Two shapes:

**Store mode (`store=True`):**
```json
{
  "stored_count": 1,
  "stored": [ { "action": "retract", ... }, ... ]
}
```
(May also contain `llm_proposals`/`proposals`, but the tests only assert the presence of `stored_count` and `stored[0]["action"]`.)

**Non-store mode (`store=False`):**
```json
{
  "proposals": [ ... ],
  "llm_proposals": 1
}
```
`stored_count` must be **absent** (tested via `"stored_count" not in result`).

**Caller obligations:** The caller must `json.loads` the result. If `store=False`, it should read `proposals` to see the LLM's suggestions and treat them as ephemeral.

## Algorithm (as exercised)

1. **Setup**: `db` fixture initializes a temp DB and populates `premise-a`, `premise-b`, `derived-c`, pointing `mcp_server._db` at it.
2. **Mocking**: `patch("reasons.propose_update.invoke_model", return_value=mock_response)` intercepts the LLM call so it yields a fixed JSON list.
3. **Invocation**: `mcp_server.propose_update(belief_ids=["premise-a"], proposer=...)` is called. Internally it (hypothesis):
   - looks up nodes by `belief_ids`,
   - calls the patched `invoke_model` to get LLM proposals,
   - parses the JSON string into a list,
   - if `store=True`, converts each LLM item into a stored proposal record (adding proposer/status/timestamp), returning `stored_count` and `stored`;
   - if `store=False`, returns the ephemeral `proposals` list and `llm_proposals` count.
4. **Assertions**:
   - Store test: `stored_count == 1`, `stored[0]["action"] == "retract"`.
   - Then independently calls `mcp_server.list_proposals()` and asserts `count == 1`.
   - Non-store test: `"proposals" in result`, `llm_proposals == 1`, `stored_count not in result`, and `list_proposals()["count"] == 0`.
   - Empty test: LLM returns `"[]"`, so `llm_proposals == 0`.

## Side Effects

- **DB writes**: In `store=True` mode, `propose_update` persists proposal records into the SQLite DB at `mcp_server._db`. Verified indirectly via `list_proposals()`.
- **DB reads**: `list_proposals` reads from the same DB.
- **Fixture cleanup**: `db` fixture sets `mcp_server._db = None` on teardown (module-level state mutation) to avoid cross-test contamination.
- **No real LLM call**: `invoke_model` is patched, so no network I/O.

## Error Handling

- Not exercised here: what happens when `belief_ids` contains unknown IDs, or when the LLM returns malformed JSON, or when `invoke_model` raises. Other test classes (e.g., `TestProposeRetractTool`) cover missing-node errors; this class covers only the happy path and the empty-list path.
- The empty-response case (`"[]"`) shows that zero proposals is treated as a non-error: `llm_proposals == 0` rather than raising.
- The module is guarded by `pytest.importorskip("mcp")` at the top of the file, so the whole test module is skipped if `mcp` isn't installed.

## Usage Patterns

Typical caller usage:
```python
raw = mcp_server.propose_update(belief_ids=["premise-a"], proposer="agent-x")
data = json.loads(raw)
if "stored_count" in data:            # persisted
    use(data["stored"])
else:                                  # dry-run / preview
    use(data["proposals"])
```
The `store` flag is used as a dry-run preview mechanism (no DB mutation), which the tests explicitly pin.

## Dependencies

- `pytest`, `unittest.mock.patch`, `json`, `os`
- `reasons.api` — `init_db`, `add_node`, `show_node` (used by the fixture and other tests)
- `reasons.mcp_server` — the SUT (`propose_update`, `list_proposals`, `_db`)
- `reasons.propose_update` — module containing `invoke_model` (patch target)
- `mcp` package — the module is skipped entirely if absent

## Assumptions Not Enforced by Types

- That `belief_ids` is a list of existing node IDs — no type-level guarantee; unknown IDs presumably produce an error dict (tested elsewhere).
- That `invoke_model` is imported into `reasons.propose_update` in a way patchable by string name — if it were re-exported via `from ... import invoke_model` into a different namespace, the patch target would still work only if the name is bound there.
- That `propose_update` returns a **string** (not a dict) — the tests call `json.loads` directly. A dict return would break every test here.
- That `list_proposals()` also returns a string with a `count` key.
- That "stored" LLM proposals are structurally compatible with the generic proposal store used by `list_proposals` — the tests assume cross-tool state visibility (writing via `propose_update`, reading via `list_proposals`).

## Topics to Explore

- [function] `reasons/mcp_server.py:propose_update` — The implementation under test; verify how `stored_count` vs `llm_proposals` branching actually works and how `proposer` is threaded into stored records.
- [function] `reasons/propose_update.py:invoke_model` — The patched LLM integration point; understand its prompt shape, retry behavior, and JSON parsing robustness.
- [file] `reasons/mcp_server.py` — Broader context for `list_proposals`, `_db`, and how proposal persistence is shared across tools.
- [general] `dry-run-vs-persisted-proposal-semantics` — How `store=False` is intended to be used by agents (preview before commit) and whether any other tools support the same flag.
- [general] `llm-response-json-contract` — The expected JSON schema (`id`, `action`, `proposed_text`, `failure_mode`, `basis`, `evidence`, `comment`) and whether it is validated before storage.

## Beliefs

- `test-propose-update-is-a-test-class` — `TestProposeUpdateTool` is a pytest test class containing three test methods covering stored, dry-run, and empty LLM responses.
- `propose-update-requires-invoke_model-patch` — `mcp_server.propose_update` invokes `reasons.propose_update.invoke_model`, which the tests must mock to avoid a real LLM call.
- `propose-update-returns-json-string` — Both the return value of `propose_update` and `list_proposals` are JSON strings parsed with `json.loads`.
- `store-false-produces-proposals-not-stored-count` — When `store=False`, the result contains `llm_proposals` and `proposals` but no `stored_count`.
- `default-store-true-persists-proposals` — With the default `store=True`, a proposal is persisted and visible via `list_proposals()["count"] == 1`.
- `propose-update-handles-empty-llm-response` — An LLM response of `"[]"` yields `llm_proposals == 0` without raising.
- `propose-update-requires-mcp-package` — The test module is skipped when `mcp` is not installed due to `pytest.importorskip("mcp")`.
