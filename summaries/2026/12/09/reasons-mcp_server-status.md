---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Function: status in reasons/mcp_server.py

# `status=status or None` in `reasons/mcp_server.py`

This line is **not** a symbol definition on its own — it is a single keyword argument passed to `api.list_nodes(...)` inside the MCP tool `list_beliefs`. It is worth explaining on its own because it encodes a **sentinel-conversion contract** that appears repeatedly across the file (`namespace=namespace or None`, `limit=limit or None`, `new_id=new_id or None`, `proposal_status=proposal_status or None`).

The left-hand `status` is `api.list_nodes`'s parameter name; the right-hand `status` is the local parameter of `list_beliefs`.

---

## 1. Purpose

The MCP tool `list_beliefs` is exposed to LLM clients via FastMCP. Its schema needs a **concrete, JSON-serializable default**, so the author uses `""` (empty string) as the "no filter provided" sentinel instead of `None`. But the downstream `api.list_nodes` API presumably expects `None` for "no filter," not `""`.

`status=status or None` exists to bridge that impedance mismatch:

- If the caller (an LLM or a test) does not pass `status`, it is `""`.
- `"" or None` evaluates to `None`.
- `api.list_nodes` receives `None` → applies no truth-value filter.

It is the equivalent of a JavaScript `value || null` idiom, used deliberately to normalize the MCP-tool surface (`""`,`0`,`false`) into the pythonic API's `Optional[...]` surface.

## 2. Contract

- **Precondition (declared):** `status ∈ {"", "IN", "OUT"}` — per the docstring: *"Filter by truth value — 'IN', 'OUT', or empty for all."*
- **Precondition (implicit, not enforced):** Case and whitespace are passed through unchanged. `"in"` or `" IN "` are forwarded verbatim to `api.list_nodes`; whether that raises or is normalized is undefined here.
- **Postcondition:** The value bound to `api.list_nodes`'s `status` kwarg is either `None` (when the caller passed a falsy string, i.e. `""`) or the exact string the caller passed.
- **Invariant:** Every invocation of `api.list_nodes` receives a value that is *either* `None` or a non-empty string — never `""`.

## 3. Parameters

The underlying `list_beliefs` parameter:

| Parameter | Type | Default | Meaning | Edge cases |
|---|---|---|---|---|
| `status` | `str` | `""` | Filter beliefs by truth value | `""` → `None`; any other truthy string passes through; `"In"`/`"in"` not normalized; `" "` (space) is truthy and passed verbatim |

Because `str` has exactly one falsy value — the empty string — this line effectively means "empty string becomes `None`." No other `str` value triggers the `or None` branch. (Contrast with `limit=limit or None`, where `0` — a documented "no limit" value — also becomes `None`.)

## 4. Return Value

`status or None` itself returns:

- `None` when `status == ""` (or any falsy value — impossible here given the `str` type).
- The same `str` object otherwise (no copy, no normalization).

This value is consumed only as a kwarg to `api.list_nodes`. The overall `list_beliefs` function then returns:

- A newline-joined string of IDs when `output_format == "names-only"`.
- A `json.dumps(result, indent=2)` string otherwise.

Callers must handle a JSON-encoded string (which may itself encode an error shape from `api.list_nodes` if that function is designed to return one — see the tests).

## 5. Algorithm

Evaluation of the line, exactly:

1. `list_beliefs` is invoked. Python binds the `status` parameter to the caller's argument, or to `""` if absent.
2. `status or None` evaluates: Python returns `status` if it is truthy, otherwise `None`. For `str`, "truthy" means "not empty."
3. The result is bound to the keyword argument `status` of `api.list_nodes`.
4. `api.list_nodes` is called with the remaining kwargs (`premises_only`, `namespace=namespace or None`, `limit=limit or None`, `offset=offset`, `db_path=_get_db()`).
5. **Note the `offset=offset` line is *not* converted with `or None`** — `offset=0` is passed through as `0`. This is an intentional asymmetry: `offset=0` is semantically meaningful (start at the beginning), whereas `limit=0` is documented as "no limit" and is mapped to `None`.

## 6. Side Effects

- **No mutation** of `status` or the local scope.
- **Indirect side effect:** `_get_db()` is called as part of the same `api.list_nodes(...)` invocation, which lazily resolves `_db` on first call (`_find_db()` walks the cwd and possibly hits the filesystem via `os.path.exists`). Subsequent calls short-circuit on the module-level `_db`.
- `api.list_nodes` is expected to be a read-only call, but that is an assumption of the underline API, not visible here.

## 7. Error Handling

- **No `try`/`except`** in `list_beliefs`. Any exception raised by `api.list_nodes` (e.g., invalid `status`, DB corruption, `sqlite3.Error`) propagates to FastMCP, which turns it into a tool-call error response. This is inconsistent with sibling tools (`show`, `explain`, `add`, `retract`, `assert_belief`, `add_justification`, `trace`) which catch `KeyError`/`ValueError` and return `{"error": ...}` JSON.
- `status` is **not validated** here. If `api.list_nodes` does not accept `"pending"` or `"unknown"`, the failure surfaces from the `api` layer, not from `list_beliefs`.
- The `or None` idiom silently swallows the distinction between "caller passed `''`" and "caller passed nothing" — both collapse to `None`. That is usually desired for filters, but it means a caller cannot express "match only nodes with empty status" (if such nodes existed). The type system does not prevent that misuse.

## 8. Usage Patterns

Typical MCP-client behavior:

```jsonc
// no status filter
{"query_only": true}   // status defaults to ""

// filter IN
{"status": "IN"}

// filter OUT
{"status": "OUT"}
```

In-process tests (`tests/test_mcp_server.py`) typically call `list_beliefs()` or `list_beliefs(status="IN")` directly and assert on the returned JSON.

**Caller obligations:**

- Pass `"IN"`, `"OUT"`, or omit — passing any other string is undefined behavior at this layer.
- Do not rely on `"in"`/`"out"` being case-insensitive; nothing here normalizes case.
- Do not pass `status=" "`; it is a valid (truthy) string and will be forwarded.

## 9. Dependencies

- **`api.list_nodes`** (`reasons/api.py`, presumably) — provides the contract that `status=None` means "no filter." This is the load-bearing assumption of the whole line.
- **`FastMCP` / `@mcp.tool()`** — determines the JSON schema for `list_beliefs`, which is why `""` (not `None`) is the default. FastMCP tool schemas typically want a concrete default type rather than `null`.
- **`_get_db()`** — same call; lazily resolves the on-disk DB path (`REASONS_DB` env var → cwd walk → `api.DEFAULT_DB`).

---

## Assumptions Not Enforced by the Type System

1. **`api.list_nodes(status=None)` == "unfiltered"**. This is not visible in the signature of `list_beliefs`; only tests (or the `api` source) can verify it.
2. **`status` accepts only `"IN"`/`"OUT"`**. The type is `str`, so `"banana"` type-checks but is presumably rejected deep in SQL/dict-lookup code.
3. **`status` is case-sensitive and not whitespace-trimmed.** No `.strip()` or `.upper()` is applied.
4. **`""` is the only falsy `str`.** The `or None` branch has no other possible trigger given the `str` annotation — if someone widened the schema to `str | None` later, `None` would also trigger the branch (harmless), but a caller passing `0` (if the schema ever allowed it) would be silently dropped as "no filter."
5. **`api.list_nodes` is read-only.** No transaction/rollback is performed here.

---

## Topics to Explore

- [function] `reasons/api.py:list_nodes` — Confirm that `status=None` means "no filter" and how unknown `status` values are handled (raise vs. return empty).
- [file] `tests/test_mcp_server.py` — The tests that pin down the `""` → `None` contract for `status`, `namespace`, `limit`, and `offset`.
- [function] `reasons/mcp_server.py:list_proposals` — The other function that uses the same `proposal_status or None` sentinel trick; compare how it handles invalid statuses (it doesn't, either).
- [general] `mcp-tool-default-sentinel-pattern` — Why FastMCP tools use `""`/`0` defaults instead of `None` — it's a JSON-schema/LLM-client ergonomics decision worth verifying.
- [file] `reasons/mcp_server.py` — Compare error-handling coverage: `list_beliefs` has no `try`/`except`, whereas `show`, `explain`, `add`, `retract`, etc. do; consider whether this asymmetry is intentional.

---

## Beliefs

- `list-beliefs-maps-empty-status-to-none` — `list_beliefs` converts a `status` of `""` to `None` before calling `api.list_nodes` via `status or None`.
- `list-nodes-none-status-means-unfiltered` — `api.list_nodes` is expected to interpret `status=None` as "no truth-value filter" (assumption, not enforced by types).
- `list-beliefs-lacks-error-handling` — Unlike `show`, `explain`, `add`, and `retract`, `list_beliefs` has no `try`/`except` and will propagate exceptions from `api.list_nodes` to FastMCP.
- `mcp-tools-use-string-sentinels-not-none-defaults` — MCP tool parameters use `""`/`0` defaults (e.g., `status`, `namespace`, `limit`) rather than `None` so FastMCP can emit a concrete default in the JSON schema.
- `status-values-are-in-out-or-empty` — The docstring constrains `status` to `"IN"`, `"OUT"`, or `""`; no case or whitespace normalization is performed.
