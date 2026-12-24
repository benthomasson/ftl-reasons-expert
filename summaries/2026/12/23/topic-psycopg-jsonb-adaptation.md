---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Determine exactly how psycopg3 adapts and loads `JSONB` values in this project’s version.

# How psycopg3 Handles JSONB in This Project

## Short answer

**This project contains zero custom JSONB adaptation code.** Two repo-wide searches came back empty:

- A search for `Jsonb|Json\(|register_adapter|register_dumper|register_loader|set_dumper|set_loader` → **0 matches**
- A search for `json\.(dumps|loads)` → **0 matches**

So every JSONB value that moves between PostgreSQL and this codebase does so through **psycopg 3's built-in defaults**, under the constraint `psycopg[binary]>=3.1` declared in `pyproject.toml` (`pg` extra at line 15, `test-pg` at line 16). "How this project adapts JSONB" therefore reduces to "what any psycopg ≥ 3.1 does out of the box," plus the thin wiring in `reasons/pg.py`.

## 1. Which psycopg version is actually in play

`pyproject.toml` declares `pg = ["psycopg[binary]>=3.1"]` — this is a **floor, not a pin**. There's no lockfile in the observations, so the installed version could be any 3.1.x or 3.2.x. Two mitigating facts:

- The default JSONB behavior (wrapper-required dumping, automatic loading, the `set_json_dumps`/`set_json_loads` API) is identical across the 3.1→3.2 line, so the floor is sufficient to reason about defaults.
- The `[binary]` extra selects a wheel with a bundled `libpq`; it does **not** change JSONB adaptation logic. The adaptation code (`psycopg/types/json.py`) is the same pure-Python code regardless of packaging.

The module docstring at `reasons/pg.py:6` ("Requires psycopg v3") matches this floor.

## 2. Dumping: Python → JSONB (nothing in this project does it)

Default psycopg ≥ 3.1 semantics:

1. **Bare `dict`/`list` are *not* adaptable.** Passing one as a query parameter raises `psycopg.ProgrammingError: cannot adapt type 'dict'`. Containers have no implicit JSON mapping.
2. **The sanctioned path is an explicit wrapper**: `psycopg.types.json.Jsonb(obj)` (PostgreSQL OID 3807) or `Json(obj)` (OID 114). The registered dumper serializes the wrapped object with `json.dumps` by default — overridable per-wrap (`Jsonb(obj, dumps=my_dumps)`) or globally (`set_json_dumps`).
3. Under the default `Format.AUTO`, psycopg exchanges data in the **binary wire format** when binary dumpers/loaders exist — for `jsonb`, the binary dumper **prepends the version byte `\x01`** to the serialized JSON bytes.
4. The alternative — registering a dumper so plain dicts dump as jsonb (e.g., `conn.adapters.register_dumper(dict, JsonbDumper)`) — is also unused here.

Since this repo has no wrappers, no registrations, and **no `json.dumps` calls anywhere**, the code cannot be passing Python containers as `jsonb` bind parameters as-is. If jsonb writes exist, they must go through SQL-side casts of text parameters (e.g., `%s::jsonb`), which neither search would have caught — see the gaps section.

## 3. Loading: JSONB → Python (fully automatic, and this is what the project relies on)

Default psycopg ≥ 3.1 semantics:

1. Loaders are registered by PostgreSQL type OID: `jsonb` (3807) → `JsonbLoader`, `json` (114) → `JsonLoader`.
2. `JsonbLoader` **strips the leading version byte** from the binary-format datum, then runs the remaining bytes through `json.loads`.
3. Result: **queries return real Python objects** — dicts, lists, strings, numbers — never strings.

This explains the most striking absence in the observations: the repo never calls `json.loads`, because it never needs to. You can see the resulting shape in `tests/test_pg_dispatch.py`'s `EXPORT_DATA` fixture (`TestExportMarkdownPgPath`, starting ≈line 101–103): `justifications` is a list of dicts like `{"type": "SL", "antecedents": ["premise-a"], ...}` and `metadata` is a dict — exactly what a jsonb column yields via psycopg's default loader. The tests patch `reasons.api.export_network` at line ~135, i.e., *after* `PgApi` has already produced these structures.

Deserialization is `json.loads` by default; `set_json_loads(loads, connection)` can change it — also unused.

Note that `dict_row` (imported at `reasons/pg.py:17`) is orthogonal: it's a **row factory** that controls row *shape* (dict keyed by column name), not value *type*. The `JsonbLoader` does per-value work regardless of row factory.

## 4. Where the wiring lives

- **`reasons/pg.py` is the single psycopg touchpoint** (all 10 matches): the guarded import at lines 16–19 (falling back to `psycopg = None`), `_require_psycopg()` at lines 90–94 (raises with install instructions; invoked at line 105), and `psycopg.connect(conninfo, autocommit=False)` at line 107.
- **`reasons_lib/pg.py`** is a one-line re-export shim, so the same story holds for that import path.
- **`tests/test_pg_dispatch.py` never exercises real adaptation**: every PG test patches `reasons.pg.PgApi` with `MagicMock` (first at line 22). The implicit contract "psycopg's default loader returns Python objects" is completely untested — a bare-dict write attempt or a loader regression would only fail against a live database.

## Summary table

| Direction | Mechanism | Serializer | Project customization |
|---|---|---|---|
| Python → jsonb | `Jsonb` wrapper + binary dumper (must be explicit; bare dicts rejected) | `json.dumps` (+ `\x01` version byte on the wire) | **none** |
| jsonb → Python | `JsonbLoader` auto-registered by OID 3807 | `json.loads` (after stripping version byte) | **none** |

## What the observations can't tell us

1. **The full body of `reasons/pg.py` was not observed** — only the 10 lines containing the string "psycopg". The schema DDL and INSERT/SELECT statements (which would reveal which columns are jsonb and whether writes use `%s::jsonb` casts) are missing.
2. **Line 107 shows the connect call without a `row_factory` argument**, yet `dict_row` is imported at line 17 — where it's actually applied (another connect call? per-cursor?) is invisible to the "psycopg" search pattern.
3. **No lockfile**, so the exact resolved psycopg version (3.1.x vs 3.2.x) is unknown from project metadata alone.

## Topics to Explore

- [file] `reasons/pg.py` — Only the 10 lines matching "psycopg" were observed; the full module reveals the SQL statements, which columns are jsonb, whether writes use `%s::jsonb` casts, and where `dict_row` is applied.
- [general] `psycopg3-default-json-adaptation` — Read psycopg's `psycopg/types/json.py` (in site-packages or upstream) to see the exact machinery this project inherits: `Json`/`Jsonb` wrappers, `JsonbDumper`/`JsonbBinaryDumper`, `JsonbLoader`'s version-byte stripping, and `set_json_dumps`/`set_json_loads`.
- [general] `installed-psycopg-version` — `pyproject.toml` only floors at `>=3.1`; check the lockfile or run `psycopg.__version__` in the active environment to know whether you're on 3.1.x or 3.2.x before relying on newer behavior.
- [file] `tests/test_pg_dispatch.py` — Only the first 200 of 573 lines were observed; the remaining tests (import/sync/lookup paths) show how jsonb-derived dicts flow through the API layer, though `PgApi` itself is always mocked.
- [function] `reasons/api.py:_pg_dispatch` — The seam where `PgApi` return values (including any jsonb-loaded structures) reach CLI/API consumers; worth tracing the type expectations on both sides.

## Beliefs

- `repo-defines-no-custom-jsonb-adaptation` — Repo-wide searches for `Jsonb`, `Json(`, `register_adapter`, `register_dumper`, `register_loader`, `set_dumper`, `set_loader`, `json.dumps`, and `json.loads` all return zero matches, so JSONB handling is entirely psycopg3 defaults.
- `pg-extra-requires-psycopg-gte-3-1` — The `pg` and `test-pg` extras in `pyproject.toml` (lines 15–16) declare `psycopg[binary]>=3.1` with no upper bound or exact pin.
- `jsonb-columns-map-to-python-objects` — With psycopg3's default loaders, any `jsonb` column (OID 3807) is returned from queries as a native Python object via `json.loads` after the binary version byte is stripped, which is why this codebase never calls `json.loads` itself.
- `dumping-bare-dict-requires-jsonb-wrapper` — psycopg3 raises `ProgrammingError: cannot adapt type 'dict'` for bare dict/list parameters; dumping to `jsonb` requires the `psycopg.types.json.Jsonb` wrapper or a registered dumper, neither of which this repo uses.
- `pg-dispatch-tests-mock-pgapi` — Every PG test in `tests/test_pg_dispatch.py` patches `reasons.pg.PgApi` with `MagicMock` (first at line 22), so real JSONB adaptation and loading are never exercised by the test suite.
