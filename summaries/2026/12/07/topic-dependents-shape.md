---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-07
---

# Topic: Search the codebase for any `"dependents"` key construction (the earlier pattern search was too narrow) to determine whether it is `list[str]` or `list[dict]`.

## Verdict

Every `"dependents"` **key construction** in the codebase produces either an **`int` (a count)** or a **`list[str]` (sorted node IDs)**. There is **no `list[dict]` construction anywhere** — the key never holds a list of dicts. The "too narrow" earlier search likely only looked for literal `"dependents": [{...}]` and missed the `sorted(...)`, `len(...)`, `.get(..., [])`, and test-fixture forms.

## Evidence

### Constructions that produce `list[str]` (sorted IDs)

| Location | Expression | Type |
|---|---|---|
| `reasons/api.py:975` | `"dependents": sorted(node.dependents)` | `list[str]` |
| `reasons/api.py:5042` | `nodes[nid]["dependents"] = sorted(net.nodes[nid].dependents)` | `list[str]` |
| `reasons/pg.py:727` (fed by `:714`) | `"dependents": dependents` where `dependents = sorted(self._find_dependents(cur, [node_id]))` | `list[str]` |

`sorted(...)` over node IDs yields strings; IDs are strings everywhere in tests (`"a"`, `"deploy-prod"`, `"node-c"`).

### Constructions that produce `int` (a count)

| Location | Expression | Type |
|---|---|---|
| `reasons/pg.py:552` | `"dependents": dep_count` | `int` |
| `reasons/api.py:561` | `"dependents": len(n.dependents)` | `int` |
| `reasons/api.py:628` | `"dependents": len(n.dependents)` | `int` |
| `reasons/api.py:712` | `"dependents": len(n.dependents)` | `int` |
| `reasons/api.py:720` | `"dependents": len(n.dependents)` | `int` |
| `reasons/api.py:5587` | `"dependents": len(net.nodes[nid].dependents)` | `int` |

### Test fixtures confirm `list[str]`

- `tests/test_build_wiki.py:106` → `"dependents": ["deploy-prod"]`
- `tests/test_build_wiki.py:423` → `"dependents": ["node-c"]`
- All other fixture sites (`:94`, `:123`–`:315`) → `"dependents": []`

Every element observed is a string; none is a dict.

### Consumer code constrains the type

- `reasons/cli.py:602` → `', '.join(node['dependents'])` — `.join` **fails on dicts** and requires `list[str]`. This is definitive for that path.
- `reasons/cli.py:868` → `len(node['dependents'])` — requires a sized list, not dicts.
- `reasons/api.py:4245` → `len(detail.get("dependents", []))` — treats `detail["dependents"]` as a list.
- `reasons/build_wiki.py:146,211` and `reasons/propose_update.py:148` → `node.get("dependents", [])` — default `[]` signals list; consumers iterate, not index dict fields.

### Where the key is *not* constructed

- `grep_dependents_in_reasons_storage` and `grep_dependents_in_reasons_lib_storage` return **0 matches** — so no storage/serialization layer emits `"dependents"` (hence no dict-shaped payloads hidden there).

### Important nuance: the key is overloaded

The same key name is used for **two different shapes** depending on the dict:
- Integer count (output/list endpoints, `pg.py:552`, `api.py:561/628/712/720/5587`)
- `list[str]` (detail endpoints, `pg.py:727`, `api.py:975/5042`)

Consumers reflect this split: `reasons/cli.py:390,403,1537` and `reasons/api.py:5627` interpolate `item['dependents']` / `b['dependents']` **directly** (i.e., they expect an `int`, otherwise a list would render oddly), while `reasons/cli.py:868` wraps the same-looking value in `len(...)` (expecting a list). This is a latent inconsistency worth checking but does not change the answer: **neither shape is ever `list[dict]`.**

## What's missing

- The bodies of `reasons/build_wiki.py` (after `:146`/`:211`) and `reasons/propose_update.py` (after `:148`) aren't shown; we infer from the `[]` default that they iterate strings, but the loop body isn't visible.
- The return type of `reasons/pg.py:_find_dependents` (called at `:714`) isn't directly shown; it's inferred to return ID strings from the `sorted(...)` usage.
- No search was run for other key spellings (e.g., `"dependent_ids"`, serialized JSON in `.reasons`/data files), so dict payloads under a renamed key aren't ruled out.

## Topics to Explore

- [file] `reasons/network.py` — Source of truth for the in-memory shape (`node.dependents = set()` at line 34) and the rebuild/verify logic
- [function] `reasons/pg.py:_find_dependents` — Confirms whether the pre-`sorted` values are ID strings (settling `pg.py:727`'s element type)
- [file] `reasons/build_wiki.py` — How the consumer iterates `.get("dependents", [])`; confirm it treats entries as strings
- [file] `reasons/pg.py` — Two conflicting `"dependents"` shapes (int at `:552`, list at `:727`); trace which downstream endpoint receives which
- [general] `dependents-key-shape-consistency` — Whether the int-vs-list overload breaks `len(detail.get("dependents", []))` at `reasons/api.py:4245`

## Beliefs

- `dependents-key-is-never-list-dict` — No `"dependents"` construction anywhere produces `list[dict]`; constructions are `int` or `list[str]`.
- `network-dependents-is-set-str` — `Network.nodes[*].dependents` is stored as a `set` of node-ID strings (`reasons/network.py:34`).
- `api-dependents-list-is-sorted-ids` — When a list is emitted, it is `sorted(...dependents)`, i.e. `list[str]` of IDs (`reasons/api.py:975`, `reasons/api.py:5042`, `reasons/pg.py:727`).
- `api-dependents-int-is-len-dependents` — Multiple API outputs set `"dependents"` to `len(...)`, an integer count (`reasons/api.py:561/628/712/720/5587`).
- `cli-join-requires-string-dependents` — `reasons/cli.py:602` uses `', '.join(node['dependents'])`, requiring `list[str]` elements.
