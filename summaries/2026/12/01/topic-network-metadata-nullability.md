---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Whether `node.metadata` can ever be `None` given `pin_sources`'s unguarded `.get`; determines whether the AttributeError path is reachable.

## Explanation

`pin_sources` at `reasons/check_stale.py:311` assumes `node.metadata` is a dict. The relevant unguarded accesses are:

- `node.metadata.get("pinned_sha")` at `reasons/check_stale.py:336`
- `node.metadata.get("pinned_sha")` again at `reasons/check_stale.py:348`
- subsequent writes such as `node.metadata["pinned_sha"] = sha` at `:349-350`

If `node.metadata is None`, the first evaluated `.get(...)` raises `AttributeError: 'NoneType' object has no attribute 'get'`. `force=True` does not save this path: line 336 may be short-circuited by `not force`, but execution still reaches the unguarded access at line 348.

Can `node.metadata` ever be `None`? The observations do not include the body of the `Node` class at `reasons/__init__.py:27`, nor `Network.add_node`, so an absolute invariant is not proven. The observed `pin_sources` tests construct nodes through `Network.add_node(...)`, e.g. `tests/test_pin_sources.py:123`, and would only be safe if `add_node` always initializes `metadata` to a dict.

However, the same module repeatedly treats `metadata` as possibly absent/falsy:

- `reasons/check_stale.py:92`, `:105`, `:107`, `:185`, `:339`, `:398`, `:457` guard with `if node.metadata else None`
- `pin_lines` explicitly repairs falsy metadata at `reasons/check_stale.py:451-452` with `if not node.metadata: node.metadata = {}`
- `reasons/pg.py:169` accepts a `metadata=None` parameter, though `reasons/pg.py:219` may normalize it

So the safest conclusion: `pin_sources` has no local guarantee that `node.metadata` is non-`None`. If any `Node` with `metadata=None` reaches `pin_sources`, the `AttributeError` path is reachable. Whether that happens in normal CLI/API flow depends on `Node.__init__`, `Network.add_node`, and DB/API deserialization paths not fully shown in the observations. The missing facts are the `Node.metadata` default and whether every load path normalizes `None` to `{}`.

## Topics to Explore

- [file] `reasons/__init__.py` — Inspect the `Node` class at line 27 to see the actual `metadata` default and typing.
- [function] `reasons/network.py:Network.add_node` — Determine whether `add_node` always initializes `metadata` to a dict for nodes used by the tests.
- [file] `reasons/pg.py` — Trace the `metadata=None` parameter at line 169 and whether line 219 or other load paths normalize it before constructing `Node`.
- [function] `reasons/check_stale.py:pin_lines` — Compare its explicit metadata initialization at lines 451-452 with `pin_sources`'s missing guard.
- [function] `reasons/api.py:pin_sources` — Check the API wrapper at line 2856 and callers such as `reasons/cli.py:1209` to identify all node population paths that can reach this code.

## Beliefs

- `pin-sources-assumes-metadata-is-dict` — `pin_sources` calls `node.metadata.get(...)` at `reasons/check_stale.py:336` and `:348` and writes into `node.metadata` at `:349-350` without checking for `None`.
- `metadata-none-causes-attributeerror-in-pin-sources` — If `node.metadata` is `None`, the unguarded `.get` in `pin_sources` raises `AttributeError` before pinning completes.
- `pin-lines-repairs-missing-metadata` — `pin_lines` explicitly sets `node.metadata = {}` when `node.metadata` is falsy at `reasons/check_stale.py:451-452`.
- `pg-helper-accepts-none-metadata` — `reasons/pg.py:169` has a `metadata=None` parameter, so at least one persistence helper accepts `None` at its boundary.
- `pin-sources-tests-use-network-add-node` — The observed `TestPinSources` tests create nodes via `Network.add_node(...)`, so passing tests do not prove direct or deserialized `Node(metadata=None)` is safe.
