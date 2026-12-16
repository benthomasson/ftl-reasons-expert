---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: Run `sqlite3.sqlite_version`, `pragma compile_options`, and `getlimit(SQLITE_LIMIT_VARIABLE_NUMBER)` inside the actual target image.

# Running SQLite diagnostics in the actual target image

## What the observations show — and why they're insufficient

The request assumes there is an "actual target image" containing a SQLite binary whose version, compile-time features, and runtime limits you can inspect. **No such image exists in this repository.** The evidence:

- **No Dockerfile, no `container:`, no `docker build`.** The `target_image_references` scan only hit `.github/workflows/tests.yml:32`, which is `image: postgres:16` — a *service container* for the Postgres-backed test matrix, not a SQLite target.
- **No `reasons.db` build or packaging step.** `reasons.db` sits at the repo root as a fixture, and `reasons/storage.py:8` does `import sqlite3` from the Python standard library. SQLite is not vendored, installed, or pinned anywhere.
- **No dependency** on `pysqlite3`, `apsw`, or any SQLite binding in `pyproject.toml` (lines 1–35). The runtime interpreter's linked libsqlite3 is whatever shipped with the base Python image, which is *not specified in the repo*.
- **No diagnostic code.** `sqlite_diagnostic_references.matches` is empty — `sqlite_version`, `compile_options`, and `SQLITE_LIMIT_VARIABLE_NUMBER` appear nowhere in the source.

Consequence: the value of `sqlite3.sqlite_version`, the compile options you'd see, and the runtime variable limit are **properties of the Python interpreter used to run `reasons`, not properties of this codebase**. You cannot answer the question by reading the repo; you must run the probe inside the image that actually executes `reasons` (the CI runner's Python, or the deploy image you have not yet defined).

## What each of the three calls actually means

These are **Python `sqlite3` module calls**, not `sqlite3` CLI calls. That distinction matters because `pragma compile_options` is normally a CLI/socket command, and only reachable from Python via a connection's `execute()`.

### 1. `sqlite3.sqlite_version`
A module-level string attribute (e.g., `"3.45.1"`) that reports the version of the SQLite library linked into the running Python. In this repo it is determined entirely by the interpreter — nothing in `reasons/storage.py:8` or `Storage.__init__` (lines 126–141) touches it.

```python
>>> import sqlite3
>>> sqlite3.sqlite_version
'3.45.1'          # example; depends on the interpreter's build
>>> sqlite3.version          # the *wrapper* version, NOT SQLite — commonly misread
'2.6.0'
```

### 2. `pragma compile_options`
This is a SQL command, so it must go through a connection. `Storage.__init__` already opens one at `reasons/storage.py:133`:

```python
self.conn = sqlite3.connect(str(self.db_path))
```

So the cheapest probe reuses that connection or opens a throwaway one:

```python
>>> conn = sqlite3.connect(":memory:")
>>> conn.execute("pragma compile_options").fetchall()
[('ATOMIC_INTRINSICS=1',),
 ('COMPILER=gcc-12.2.0',),
 ('ENABLE_COLUMN_METADATA',),
 ('ENABLE_FTS5',),            # required because storage.py uses FTS5 (line 23)
 ('MAX_VARIABLE_NUMBER=32766',),
 ('THREADSAFE=1',),
 ...]
```

Note that `MAX_VARIABLE_NUMBER` here is a **compile-time default**; the live limit is what `getlimit()` returns (below) and can be lowered per-connection. FTS5 support is load-bearing for this repo: `FTS_CREATE` at `reasons/storage.py:23` assumes `ENABLE_FTS5`.

### 3. `Connection.getlimit(sqlite3.SQLITE_LIMIT_VARIABLE_NUMBER)`
This is the *runtime* limit on the number of bound parameters in a single statement. It is what actually governs whether a batched `INSERT ... VALUES (?,?,...), (?,?,...)` in `Storage.save()` (`reasons/storage.py:218+`) can exceed the historical 999 limit.

```python
>>> conn.getlimit(sqlite3.SQLITE_LIMIT_VARIABLE_NUMBER)
32766
```

Two pitfalls worth flagging to a colleague:

- On **SQLite ≥ 3.32**, the default is 32766; on older builds it is 999. This is exactly the kind of thing a "target image" probe is meant to catch.
- `getlimit()` requires the connection object, not the module. There is no `sqlite3.getlimit(...)`.

## The correct probe for this repo

Since no target image is defined, the honest answer is: *run the probe against whichever interpreter executes `reasons`*, and add the missing image definition first if you need reproducibility. A minimal, self-contained snippet that can be pasted into `reasons`' environment or a CI step:

```python
import sqlite3
print("sqlite_version:", sqlite3.sqlite_version)
conn = sqlite3.connect(":memory:")
opts = dict(conn.execute("pragma compile_options").fetchall())
for k in ("MAX_VARIABLE_NUMBER", "ENABLE_FTS5", "THREADSAFE"):
    print(k, "=", opts.get(k))
print("runtime variable limit:", conn.getlimit(sqlite3.SQLITE_LIMIT_VARIABLE_NUMBER))
```

Equivalently, without any Python imports beyond stdlib, from a shell:

```bash
python - <<'PY'
import sqlite3
c = sqlite3.connect(":memory:")
print(sqlite3.sqlite_version,
      c.getlimit(sqlite3.SQLITE_LIMIT_VARIABLE_NUMBER))
for (o,) in c.execute("pragma compile_options"):
    print(o)
PY
```

**What is still missing to answer the user's question fully:**

1. A Dockerfile / devcontainer / `container:` block that names the actual image `reasons` ships in — none exists in the inventory. Confirm whether the "target" is the CI runner's Python, a developer's local interpreter, or a deploy image that lives outside this repo.
2. The Python version pinned there (`pyproject.toml` says `requires-python = ">=3.10"` but does not pin, so the SQLite major/minor is unpinned too).
3. Whether the CI workflow at `.github/workflows/tests.yml` uses the same interpreter for the Postgres tests as for whatever SQLite path is exercised — the only `image:` line (32) is Postgres-specific.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — Confirms that the only image in the repo is `postgres:16` and shows which Python is actually used for the SQLite-backed tests.
- [function] `reasons/storage.py:Storage.__init__` — Opens the `sqlite3` connection and applies the initial pragmas; the natural place a version/limit probe would live if you wanted it logged at startup.
- [file] `reasons/storage.py` — Uses `FTS5` at line 23, which makes `pragma compile_options` returning `ENABLE_FTS5` a hard requirement for this codebase to run at all.
- [general] `target-image-definition` — The repo has no Dockerfile or container pin; deciding what "the target image" is must happen before these SQLite diagnostics become meaningful.
- [general] `variable-limit-999-vs-32766` — The 3.32 boundary changes whether batched inserts in `Storage.save()` are safe; worth checking against whatever SQLite ends up in the image.

## Beliefs

- `sqlite3-is-stdlib-only` — `reasons/storage.py:8` imports the standard-library `sqlite3`; no third-party SQLite wheel is declared in `pyproject.toml`.
- `sqlite-version-is-implicit` — The SQLite version used at runtime is determined solely by the hosting Python interpreter, not by any pin in this repository.
- `target-image-is-undefined` — The only `image:` reference in the repo is `postgres:16` at `.github/workflows/tests.yml:32`; no SQLite target image exists.
- `fts5-is-required-by-storage` — `FTS_CREATE` at `reasons/storage.py:23` requires `ENABLE_FTS5` in the interpreter's `pragma compile_options`, or `Storage._init_schema` fails.
- `getlimit-requires-connection` — `sqlite3.SQLITE_LIMIT_VARIABLE_NUMBER` is only readable through `Connection.getlimit`; there is no module-level accessor.
