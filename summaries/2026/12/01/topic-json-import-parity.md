---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-01
---

# Topic: End-to-end compare of SQLite `import_json` vs `PgApi.import_json(data=...)`, tracking whether `--nogoods` is merged on both sides or silently dropped

# End-to-End Compare: `api.import_json` on SQLite vs `PgApi.import_json(data=...)`

## 1. The public entry point (`reasons/api.py:2176`)

```python
def import_json(json_file: str, db_path: str = DEFAULT_DB, ...)
```

The API takes a JSON export file. When PG kwargs are supplied it dispatches to the PG method (line 2194):

```python
return _pg_dispatch(pg_conninfo, domain_id, "import_json", data=data)
```

Notice what is **and is not** in that call: the entire parsed export dict is passed as `data=...`. No `nogoods=` kwarg, no filter flag. Whatever happens to nogoods is therefore determined by the *data dict* and the two backend implementations — not by a caller-supplied toggle. (The same helper is used by `api.import_json` internals at `api.py:2400` and `api.py:2506`.)

## 2. CLI surface (`reasons/cli.py:987`)

```python
def cmd_import_json(args):
    ...
    result = api.import_json(args.json_file, **_backend_kwargs(args))
```

`cmd_import_json` is registered at `cli.py:4137` as `"import-json": cmd_import_json`.

The observation only shows lines 987–989, but the call passes **only** `args.json_file` plus `**_backend_kwargs(args)`. Based on the tests for `_backend_kwargs` (`tests/test_pg_dispatch.py:29–73`), that helper returns one of exactly two dicts:

- `{"db_path": ...}` for SQLite
- `{"pg_conninfo": ..., "domain_id": ...}` for PG

So a hypothetical `--nogoods` flag on the `import-json` subcommand, if it exists in the argparse setup, is **not forwarded** to `api.import_json` — it would be silently dropped before either backend is reached. (Whether such a flag is even registered is not shown: the argparse block around `cli.py:4137` is not in the observation and needs to be read.)

## 3. SQLite path

- `api.import_json(json_file, db_path=...)` opens `reasons.storage.Storage`, deserialises the file, and inserts nodes, justifications, and nogoods from the export.
- The contract is confirmed by `tests/test_import_json.py::test_round_trip_nogoods` (lines 123–140):

```python
api.add_nogood(["a", "b"], db_path=db1)
data = api.export_network(db_path=db1)
...
result = api.import_json(json_file, db_path=db2)
assert result["nogoods_imported"] == 1
```

So on the SQLite side, **nogoods in the export `data["nogoods"]` are always merged** (unconditionally; there is no `nogoods=False` escape hatch visible in the API signature). The result dict exposes the merge count as `nogoods_imported`.

## 4. PG path

The dispatch goes to `reasons/pg.py:2236`:

```python
def import_json(self, data):
```

Two important facts:

1. **Signature**: `PgApi.import_json` takes only `data`. There is no `nogoods=` parameter, so nothing at the API boundary can turn nogoods off/on for the PG side either.
2. **Dispatch contract is verified by** `tests/test_pg_dispatch.py:225–231`:

```python
mock_pg.import_json.return_value = {"nodes_imported": 1, "nogoods_imported": 0}
...
result = import_json(str(json_file), pg_conninfo=..., domain_id=...)
mock_pg.import_json.assert_called_once_with(data=data)
```

The `assert_called_once_with(data=data)` line is the smoking gun: `api.import_json` **does not** inject a `nogoods` kwarg into the PG call. The full export dict — including its `"nogoods"` array — is what reaches `PgApi.import_json`.

The mock's `{"nogoods_imported": 0}` return key implies the PG implementation is *supposed* to report a nogood count, matching the shape of the SQLite result. But because the mock is a `MagicMock`, that key proves the **contract**, not the actual insertion. Whether `PgApi.import_json` actually iterates `data.get("nogoods", [])` and inserts into `rms_nogoods` (schema defined at `pg.py` around the `rms_nogoods` table) requires reading the body of `pg.py:2236`, which is not in the observation.

## 5. What is "merged" vs "silently dropped"

| Path | `--nogoods` CLI flag | `nogoods=` kwarg reachable by backends | Nogoods in `data["nogoods"]` imported? |
|---|---|---|---|
| **CLI → API** | Not extracted from `args` (only `_backend_kwargs`) → dropped at the CLI boundary if it exists | No — neither `api.import_json` call shown nor `_pg_dispatch("import_json", ...)` pass it | n/a |
| **SQLite** | n/a | n/a | **Yes, unconditionally.** Proven by `test_round_trip_nogoods` returning `nogoods_imported: 1`. |
| **PG** | n/a | `PgApi.import_json(self, data)` accepts only `data` | **Implementation-dependent.** Contract suggests yes (`nogoods_imported` key in test mock); actual body of `pg.py:2236` not visible. |

So the "silently dropped" risk is real — but it is **not** at the backend merge level; it is at the **CLI → API** boundary. The two backends both receive the full `data` dict (including `"nogoods"`). If a `--nogoods` flag exists on `import-json`, `cmd_import_json` at `cli.py:989` will not pass it through to `api.import_json`, and `_pg_dispatch(..., "import_json", data=data)` at `api.py:2194` will not pass it to `PgApi.import_json`. In that case both backends behave identically: *they import whatever nogoods are present in the export file*, and the caller's intent to suppress them is lost.

## 6. Contrast with `import_agent` (the other nogoods-aware path)

`reasons/import_agent.py` shows what explicit nogood handling looks like:

- `_normalize_nogoods_markdown` (line 167) and `_normalize_nogoods_json` (line 178) — normalise from markdown/JSON.
- `_import_nogoods(network, prefix, nogoods)` (line 239) — appends `Nogood(...)` records to `network.nogoods`.
- `_import_claims(..., nogoods)` at line 263 and `_import_nogoods(...)` at line 314.

That path has an explicit, testable merge step that `import_json` does **not** have: `import_json` relies on the export data already containing the nogoods array, and (per the observation) neither backend exposes a flag to reject that array.

## 7. Ownership of `reasons/pg.py:2236` and `api.py:2176` bodies — what is missing

To answer "does PG actually import nogoods?" at the code level (not the mock-contract level), the observations must be extended to:

- The full body of `reasons/api.py:2176` `import_json` (both the SQLite branch and the kwargs pass-through).
- The full body of `reasons/pg.py:2236` `PgApi.import_json` — specifically whether it does `for ng in data.get("nogoods", [])` and inserts into `rms_nogoods`.
- The argparse setup for the `import-json` subcommand (around `cli.py:4137`) — to confirm whether a `--nogoods` flag even exists, or whether the premise of the question is about a differently-named option (e.g., on `import_beliefs`).
- The source of `_backend_kwargs` in `reasons/cli.py` (only the tested behaviour is shown, not the implementation) — to confirm it never strips/forwards `nogoods`.

Without those, the strongest code-level claim I can make is: **on the SQLite side, nogoods in the export data are always merged (`test_round_trip_nogoods`), and on the PG side the same `data` dict is forwarded unchanged (`test_pg_dispatch.py:231`), so any caller-supplied `--nogoods` suppression is dropped at `cli.py:989` before it can influence either backend.**

## Topics to Explore

- [function] `reasons/pg.py:PgApi.import_json` — Need the full body of the method at `pg.py:2236` to verify whether `data.get("nogoods", [])` is actually iterated and inserted into `rms_nogoods`, or whether "nogoods_imported": 0 is just a placeholder.
- [file] `reasons/api.py` — Read the full `import_json` body around line 2176 to confirm the SQLite branch inserts nogoods, and to check whether it accepts any `nogoods=` transient kwarg before dispatching to PG.
- [file] `reasons/cli.py` — Read the argparse registration around line 4137 (`"import-json": cmd_import_json`) to confirm whether a `--nogoods` flag is registered at all, and read the full body of `cmd_import_json` around line 987 to see if any extra kwargs are pulled from `args`.
- [file] `tests/test_import_json.py` — `test_round_trip_nogoods` (line 123) is the only test proving SQLite merges nogoods; check for a shimmer PG counterpart in `tests/test_pg_dispatch.py`.
- [general] `import-vs-import-agent-nogood-handling` — Compare `api.import_json` (implicit nogoods from data) against `reasons/import_agent.py` (`_normalize_nogoods_json` / `_import_nogoods` at lines 178 / 239) which is the explicit, testable merge path; this is the pattern a `--nogoods` flag would need to adopt.

## Beliefs

- `api-import-json-passes-data-only-to-pg` — `api.import_json` at `api.py:2194` dispatches to PG via `_pg_dispatch(..., "import_json", data=data)`, passing only the parsed export dict and no `nogoods` kwarg.
- `pgapi-import-json-accepts-data-only` — `PgApi.import_json` at `pg.py:2236` has signature `(self, data)`, so no caller can request nogood suppression/merge through the PG method directly.
- `sqlite-import-json-merges-nogoods-unconditionally` — `tests/test_import_json.py::test_round_trip_nogoods` (lines 123–140) asserts `result["nogoods_imported"] == 1` after importing a JSON export containing one nogood into a fresh SQLite DB.
- `cli-drops-nogoods-before-api` — `cmd_import_json` at `cli.py:989` calls `api.import_json(args.json_file, **_backend_kwargs(args))`; since `_backend_kwargs` returns only `db_path` or `pg_conninfo`/`domain_id` (per `tests/test_pg_dispatch.py:29–73`), any `--nogoods` CLI flag would be silently dropped before reaching either backend.
- `pg-import-json-contract-reports-nogoods-imported` — The test mock at `tests/test_pg_dispatch.py:225` uses `{"nodes_imported": 1, "nogoods_imported": 0}` as the return of `PgApi.import_json`, indicating the intended contract includes a nogood import count even though the implementation body is not in the observation.
