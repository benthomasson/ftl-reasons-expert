---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Add tests with encoded delimiters and unusual agent-ID characters to pin down client and server behavior.

# Adding Tests for Encoded Delimiters and Unusual Agent-IDs

## Why this task exists

The codebase treats several string values as **opaque identifiers** that get spliced into structured formats (URLs, namespaced node IDs, merkle hashes, shell commands) using bare `f"{...}"` interpolation. Nothing in the observations shows validation or encoding at any of these boundaries. The task is to lock down the *actual* behavior with tests before someone changes it subtly — because right now the behavior is undefined for inputs like `a/b`, `a:b`, `a b`, `a#frag`, `a|b`, `"quoted"`, and `q?x=1`.

The observations point to **four distinct delimiters** that need coverage:

| Boundary | Delimiter | Where |
|---|---|---|
| HTTP path (client → MIND server) | `/` | `reasons/mind_service.py:34,56` |
| Node-ID namespace (agent prefix) | `:` | `reasons/import_agent.py` (`prefix = f"{agent_name}:"`) |
| Merkle hash input | `\|` | `reasons/merkle.py:34` |
| Shell command suggestion | `"` | `reasons/propose_update.py:256-257` |

---

## 1. Client side: URL construction in `mind_service.py`

The client is the *only* piece of the MIND boundary we can test — the `/api/agents/{agent_id}/...` server is not in this repo.

**Current behavior** (lines 32–63):

```python
endpoint = f"{url}/api/agents/{agent_id}/export"       # line 34
endpoint = f"{url}/api/agents/{agent_id}/beliefs"      # line 56
```

`_resolve_config` (line 11–29) does **no validation** — it just picks `--agent-id` or `MIND_AGENT_ID` and returns it. The only normalization is `url.rstrip("/")` on line 29.

**Tests to add in `tests/test_mind_service.py`:**

- `test_agent_id_with_slash_changes_path` — mock `urllib.request.urlopen`, assert what URL actually reaches the socket for `agent_id="a/b"`. Today it will be `/api/agents/a/b/export` (path split), which is almost certainly a bug — the fix is `urllib.parse.quote(agent_id, safe="")`.
- `test_agent_id_with_hash_is_truncated` — `agent_id="a#x"` should either be rejected or `%23`-encoded; today the fragment survives into the URL and the request targets `/api/agents/a`.
- `test_agent_id_with_question_mark_does_not_inject_query` — `agent_id="a?admin=1"` must not modify `fetch_export`'s query string.
- `test_agent_id_with_space_raises` — assert `urllib` raises a clear error (or that the client pre-encodes to `%20`).
- `test_agent_id_pre_encoded_is_not_double_encoded` — feeding `%2F` already-encoded should not become `%252F`.
- `test_error_message_preserves_agent_id` — line 46 `f"Agent not found: {agent_id}"` should render the raw ID the caller passed, not the URL-encoded form, so users can copy/paste it back.

**Existing tests** (`tests/test_mind_service.py:56,66`) only cover `_resolve_config` and the missing-ID case — they do not touch `fetch_export` or `push_belief` at all.

---

## 2. Namespace delimiter in `import_agent.py`

`_ensure_agent_nodes` builds `active_id = f"{agent_name}:active"` and `_sync_claims`/`_import_claims` use `prefix = f"{agent_name}:"`. Membership is tested with `nid.startswith(prefix)` (search hit: `reasons/import_agent.py:349` `local_agent_ids = {...}` and line ~471 `removed_ids = ...`).

**Consequence for agent names containing `:`:** agent `"a"` and agent `"a:b"` collide — agent `"a:b"`'s nodes (`a:b:active`, `a:b:foo`) all satisfy `startswith("a:")` and get swept into the sync diff for agent `"a"`. Same for `"a"` vs `"a:anything"`.

**Tests to add in `tests/test_import_agent.py`:**

- `test_agent_name_with_colon_does_not_collide` — import `"a"` and `"a:b"`, assert syncing `"a"` does not delete `"a:b:foo"` and that `removed_ids` is scoped to the right set.
- `test_agent_name_with_slash_roundtrips` — `agent_name="a/b"` produces node `"a/b:active"`; assert `show_node` and `what_if_retract` work (node IDs with `/` are legal in SQLite).
- `test_agent_name_with_unicode` — verify the prefix and `startswith` matching behave (Python strings are unicode-clean, so this should pass, but pinning it is cheap).
- `test_agent_name_that_is_prefix_of_another` — `"agent"` vs `"agent-v2"` should NOT cross-match because `"agent-v2:x"` does not start with `"agent:"`.

Note: the observations only show ~400 of 600 lines of `import_agent.py`; the sync-removal logic at the line-471 `removed_ids` site is only partially visible. Cross-check before writing the collision test.

---

## 3. Server-side MCP: comma-delimited `sl`/`unless`

The in-repo "server" is `reasons/mcp_server.py`. Its `add`, `add_justification`, `propose_add` tools take `sl: str = ""` documented as *"Comma-separated antecedent node IDs"*. The split happens deeper in `api.add_node` (not shown in observations). This means **node IDs containing a comma cannot be referenced via these tools**, and node IDs containing `:`/`/` will pass through the positional API but may not survive round-trips through the string-delimited MCP surface.

**Tests to add in `tests/test_mcp_server.py`:**

- `test_add_with_comma_in_node_id_is_rejected_or_split` — pin whatever actually happens.
- `test_sl_with_whitespace_padding` — `sl="premise-a, premise-b"` (with spaces) — does the client strip?
- `test_add_unicode_node_id` — `add("π", "…")` round-trips through `show`.
- `test_show_with_colon_and_slash` — node IDs like `"agent:x/y"` (produced by `import_agent`) must be retrievable through the MCP `show`/`explain` tools.

---

## 4. Merkle `|` delimiter — lock in the negative case

`reasons/merkle.py:34` writes `(text_hash + "|" + ch).encode("utf-8")`. Because `text_hash` and `ch` are SHA-256 hex digests (line 14: `hashlib.sha256(...).hexdigest()`), **they can never contain `|`**, so the delimiter is safe *today*. A test makes this invariant explicit so a future refactor that switches to a different digest encoding cannot silently break it.

- `test_pipe_in_text_does_not_collide` — two justifications whose concatenated string would be identical if not for the `|` separator must produce different hashes.
- `test_known_hex_digest_format` — assert the output matches `^[0-9a-f]{64}$` so `|` appearing inside a digest becomes a failing test rather than a silent collision.

The line-49 combination (`parts.encode("utf-8")`) needs its `parts` assembly inspected — the observation is truncated; likely another delimiter worth a test.

---

## 5. Shell-command escaping in `propose_update.py`

Lines 255–257:

```python
escaped = proposal["proposed_text"].replace('"', '\\"')
lines.append(f"\n**Command:** `reasons update {nid} \"{escaped}\"`")
```

This escapes only `"`. Backticks, `$()`, `\`, and newlines are **not** escaped. The output is not executed (it's markdown for the user to copy), so this is a usability bug, not an execution vulnerability — but tests should pin the current behavior so that a "fix" and the corresponding test move together.

- `test_command_suggestion_escapes_double_quote` — baseline.
- `test_command_suggestion_does_not_escape_dollar` — records the current gap.
- `test_command_suggestion_handles_newline` — embed `\n` in `proposed_text`.

---

## What's missing from the observations

- **The MIND server code** (`/api/agents/...` handler) is not in the repo. So "server behavior" for agent-IDs is only testable indirectly — via the URL that `fetch_export`/`push_belief` would emit (mock `urllib.request.urlopen`) and via whatever error path the server returns. If there is a real server in a sibling repo, cross-repo tests are needed to assert round-trip behavior.
- **Full `mind_service.py`** — we have fragments but not the complete file. Read it before writing tests so assertions target the actual `urlopen` call site.
- **Full `import_agent.py` sync path** — only ~400/600 lines are shown; the `removed_ids` diff at approximately line 471 is not fully visible.
- **`api.add_node` splatting of `sl`/`unless`** — needed to know whether the MCP comma-split happens in the tool, the API, or deeper. Tests should target the boundary the tool advertises.

---

## Topics to Explore

- [file] `reasons/mind_service.py` — Read the full file to see the exact `urlopen`/`Request` call sites so URL-mocking tests target real objects, not stubs
- [function] `reasons/import_agent.py:_sync_claims` — The `local_agent_ids`/`removed_ids` logic that cross-matches on `startswith(prefix)`; add prefix-collision tests here
- [function] `reasons/merkle.py:compute_content_hash` — Verify the `parts` assembly at line 49 to confirm whether the `|` invariant is the only delimiter that matters
- [file] `reasons/api.py` — Look for `add_node`'s handling of `sl=`/`unless=` to know where the MCP comma-split occurs
- [general] `url-encoding-policy` — Decide whether the project's stance is "encode in client" (fix `mind_service`) or "reject at CLI" (fix `cli.py --agent-id` validation)

## Beliefs

- `mind-service-url-builds-without-encoding` — `fetch_export` and `push_belief` interpolate `agent_id` into URL paths via raw f-strings with no `urllib.parse.quote` call (reasons/mind_service.py:34,56)
- `import-agent-uses-colon-prefix` — Agent namespacing uses `f"{agent_name}:"` as prefix and `nid.startswith(prefix)` for membership, so agent names containing `:` can collide (reasons/import_agent.py)
- `merkle-hash-delimiter-is-safe-because-hex` — `reasons/merkle.py:34` joins SHA-256 hex digests with `|`, and hex output cannot contain `|`, so the delimiter cannot be spoofed by text content
- `mcp-sl-is-comma-delimited` — The MCP `add`/`add_justification`/`propose_add` tools accept `sl` and `unless` as comma-separated strings, so node IDs containing commas are unaddressable through those tools
- `mcp-tools-return-error-json-not-raises` — MCP tool functions catch `KeyError`/`ValueError` and return `json.dumps({"error": ...})` rather than raising, making the error message the primary client contract to test (reasons/mcp_server.py)
