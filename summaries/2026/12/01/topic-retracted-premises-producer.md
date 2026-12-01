---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: Locate the query/builder for the `retracted` variable passed at `reasons/api.py:3721`.

## Finding: The observations do not contain a `retracted` variable

Based on the supplied observations, **there is no `retracted` variable, query, or builder to locate at `reasons/api.py:3721`**. The premise appears to be unsupported by the code shown.

### What the observations actually show

**1. `grep` for `retracted` in `reasons/api.py` returns zero matches.**

- `grep_retracted_in_api` (pattern `retracted`): `total_count: 0`
- `grep_retracted_assignments` (pattern `retracted\s*=`): `total_count: 0`
- `grep_retracted_builder_symbols` (pattern `def ...retracted|class ...retracted`): `total_count: 0`

The token `retracted` does not appear anywhere in the ~6,316-line file — so nothing can be "passed" as a `retracted` argument at line 3721, and there is no builder/query symbol to trace.

**2. Line 3721 does not reference `retracted`.**

The `read_api_around_line_3721` observation returns lines 3660–3779 (120 lines). Counting forward from `start_line: 3660`, line **3721** is the 62nd line of that block:

```python
def list_gated(                     # line ~3699
    ...
    with _with_network(db_path) as net:
        blockers: dict[str, dict] = {}
        for nid, node in sorted(net.nodes.items()):
            if node.truth_value != "OUT":
                continue
            if node.metadata.get("superseded_by"):
                continue
            if visible_to is not None and not _is_visible(node, visible_to):
                continue
            for j in node.justifications:      # <-- line ~3721
                for outlist_id in j.outlist:
                    ...
```

So line 3721 sits inside **`list_gated`**, at the loop `for j in node.justifications:`. It is not a variable assignment, argument, or query — it's an iteration over justification objects to find active gates.

**3. The block's overall context.**

Lines 3660–3779 contain the tail of the wiki builder (`_build_wiki` call), then `list_gated`, `list_nogoods`, and the beginning of `_compute_sync_diff`. None of these functions accept or produce a `retracted` value.

### Most likely explanations for the mismatch

- **Stale line number**: `reasons/api.py` may have changed since the reference to `:3721` was recorded. The file is 6,316 lines, so an edit elsewhere could easily shift content up or down.
- **Wrong file**: The `retracted` argument may be defined/passed in a sibling module (e.g., a CLI, wrapper, or `reasons/<other>.py`), and then surfaced in the caller — but not inside `api.py` itself.
- **Renamed symbol**: Something like `superseded_by`, `resolution`, or the `OUT`/`IN` truth values in `list_gated` may be the current vocabulary for retraction behavior. `list_gated` explicitly skips nodes with `node.metadata.get("superseded_by")` — the only "retraction-like" concept in the block.
- **Argument is passed *to* `api.py` from a caller** rather than built inside it: the builder would then live in whatever module calls into `reasons/api.py`.

### What is missing to answer the question as posed

To locate a `retracted` builder we would need at least one of:

- The grep pattern actually producing a hit (e.g., `retract` without the `ed` suffix, or `is_retracted`, `retract_node`, `retraction`).
- A read of the exact line that currently contains the `retracted=` keyword argument (line numbers have probably drifted).
- The caller file / symbol that invokes the function containing line 3721, so we can trace the argument at the call site rather than the definition site.

## Topics to Explore

- [general] `retract-naming-conventions` — Search for `retract`, `retraction`, `superseded`, `revoked`, `invalid` across `reasons/` to find the current vocabulary; the grep results only cover the literal token `retracted`.
- [function] `reasons/api.py:list_gated` — The actual function enclosing line 3721; its `superseded_by` filter is the closest retraction-like behavior in the observed block.
- [file] `reasons/api.py` — Re-run a line-numbered read of the 3700–3740 range against the current HEAD to confirm whether line 3721 has shifted.
- [general] `callers-of-line-3721-function` — Find call sites of `list_gated` (or whichever function now contains the argument) to trace where a `retracted=` kwarg could originate.
- [diff] `api.py-3721-history` — Use `git log -L 3721,3721:reasons/api.py` to see whether a `retracted` parameter ever existed at that line and was later renamed or removed.

## Beliefs

- `retracted-absent-from-api` — `reasons/api.py` contains zero matches for the token `retracted` across its 6,316 lines.
- `api-3721-is-justification-loop` — Line 3721 resolves to `for j in node.justifications:` inside the `list_gated` function.
- `list-gated-uses-superseded-by` — `list_gated` skips nodes whose `metadata` contains a `superseded_by` key, which is the only retraction-adjacent filter in the observed block.
- `list-gated-dispatches-to-pg` — When `pg_conninfo` is truthy, `list_gated` short-circuits to `_pg_dispatch(pg_conninfo, domain_id, "list_gated", ...)` before touching the local network.
- `api-block-contains-no-retracted-assignment` — No `retracted = ...` assignment appears among lines 3660–3779.
