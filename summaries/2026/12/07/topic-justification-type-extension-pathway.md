---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: What would need to change in line 982 and in `explain` to add a new justification type without silently invalidating it.

The observations are not sufficient to name the exact edit at line 982: the only visible line 982 is `reasons/api.py:982`, `conn = sqlite3.connect(db_path)` inside `show_node`, which is unrelated to justification-type validation. The `explain` implementation we can see starts at `reasons/network.py:817`, and its valid/invalid reason strings are at `reasons/network.py:867` and `:890`. To answer precisely, we would need to read `reasons/network.py` around line 982 and the full body of `Network.explain`.

That said, the required change is clear in shape:

- At line 982, if it is part of the type-dispatch/validation logic in `explain`, add an explicit branch or registry entry for the new justification type. Do not leave it to a default `else: valid = False` or `validators.get(j.type, False)`, because that silently invalidates any new type.
- In `Network.explain` (`reasons/network.py:817`), add validation semantics for the new type before any generic fallback. If the type is unknown, raise or return an explicit “unsupported justification type” error instead of quietly marking it invalid.
- Mirror the same change in the PostgreSQL explain path: `reasons/pg.py:2125` `explain_node`, which has parallel reason strings at `reasons/pg.py:3479` and `:3514`.
- Update the write path so the type can actually be created: `reasons/api.py:406` `add_justification`, `reasons/network.py:496` `add_justification`, and `reasons/pg.py:290` / `:326`. The API visible serialization in `show_node` already preserves `j.type` generically at `reasons/api.py:968-972`.
- Check import/export and review paths: `reasons/import_agent.py:62` only constructs `Justification(type="SL", ...)`, and `reasons/review_justifications.py` only reviews `SL` justifications with multiple antecedents. If the new type must round-trip or be reviewed, those need extension too.
- Add tests for: new type valid, new type invalid, unknown type does not silently become invalid, and SQLite/PostgreSQL explain parity.

A safer design is to introduce a centralized `JUSTIFICATION_VALIDATORS` registry or enum and have line 982 and `explain` delegate to it, so adding a type is one explicit registration rather than a scattered `if/elif` chain.

## Topics to Explore
- [file] `reasons/network.py` — Contains `Network.explain` at line 817 and the valid/invalid reason strings at 867/890; line 982 needs inspection.
- [function] `reasons/api.py:add_justification` — Public write path that must accept and persist the new justification type.
- [function] `reasons/pg.py:explain_node` — PostgreSQL explain path and parallel validation messages at 3479/3514.
- [file] `reasons/import_agent.py` — Import/export round-trip currently constructs only `type="SL"` justifications.
- [general] `justification-type-registry` — Central dispatch/enum to prevent silent invalidation across explain, add, import, and export paths.

## Beliefs
- `explain-has-multiple-implementations` — `explain` exists in `reasons/mcp_server.py:88`, `reasons/network.py:817`, `reasons/pg.py:2125`, and `reasons/api.py:1104`, so validation changes must be mirrored.
- `justification-types-are-plain-strings` — No `JustificationType`, `JUSTIFICATION_TYPES`, or equivalent enum was found; `type` is a free-form string.
- `network-explain-uses-j-type-in-reason` — `reasons/network.py:867` and `:890` format valid/invalid reasons using `j.type`.
- `pg-explain-node-has-parallel-reason-strings` — `reasons/pg.py:3479` and `:3514` format valid/invalid reasons using `jtype`.
- `import-agent-only-builds-SL` — `reasons/import_agent.py:62` constructs `Justification(type="SL", ...)`, so new-type import handling is not automatic.
