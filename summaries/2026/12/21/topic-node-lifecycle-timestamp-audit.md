---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Search lifecycle methods directly for `datetime.now(timezone.utc)`, `datetime.utcnow()`, and `TIMESTAMPTZ` usage.

# Lifecycle Timestamps: `datetime.now(timezone.utc)`, `utcnow()`, and `TIMESTAMPTZ`

## The short version

This codebase is **uniformly timezone-aware**. Every "current time" call goes through `datetime.now(timezone.utc)` (28 sites), the deprecated naive `datetime.utcnow()` appears **zero** times, and `TIMESTAMPTZ` is used exclusively in the PostgreSQL backend's node lifecycle columns. There is one near-canonical serialization idiom, one format outlier, and a backend asymmetry (Postgres `TIMESTAMPTZ` vs. SQLite `TEXT`) that stores the *same* ISO-8601 UTC strings.

## 1. `datetime.now(timezone.utc)` — 28 sites, one dominant idiom

The overwhelming pattern is:

```python
now = datetime.now(timezone.utc).isoformat(timespec="seconds")
# → "2025-06-01T12:34:56+00:00"
```

25 of the 28 sites use exactly this. The distribution:

| File | Sites | Role |
|---|---|---|
| `reasons/api.py` | 15 | HTTP endpoints: `node.updated_at` assignments (1308, 1467, 1601, 1703), create paths (1091, 4967), the review/verify/retract cluster (6070–6674), staleness cutoff (3890), one Z-format export (4685) |
| `reasons/pg.py` | 5 | Postgres backend: `init_db` meta (148), `_add_node_raw` (176), plus three later methods (377, 422, 1524) |
| `reasons/network.py` | 3 | In-memory model timestamps; line 196 explicitly does `node.updated_at = ...` |
| `reasons/storage.py` | 2 | SQLite `_init_schema` meta seed (226) and a later write (358, likely in/near `save()`) |
| `reasons/metadata.py` | 1 | Meta-block construction (47) |
| `reasons/embeddings.py` | 1 | `embedded_at` stamping (369) |
| `tests/test_api.py` | 1 | Mirrors the app idiom (1282) |

**Three deliberate variants** break the idiom:

- **`reasons/pg.py:176`** — `now_ts = datetime.now(timezone.utc)` keeps the *raw aware datetime object* rather than serializing. In `_add_node_raw`, it's the fallback for both the `date` field (`date or now_ts.isoformat(...)`) and for `ts_created`/`ts_updated`. Critically, this method accepts `created_at`/`updated_at` parameters, so callers can **backdate** nodes (e.g., for imports) — the Python clock is only the default.
- **`reasons/api.py:3890`** — `cutoff = datetime.now(timezone.utc) - timedelta(days=not_reviewed_since)` uses the aware datetime for *arithmetic* (a staleness filter), with a function-local `timedelta` import at 3885.
- **`reasons/api.py:4685`** — `strftime("%Y-%m-%dT%H:%M:%SZ")` is the **only site producing a `Z` suffix** instead of `+00:00`. Both are valid ISO-8601 UTC, but the strings are not lexically comparable with each other (`+` = 0x2B sorts before `Z` = 0x5A). If this value ever lands in a column alongside isoformat-produced values, string-based ordering/comparison breaks subtly.

Two quality notes on the idiom itself: `timespec="seconds"` **truncates** (doesn't round) microseconds, so two writes within the same second are indistinguishable; and `api.py:4624` re-imports `datetime, timezone` locally even though the module already imports them at line 18 — a redundant, likely copy-paste artifact.

## 2. `datetime.utcnow()` — zero matches

The deprecated, naive-`datetime` API is absent everywhere. This eliminates the classic bug class where naive and aware datetimes meet in a comparison and raise `TypeError`. The one place to keep an eye on is `reasons/cli.py`, which has **five function-local `from datetime import datetime` imports** (lines 1860, 2690, 2918, 3030, 3116) with no `timezone` import and no `datetime.now(timezone.utc)` matches — their usage is unobserved. (`compact.py`, `report_belief.py`, `report_gated.py`, `check_stale.py` import only `date` — calendar dates, not timestamps, so they're outside this concern.)

## 3. `TIMESTAMPTZ` — Postgres-only, with a shadowed default

All six matches live in `reasons/pg.py`:

- **Schema (lines 33–37):** `rms_nodes` declares five lifecycle columns: `created_at TIMESTAMPTZ DEFAULT now()`, then `updated_at`, `reviewed_at`, `verified_at`, `retracted_at` (nullable, no default).
- **Migration (line 147):** `init_db` ALTERs in the four *non-created_at* columns as `TIMESTAMPTZ` for older databases — note the asymmetry: Postgres assumes `created_at` always existed, while SQLite's `_init_schema` migration loop includes `created_at` in its ALTER list. This fingerprints the schema's evolution history.

Two things worth flagging:

1. **The `DEFAULT now()` is effectively dead.** `_add_node_raw`'s INSERT always supplies an explicit `ts_created` (Python clock), so the DB clock default never fires on that path. Every node timestamp comes from the application server's clock.
2. **Same strings, different storage.** SQLite (`reasons/storage.py`) declares the identical lifecycle columns as `TEXT DEFAULT ''`. Both backends receive the same `"...+00:00"` ISO string from Python — but on *read-back*, psycopg returns an **aware `datetime` object** from `TIMESTAMPTZ` while sqlite3 returns the **raw string**. Any consumer comparing stored timestamps (like the `cutoff` at `api.py:3890`) must normalize both forms.

## 4. The lifecycle column set — and one tooling artifact

The node lifecycle is: `created_at` → `updated_at` → `reviewed_at` → `verified_at` → `retracted_at`. **There is no `deleted_at`** — removal is modeled as retraction (`retracted_at`), with proposals tracked separately via `resolved_at`.

Note that the `find_lifecycle_timestamp_columns` observation (pattern `created_at|updated_at|deleted_at`) returned **0 matches — this is a false negative**. The `pg.py` and `storage.py` reads show `created_at`/`updated_at` throughout both schemas. Trust the file reads, not that grep result.

## What the observations don't establish

- **Enclosing function names** for the `api.py` call sites. The cluster at 6070–6674 almost certainly holds the review/verify/retract endpoints, but which line writes `reviewed_at` vs. `verified_at` vs. `retracted_at` is unconfirmed. Same for `pg.py:377/422/1524` and `storage.py:358`.
- **The read path.** How stored timestamps are parsed/compared on retrieval (especially the `cutoff` comparison near `api.py:3890`) is not in the observations.
- **`cli.py`'s naive-`datetime` usage** — display formatting, parsing, or actual timestamp construction?

---

## Topics to Explore

- [file] `reasons/api.py` — The `datetime.now(timezone.utc)` cluster at lines 6070–6674 likely contains the review/verify/retract endpoints; confirm which lifecycle method writes `reviewed_at` vs. `verified_at` vs. `retracted_at`, and inspect the cutoff comparison near line 3890.
- [function] `reasons/pg.py:_add_node_raw` — The only site keeping a raw aware datetime (`now_ts`, line 176); shows how `created_at`/`updated_at` can be caller-injected for backdated imports and why the column's `DEFAULT now()` never fires.
- [file] `reasons/cli.py` — Five function-local `from datetime import datetime` imports (lines 1860–3116) with no `timezone`; determine whether CLI paths construct naive datetimes or merely parse/format for display.
- [general] `timestamp-read-path-parity` — psycopg returns aware `datetime` objects from TIMESTAMPTZ while sqlite3 returns raw strings; trace how readers normalize both backends' output before comparison or serialization.
- [general] `timestamp-format-consistency` — `api.py:4685` emits `Z`-suffixed timestamps via strftime while 25 other sites emit `+00:00` via isoformat; check whether any column or consumer mixes the two and relies on lexical ordering.

## Beliefs

- `utcnow-absent-everywhere` — The codebase contains zero calls to the deprecated `datetime.utcnow()`; all 28 "current time" sites use the timezone-aware `datetime.now(timezone.utc)`.
- `lifecycle-now-idiom-is-isoformat-seconds` — 25 of 28 call sites serialize timestamps as `datetime.now(timezone.utc).isoformat(timespec="seconds")`, producing `YYYY-MM-DDTHH:MM:SS+00:00` strings truncated to whole seconds.
- `pg-lifecycle-columns-are-timestamptz-sqlite-uses-text` — `rms_nodes` lifecycle columns (`created_at`, `updated_at`, `reviewed_at`, `verified_at`, `retracted_at`) are declared TIMESTAMPTZ in `reasons/pg.py` (lines 33–37) and backfilled as TIMESTAMPTZ by `init_db`'s ALTER migration (line 147), while the SQLite backend stores the same ISO strings in TEXT columns.
- `created-at-default-now-is-shadowed` — `created_at TIMESTAMPTZ DEFAULT now()` in `reasons/pg.py` never takes effect because `_add_node_raw` always supplies an explicit Python-computed `ts_created` in its INSERT column list.
- `nodes-have-no-deleted-at-column` — Neither backend's nodes schema defines a `deleted_at` column; node removal is represented by `retracted_at` (with `resolved_at` on the separate proposals table).
