---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Why `load` skips `next_nogood_id` and how the network avoids ID collisions afterwards.

## Why `load` skips `next_nogood_id`

`Storage.load` starts by constructing a fresh `Network()` at `reasons/storage.py:349`. While loading persisted metadata, it explicitly excludes `next_nogood_id`:

```python
if key == "next_nogood_id":
    ...
```

at `reasons/storage.py:452`.

This is a filter on the `network_meta` table, not on actual nogood rows. `next_nogood_id` is legacy counter metadata from an older sequential-ID scheme. The current `Network` does not use it for ID allocation: the only `next_nogood_id` references in the search are `reasons/storage.py:452` and `reasons/pg.py:1431`, where the PG path also excludes it with `if key != "next_nogood_id":`. No `Network` method references it.

Skipping it on load matters because `Storage.save` clears and rewrites `network_meta` from `network.meta`. If `load` restored `next_nogood_id`, it would become part of `network.meta` and would be written back on the next save, resurrecting stale counter state. By skipping it, `load` treats it as obsolete and lets a subsequent save clean it out.

## How ID collisions are avoided afterwards

After loading, the network does not allocate nogood IDs from `next_nogood_id`. Instead, per the tests in `tests/test_nogood_id.py`, nogood IDs are content-derived from the sorted contradicting node IDs:

- `tests/test_nogood_id.py:2-4` documents the scheme: `add_nogood(["b", "a"]) -> "nogood-a-b"`, with duplicates getting a numeric suffix such as `"nogood-a-b-2"`.
- `tests/test_nogood_id.py:25-30` asserts that `["b", "a"]` becomes `nogood-a-b`, so ordering does not matter.
- `tests/test_nogood_id.py:32-41` asserts that different node sets produce different IDs, e.g. `nogood-a-b` versus `nogood-c-d`.
- `tests/test_nogood_id.py:43-50` asserts that adding the same node set twice produces `nogood-a-b` and then `nogood-a-b-2`.
- `tests/test_nogood_id.py:63-76` asserts that content-based IDs survive `save`/`load`.
- `tests/test_nogood_id.py:81-98` and `tests/test_nogood_id.py:103-124` show that imported legacy IDs such as `nogood-005` and `nogood-010` are preserved, while a later `add_nogood(["a", "b"])` still produces `nogood-a-b`.

So the collision strategy is: derive a deterministic base ID from the sorted node IDs, then disambiguate duplicate base IDs with a numeric suffix. Because the old counter is not consulted, loading a database without `next_nogood_id` does not break new ID generation. Legacy sequential IDs are simply different strings and can coexist with new content-derived IDs.

Caveat: the provided observations do not include the full `Storage.load` body after line 349 nor the implementation of `Network.add_nogood`. The exact suffix scan for pre-existing suffixed IDs is therefore not visible. The behavior above is established by the guard at `reasons/storage.py:452` and the tests in `tests/test_nogood_id.py`.

## Topics to Explore

- [function] `reasons/network.py:add_nogood` — Implements content-based ID generation and duplicate suffixing; inspect the exact suffix scan.
- [file] `reasons/storage.py` — Read the full `Storage.load` body around line 452 to confirm the skip branch and metadata loading behavior.
- [file] `reasons/pg.py` — Inspect line 1431 to see the other place that filters `next_nogood_id`.
- [general] `legacy-nogood-id-migration` — Trace how old sequential IDs like `nogood-005` and `nogood-010` are imported and coexist with new content-derived IDs.
- [file] `tests/test_nogood_id.py` — Contract tests for sorting, duplicate suffixes, persistence, and legacy import behavior.

## Beliefs

- `storage-load-ignores-next-nogood-id` — `Storage.load` excludes `next_nogood_id` while loading `network_meta`, as shown by the guard at `reasons/storage.py:452`.
- `network-code-does-not-reference-next-nogood-id` — The only `next_nogood_id` references are in `reasons/storage.py:452` and `reasons/pg.py:1431`; no `Network` method uses it.
- `nogood-ids-are-derived-from-sorted-node-ids` — Tests assert `add_nogood(["b", "a"])` produces `nogood-a-b` and `["z", "x", "y"]` produces `nogood-x-y-z` (`tests/test_nogood_id.py:25-30`, `52-58`).
- `duplicate-nogood-set-produces-suffix-id` — Adding `["a", "b"]` twice produces `nogood-a-b` then `nogood-a-b-2` (`tests/test_nogood_id.py:43-50`).
- `legacy-sequential-nogood-ids-coexist-with-content-ids` — Imported `nogood-005`/`nogood-010` do not prevent a later `add_nogood(["a", "b"])` from returning `nogood-a-b` (`tests/test_nogood_id.py:81-98`, `103-124`).
