---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-18
---

# Topic: Search the API, CLI, and tests for how `sqlite3.IntegrityError` from duplicate IDs is surfaced or handled.

# How `sqlite3.IntegrityError` (duplicate IDs) is surfaced or handled

## TL;DR

**`sqlite3.IntegrityError` is never referenced, caught, or asserted on anywhere in the searched files.** The duplicate‑ID path is expected to surface as a `ValueError` from the API and is handled at the CLI boundary by `cmd_add` in `reasons/cli.py`. Whether SQLite's own `IntegrityError` ever fires (e.g. at `Storage.save` time) cannot be determined from these observations, because `Network.add_node` and `Storage.save` were not returned.

## What the searches actually show

1. **`IntegrityError` — 0 matches across all `.py` files** (`find_integrity_error_all_py`). So no `except sqlite3.IntegrityError:`, no `pytest.raises(sqlite3.IntegrityError)`, no string reference to it. The API, CLI, and tests do not treat it as a first‑class case.

2. **`UNIQUE constraint failed | duplicate ID | … | duplicate` — 0 matches** (`find_unique_or_duplicate_errors_all_py`). Combined with #1, this suggests the code never lets a SQL `UNIQUE` violation propagate far enough to name it — it is either pre‑empted in Python or translated somewhere not visible here.

   > ⚠️ **This second search result is unreliable.** The pattern includes `already exists`, and the returned excerpt of `reasons/api.py` visibly contains `raise FileExistsError(f"Database already exists: {db_path}")` in `init_db` (~line 190). That string should have matched. Treat the "0 matches" figure as evidence that the search itself missed files/lines, not as proof of absence.

## The duplicate‑ID contract, as pinned down by tests

### API level — expected error is `ValueError`, not `IntegrityError`

`tests/test_api.py::TestAddNode::test_add_duplicate_raises` (~line 40):

```python
def test_add_duplicate_raises(self, db_path):
    api.add_node("a", "Premise A", db_path=db_path)
    with pytest.raises(ValueError):
        api.add_node("a", "Duplicate", db_path=db_path)
```

So the **public API contract is `ValueError`** for a duplicate `node_id`. Nothing in the test suite asserts `sqlite3.IntegrityError`, which is a strong hint that duplicates are caught in‑memory (in `Network.add_node`) before any storage write, or are wrapped/translated by `Storage.save`.

### CLI level — `cmd_add` catches `ValueError` → prints `Error: …` → exit 1

`reasons/cli.py::cmd_add` (~line 30):

```python
def cmd_add(args):
    ...
    try:
        result = api.add_node(...)
        print(f"Added {result['node_id']} [{result['truth_value']}] ({result['type']})")
        _warn_multi_premise(...)
    except ValueError as e:
        print(f"Error: {e}", file=sys.stderr)
        sys.exit(1)
```

Notably **only `ValueError` is caught** — if `sqlite3.IntegrityError` ever escaped the API, `cmd_add` would not convert it into the friendly `Error: …` message; it would crash with a traceback. So the CLI handler *assumes* the API translates/avoids `IntegrityError` entirely.

Corroborating test — `tests/test_cli.py::TestAdd::test_add_duplicate_fails` (~line 60):

```python
def test_add_duplicate_fails(self, db_path):
    run_cli("init", db_path=db_path)
    run_cli("add", "a", "A", db_path=db_path)
    out, err, code = run_cli("add", "a", "A again", db_path=db_path)
    assert code == 1
    assert "Error" in err
```

This encodes the observed behavior: exit code `1`, string `"Error"` on stderr, no traceback assertion.

## The runtime path (from `reasons/api.py`)

`api.add_node` runs inside the `_with_network(db_path, write=True)` context manager (~line 103):

```python
with _with_network(db_path, write=True) as net:
    ...
    node = net.add_node(                     # duplicate raises here
        id=node_id, text=text, justifications=justifications or None, ...
    )
    ...
return result
```

Two invariants in `_with_network.__exit__` matter for how errors surface:

- It only calls `self.store.save(self.network)` when `exc_type is None`. **A duplicate that raises inside `net.add_node` never reaches the SQLite write**, so no partial row is committed and no `IntegrityError` can be produced by that call.
- It returns `False`, so it **does not suppress** the exception — whatever `net.add_node` raises bubbles straight out of `api.add_node` to the caller.

That is consistent with a design where duplicate detection lives in the in‑memory `Network` (raising `ValueError`), not in the SQLite schema. It also explains why no `IntegrityError` token exists in the API layer.

## What is *missing* to fully answer the question

The observations stop short of the code that would settle the remaining questions:

- **`reasons/network.py`** — `Network.add_node`. This is almost certainly where `ValueError` for duplicates is (or should be) raised. Not in the observations.
- **`reasons/storage.py`** — `Storage.save` / `Storage.load` / `PROPOSALS_SCHEMA`. This is where a `UNIQUE`/`PRIMARY KEY` constraint could raise `sqlite3.IntegrityError` if a duplicate slipped past the in‑memory check (e.g. concurrent writers, or a re‑load of a stale cache via `_network_cache`). Not in the observations.
- **Rest of `reasons/api.py` and `reasons/cli.py`** (only the first 500 lines were returned). The `except (KeyError, ValueError)` patterns in later commands (`cmd_add_justification`, `cmd_remove_justification`, `cmd_retract`, `cmd_mark_duplicate`, etc.) are visible but do not mention `sqlite3`.
- **The re‑run of the two `find_*` searches**, since `"already exists"` visibly exists but returned 0 matches — the search itself needs to be corrected before its "0 `IntegrityError`" result can be trusted as complete.

## Summary of the actual error‑handling chain

| Layer | What happens for a duplicate `node_id` | Evidence |
|---|---|---|
| `Storage`/`Network` | Unknown; presumably raises `ValueError` (not `IntegrityError`) | `tests/test_api.py::test_add_duplicate_raises` |
| `api.add_node` | Passes exception through unchanged; `_with_network` does not save on exception, does not suppress | `reasons/api.py::_with_network.__exit__` |
| `cli.cmd_add` | `except ValueError as e: print(f"Error: {e}", file=sys.stderr); sys.exit(1)` | `reasons/cli.py::cmd_add` |
| CLI test | Asserts exit code 1 and `"Error"` in stderr | `tests/test_cli.py::test_add_duplicate_fails` |
| API test | Asserts `pytest.raises(ValueError)` | `tests/test_api.py::test_add_duplicate_raises` |

**Bottom line:** the duplicate‑ID error is deliberately surfaced as a `ValueError` (so the CLI can print a clean message and exit 1), while `sqlite3.IntegrityError` is completely absent from the API/CLI/tests and is expected never to escape. Whether that expectation holds under concurrent writes (the `_network_cache` in `reasons/api.py` caches by `mtime` and could serve stale `Network` objects to read calls) is not verifiable from these observations.

## Topics to Explore

- [function] `reasons/network.py:Network.add_node` — This is where the `ValueError` for duplicate IDs is presumably raised; confirm it happens before any SQLite write.
- [function] `reasons/storage.py:Storage.save` — Check whether the schema enforces `PRIMARY KEY`/`UNIQUE` on `nodes.id` and whether `save` uses `INSERT OR REPLACE` / transactions that could raise `IntegrityError`.
- [file] `reasons/storage.py` — Contains `PROPOSALS_SCHEMA` (imported in `reasons/api.py`) and would show whether SQLite‑level constraints exist at all.
- [general] `network-cache-staleness` — `_network_cache` keyed on `(db_path, mtime)` in `reasons/api.py`; a race between two write processes could let a duplicate reach `Storage.save` and trigger the un‑handled `IntegrityError`.
- [file] `tests/test_api.py` — Search the remaining ~1,940 unread lines for any `pytest.raises(sqlite3.IntegrityError)` or transaction‑rollback tests that the first 500 lines didn't show.

## Beliefs

- `no-integrity-error-handling` — No `.py` file searched contains the token `IntegrityError`, so `sqlite3.IntegrityError` is neither caught nor asserted anywhere in the API, CLI, or tests covered by the observations.
- `duplicate-id-surfaces-as-valueerror` — A duplicate `node_id` through `api.add_node` is expected to raise `ValueError`, not `sqlite3.IntegrityError`, per `tests/test_api.py::test_add_duplicate_raises`.
- `cli-add-requires-valueerror` — `reasons/cli.py::cmd_add` only converts `ValueError` into the user‑facing `Error: …` message and exit code 1; any other exception (e.g. an escaping `IntegrityError`) would produce a traceback.
- `with-network-prevents-partial-save` — `_with_network.__exit__` in `reasons/api.py` skips `Storage.save` whenever an exception is in flight and returns `False`, so a duplicate raised inside `net.add_node` never results in a partial SQLite write.
- `network-add-node-is-a-black-box` — The actual duplicate check (`ValueError` origin) lives in `Network.add_node`, which was not included in the observations, so the mechanism of detection (in‑memory vs. SQLite) cannot be confirmed.
