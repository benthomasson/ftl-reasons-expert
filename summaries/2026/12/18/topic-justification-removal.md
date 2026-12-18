---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Explore whether an existing over-strong ALL justification can be removed or replaced, because `add_justification` only appends alternatives.

## Short answer

`add_justification` is append-only. It does not replace, weaken, or remove an existing justification. If a node already has an “over-strong ALL” justification, adding another justification creates an **alternative** while leaving the old ALL justification in place. Because a node stays `IN` if any justification is valid, the old over-strong justification can continue to support the node unless it is explicitly removed.

The codebase does provide `remove_justification`, but only by positional index and with safeguards. There is no observed `replace_justification` API. So replacement is a two-step operation: **add the replacement first, then remove the old justification by index**. If the old ALL justification is the node’s only justification, you cannot remove it first because `remove_justification` raises `ValueError` for a node with only one justification.

## Evidence from the code

### `add_justification` only appends

- `Network.add_justification` is defined at `reasons/network.py:496`.
- The API wrapper is `reasons/api.py:406`, and it eventually calls `net.add_justification(...)` at `reasons/api.py:461` and `reasons/api.py:468`.
- The MCP wrapper is `reasons/mcp_server.py:204`, calling `api.add_justification(...)` at `reasons/mcp_server.py:216`.
- The tests are explicitly named “appending justifications to existing nodes” in `tests/test_add_justification.py`.
- `test_add_justification_to_derived_node` asserts that adding to a node with one justification results in `len(net.nodes["b"].justifications) == 2`.
- `test_add_cp_justification` checks that after adding a CP justification to an existing node, `node["justifications"][1]["type"] == "CP"`, which is consistent with append-to-end behavior.
- `test_added_justification_keeps_node_in_after_retract` confirms the intended semantics: adding an alternative keeps the node `IN` when one antecedent is retracted. It does not remove the original justification.

So if the goal is to eliminate an over-strong ALL justification, `add_justification` alone is insufficient. It will leave the old justification on the node.

### `remove_justification` exists and is the removal mechanism

- `Network.remove_justification` is defined at `reasons/network.py:704`.
- The API wrapper is `reasons/api.py:1201`, and it dispatches to PostgreSQL at `reasons/api.py:1207` or calls `net.remove_justification(...)` at `reasons/api.py:1210`.
- The PostgreSQL implementation is `reasons/pg.py:1440`.
- The CLI command is `cmd_remove_justification` at `reasons/cli.py:93`, registered as `"remove-justification"` at `reasons/cli.py:4373`.
- Tests in `tests/test_remove_justification.py` confirm:
  - removing one of two justifications works and preserves the remaining one,
  - removal can cause the node to go `OUT`,
  - removal cascades to dependents,
  - dependents are cleaned up,
  - removing a premise raises an error,
  - removing the only justification raises `ValueError` matching `"only one justification"`,
  - a bad index raises `IndexError`.

So the removal primitive exists. It is index-based, not label-based or type-based.

### Replacement requires add-then-remove

There is no observed `replace_justification` function. The practical replacement flow is:

1. Inspect the node and find the index of the over-strong ALL justification, e.g. via `show_node` output or `net.nodes[node_id].justifications`.
2. If the node has only that one justification, add the replacement first:
   - `api.add_justification(node_id, sl=..., label="replacement", db_path=db)`
   - This appends the new justification.
3. Remove the old ALL justification by its original index:
   - `api.remove_justification(node_id, old_index, db_path=db)`

If the node already has more than one justification, the old ALL can be removed directly by index. If the old ALL is the only justification, removing first will fail due to the single-justification guard in `test_error_on_single_justification`.

Be careful with index stability: because `add_justification` appends, adding the replacement does not shift an existing justification’s index if the old justification was already present. But if you remove multiple justifications, remove in descending index order or re-read the node between removals.

### MCP exposure is append-only

The observed MCP server defines `add_justification` at `reasons/mcp_server.py:204`, but the observations do not show an MCP `remove_justification` definition. So an MCP caller can append alternatives but cannot remove/replace through that wrapper. Removal must go through `reasons/api.py:1201`, the CLI `remove-justification` command, or direct `Network`/`PgApi` usage.

### What is missing: actual ALL semantics

The search `over_strong_or_ALL_search` did not find a concrete `ALL` justification type or `mode == "ALL"` handling. It only matched generic strings like `"Merge access_tags from all justification antecedents..."` in `reasons/network.py:205` and `"all justifications invalid"` in `tests/test_report_belief.py:106`.

So the observations are enough to establish the API mechanics, but not enough to confirm exactly what an “ALL justification” is in this codebase. To verify that, inspect:

- the `Justification` class definition,
- `reasons/network.py:496` and `reasons/network.py:704` for how justification types are evaluated,
- `reasons/pg.py:290` and `reasons/pg.py:1440` for PostgreSQL parity,
- any code that checks justification type or mode against `"ALL"`.

Also inspect `reasons/network.py:661`, whose docstring says `"""Strip all justifications from a node, making it a premise."""` That may be another relevant operation, but the provided observations do not include its function name or signature.

## Topics to Explore

- [file] `reasons/network.py` — Inspect `add_justification` around line 496 and `remove_justification` around line 704, including truth-value recalculation, dependent cleanup, and whether any “ALL” type/mode is handled.
- [function] `reasons/network.py:add_justification` — Confirm append-only behavior and check whether duplicate justifications, labels, or replacement semantics are handled.
- [function] `reasons/pg.py:remove_justification` — Verify PostgreSQL removal has the same index-based behavior and single-justification guard as the SQLite/Network path.
- [general] `ALL-justification-semantics` — Search for the `Justification` class and any code that evaluates justification types or modes, because the provided search did not reveal a concrete `ALL` mode.
- [file] `reasons/mcp_server.py` — Check whether MCP callers need a new remove/replace justification tool, since only `add_justification` is visible in the observations.

## Beliefs

- `add-justification-appends` — `Network.add_justification` appends a new justification; tests expect a node with one existing justification to have two after adding another.
- `remove-justification-is-index-based` — `Network.remove_justification(node_id, index)` removes one justification by positional index, not by label or justification type.
- `replace-requires-add-before-remove` — Replacing a node’s only justification requires adding the replacement first because `remove_justification` raises `ValueError` when only one justification remains.
- `mcp-exposes-add-not-remove` — The observed MCP server exposes `add_justification` but does not define `remove_justification`, so MCP is append-only for justifications.
- `all-mode-not-confirmed-by-search` — The provided search found no concrete `ALL` justification type or mode; it only matched generic “all” text such as `"all justifications invalid"` in `tests/test_report_belief.py`.
