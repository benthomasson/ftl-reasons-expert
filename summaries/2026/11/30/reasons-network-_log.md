---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-11-30
---

# Function: _log in reasons/network.py

## Purpose

`Network._log` is a small private helper that appends an audit-trail entry to `Network.log`. It exists so that network mutations and propagation events can be recorded consistently in one place, instead of every method constructing the same dictionary shape manually.

The docstring says “Record a propagation event,” but in practice it logs any network event: node additions, retractions, assertions, nogood detection, backtracking, supersession, justification changes, challenges/defenses, recomputation, and propagation warnings.

## Contract

Preconditions:

- `self.log` exists and is normally the in-memory `list[dict]` initialized in `Network.__init__`.
- Callers should pass strings for `action`, `target`, and `value`, but this is only a type hint and is not enforced at runtime.
- `target` does not need to refer to an existing node. For example, `_propagate` logs dangling dependent IDs as `"warn"` entries.

Postconditions:

- Exactly one new dict is appended to `self.log`.
- The appended dict has exactly these keys:
  - `"timestamp"`
  - `"action"`
  - `"target"`
  - `"value"`
- Existing log entries are not modified.
- The function returns `None` implicitly.
- The timestamp is generated at the time of the call using local, timezone-naive time with second precision.

Invariants:

- The log is append-only within normal `_log` usage.
- Entry order is call order, not necessarily true chronological order if the system clock changes.
- The timestamp is not guaranteed unique. Multiple events in the same second can share the same timestamp string.
- `_log` does not validate that `target` names a node or that `value` has any particular meaning.

## Parameters

- `action: str`  
  Short event label. Examples in the file include `"add"`, `"retract"`, `"assert"`, `"nogood"`, `"backtrack"`, `"supersede"`, `"add-justification"`, `"challenge"`, `"convert-to-premise"`, `"remove-justification"`, `"recompute"`, `"propagate"`, and `"warn"`.

- `target: str`  
  Usually a node ID or other affected identifier. In most calls this is the node whose state changed, but it can also be a nogood ID, challenge ID, or even a dangling dependent ID.

- `value: str`  
  Action-specific detail. Often a truth value such as `"IN"` or `"OUT"`, but sometimes a reason string, a stringified list of node IDs, or a diagnostic message.

Because Python does not enforce type hints, non-string values would be stored as-is if passed. The function makes no attempt to validate or normalize them.

## Return Value

Returns `None`.

Callers should not expect the created log entry back. If they need to inspect the event, they must read `network.log[-1]` or otherwise query `network.log`.

## Algorithm

1. Call `datetime.now()` to get the current local, timezone-naive datetime.
2. Convert it to an ISO 8601 string with second precision via `.isoformat(timespec="seconds")`.
3. Build a new dictionary containing:
   - `"timestamp"`: the generated timestamp string
   - `"action"`: the supplied action
   - `"target"`: the supplied target
   - `"value"`: the supplied value
4. Append that dictionary to `self.log`.
5. Return `None`.

## Side Effects

- Mutates `self.log` by appending one dictionary.
- Performs no file I/O, network I/O, logging-module calls, or persistence.
- Does not mutate nodes, justifications, nogoods, metadata, or truth values.
- Reads the system clock via `datetime.now()`.

The event is only in memory. If the network is serialized, some other code must preserve `Network.log` if the audit trail needs to survive.

## Error Handling

There is no explicit error handling and no validation.

Potential failures:

- If `self.log` does not exist, accessing it raises `AttributeError`.
- If `self.log` is not appendable, calling `.append(...)` raises `AttributeError` or another relevant exception.
- If `datetime.now()` or `.isoformat(...)` fails due to an unusual environment or monkeypatching, that exception propagates.
- Passing non-string values does not raise; they are stored as-is.

No exceptions are caught or converted into return values. If `_log` succeeds, it is silent.

## Usage Patterns

`_log` is called internally throughout `Network` as a side effect of operations such as:

- `add_node`
- `retract`
- `assert_node`
- `add_nogood`
- `supersede`
- `add_justification`
- `challenge`
- `defend` indirectly through `challenge`
- `convert_to_premise`
- `remove_justification`
- `recompute_all`
- `_propagate`

Callers use it as an audit hook, not as a return-value API. The logged event may be written before or after the actual state mutation depending on the caller. For example, `retract` changes the node to `"OUT"` and then logs, while `_propagate` logs a dependent after computing and assigning its new truth value.

Caller obligations:

- Do not rely on the return value.
- Treat `network.log` as append-only audit data.
- Be aware that timestamps are naive local timestamps, unlike many node timestamps elsewhere in the file that use `datetime.now(timezone.utc)`.
- Be aware that `_log` does not validate `target`; entries may reference non-existent or dangling IDs.
- If concurrent access is possible, external synchronization is needed; `_log` itself has no lock.

## Dependencies

- `datetime.datetime`, imported at the top of `reasons/network.py`.
- `self.log`, initialized in `Network.__init__` as `self.log: list[dict] = []`.

No other modules, files, or external services are involved.

## Topics to Explore

- [function] `reasons/network.py:_propagate` — Drives cascading truth-value changes and is a major producer of `"propagate"` and `"warn"` log entries.
- [file] `reasons/storage.py` — Check whether `Network.log` is serialized and whether naive local timestamps cause persistence or comparison problems.
- [file] `tests/test_network.py` — Look for assertions on log entry shape, actions, targets, values, and timestamp expectations.
- [general] `timestamp-timezone-consistency` — Compare `_log`’s naive local timestamps with the timezone-aware UTC timestamps used by several node lifecycle methods.
- [file] `reasons/__init__.py` — Review the `Node`, `Justification`, and `Nogood` types referenced by the methods that call `_log`.

## Beliefs

- `_log-appends-dict-to-network-log` — Each `_log` call appends one dict with `timestamp`, `action`, `target`, and `value` keys to `Network.log`.
- `_log-does-not-validate-target-existence` — `_log` stores the supplied `target` string without checking whether it names an existing node.
- `_log-timestamp-is-naive-local-seconds` — `_log` uses `datetime.now().isoformat(timespec="seconds")`, producing local, timezone-naive timestamps with second precision.
- `_log-is-invoked-by-network-mutators` — Network mutation and propagation methods such as `add_node`, `retract`, `assert_node`, and `_propagate` call `_log` as an audit side effect.
- `_log-is-in-memory-audit-trail` — `_log` performs no persistence or external I/O; it only appends to the in-memory `Network.log` list.
