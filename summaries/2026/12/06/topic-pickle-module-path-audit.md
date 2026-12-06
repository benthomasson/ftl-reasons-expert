---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Plan for scanning `.pkl`/joblib/shelve files with a restricted `Unpickler.find_class` logger before any real load.

## Plan: scanning `.pkl`/joblib/shelve files with a restricted `Unpickler.find_class` logger before real load

### What the observations show

- The codebase currently has **no unpickling code to hook into**: `locate_unpickling_code` searched for `Unpickler|find_class|pickle\.|joblib|shelve` and returned `total_count: 0`.
- Persistence is currently SQLite-only. `reasons/storage.py` defines `Storage` around line 128, with `Storage.__init__` around line 131, `Storage.save` around line 221, and `Storage.load` around line 364. These use `sqlite3.connect`, `executescript`, and SQL, not pickle.
- `reasons_lib/storage.py` is only a 3-line compatibility shim re-exporting `reasons.storage`.
- `pyproject.toml:12` has `dependencies = []`, and `joblib` is not an explicit optional dependency. It may only arrive transitively through optional groups such as `cluster` (`pyproject.toml:18`).
- Existing tests cover SQLite round-trips (`tests/test_storage.py`, 154 lines) and markdown round-trips (`tests/test_roundtrip.py`, 277 lines), not pickle/joblib/shelve scanning.

So this is a **new capability design**, not a modification to an existing load path.

### Proposed design

Add a new module, for example `reasons/unpickle_scan.py`, with an API like:

```python
scan_path(path, *, allowlist=SAFE_SCAN_ALLOWLIST) -> UnpickleScanReport
scan_pickle_bytes(data, *, allowlist) -> UnpickleScanReport
scan_joblib_file(path, *, allowlist) -> UnpickleScanReport
scan_shelve_file(path, *, allowlist) -> UnpickleScanReport
```

The report should contain:

```python
@dataclass
class UnpickleScanReport:
    path: str
    kind: str              # "pickle" | "joblib" | "shelve"
    ok: bool
    globals_seen: list[str]
    blocked_globals: list[str]
    error: str | None
```

### 1. Restricted `Unpickler.find_class` logger

The core scanner should subclass `pickle.Unpickler` and override `find_class`:

```python
class LoggingUnpickler(pickle.Unpickler):
    def __init__(self, file_obj, allowlist, report):
        super().__init__(file_obj)
        self.allowlist = allowlist
        self.report = report

    def find_class(self, module, name):
        qualified = f"{module}.{name}"
        self.report.globals_seen.append(qualified)

        if not is_allowed(module, name, self.allowlist):
            self.report.blocked_globals.append(qualified)
            raise pickle.UnpicklingError(f"blocked global: {qualified}")

        return super().find_class(module, name)
```

Key rules:

- **Default deny**: do not call `super().find_class()` until the module/name is explicitly allowlisted.
- The allowlist should contain inert data types only, e.g. `builtins.int`, `builtins.str`, `builtins.dict`, `datetime.datetime`, `decimal.Decimal`, `uuid.UUID`, etc.
- Never allowlist dangerous callables such as `builtins.eval`, `builtins.exec`, `builtins.open`, `os.system`, `subprocess.*`, etc.
- Treat the scan as validation: if `blocked_globals` is non-empty, do not perform the real load.
- For the real load, reuse the same restricted unpickler/allowlist rather than falling back to plain `pickle.load`. This avoids TOCTOU issues where the file changes between scan and load.

For large or hostile files, run the scan in a subprocess with memory and time limits. `find_class` blocks arbitrary global lookup, but pickle can still allocate large structures before hitting a blocked global.

### 2. Plain `.pkl` files

For a pickle file:

```python
data = path.read_bytes()
report = UnpickleScanReport(...)
try:
    LoggingUnpickler(io.BytesIO(data), allowlist, report).load()
except Exception as exc:
    report.error = str(exc)
```

If the goal is exhaustive global inventory rather than just pass/fail, add a second static pass using `pickletools.genops(data)`. That enumerates `GLOBAL`, `STACK_GLOBAL`, `REDUCE`, etc. without executing the pickle. The restricted `Unpickler` remains the enforcement gate.

### 3. Joblib files

Joblib files are pickle streams with joblib-specific wrappers, often for NumPy arrays. Plan:

- Lazy-import joblib; it is not a required dependency in `pyproject.toml`.
- If installed, subclass the installed joblib unpickler:

```python
try:
    from joblib.numpy_pickle import NumpyUnpickler
except ImportError:
    NumpyUnpickler = None
```

Then override `find_class` the same way and feed the file handle through joblib’s unpickler. Verify the constructor signature against the installed joblib version.

- If joblib is not installed, fall back to the plain restricted `pickle.Unpickler` on the joblib file. It will likely hit a joblib wrapper class and block/report it. That is acceptable for a gate, but not for complete inventory.

Do **not** call `joblib.load()` during scanning.

### 4. Shelve files

`shelve` is a dbm-backed mapping whose values are pickled. Opening a shelf does not unpickle values until `shelf[key]` is accessed.

Plan:

```python
with shelve.open(path, flag="r") as shelf:
    raw_map = getattr(shelf, "dict", None)
    if raw_map is None:
        raise RuntimeError("shelve backend does not expose raw values")
    for key in raw_map.keys():
        raw_value = raw_map[key]
        scan_pickle_bytes(raw_value, allowlist=allowlist)
```

Important:

- Do **not** do `shelf[key]`, because that unpickles the value.
- Access the underlying dbm mapping via `Shelf.dict` (semi-private, so guard it).
- Handle backend differences for `dbm.gnu`, `dbm.ndbm`, and `dbm.dumb`.

### 5. Dispatch and integration

Add a dispatcher:

```python
def scan_path(path, allowlist=SAFE_SCAN_ALLOWLIST):
    suffix = path.suffix.lower()
    if suffix in {".pkl", ".pickle"}:
        return scan_pickle_file(path, allowlist)
    if suffix in {".joblib", ".jl"}:
        return scan_joblib_file(path, allowlist)
    # shelve paths may have no suffix or .db/.dat/.dir/.bak
    return scan_shelve_file(path, allowlist)
```

Integrate it as a gate whenever future code wants to load binary state:

```python
report = scan_path(path)
if not report.ok:
    raise UnsafePickleError(report)

# same bytes/restricted unpickler used here
real_load_with_restricted_unpickler(path, allowlist)
```

Current `Storage.save`/`Storage.load` are SQLite-only, so they do not need this gate today. This scanner would be for any future import/export or cache-loading path that uses pickle, joblib, or shelve.

### 6. Tests

Add `tests/test_unpickle_scan.py`:

- benign pickle `{"x": 1}` scans OK.
- pickle containing a blocked global such as `os.system` is reported and blocked.
- joblib array test, skipped if joblib is unavailable.
- shelve round-trip: write a value with `shelve`, then scan raw dbm values without calling `shelf[key]`.
- CLI/integration test: blocked report exits non-zero and does not call the real loader.

Mirror the existing test style in `tests/test_storage.py:TestRoundTrip` and `tests/test_roundtrip.py`.

### What is missing from the observations

- There are no actual `.pkl`, joblib, or shelve files to inspect.
- There is no existing unpickling load path to patch: the search returned zero matches.
- There is no project-specific allowlist policy yet.
- `joblib` is not an explicit dependency, so the joblib scanner must be optional and lazy-imported.

## Topics to Explore

- [file] `reasons/storage.py` — Current persistence layer is SQLite-only; understand `Storage.save` and `Storage.load` before adding a separate binary scanner.
- [file] `pyproject.toml` — Dependency groups determine whether joblib is available and how the joblib scanner should lazy-import optional packages.
- [general] `pickletools-static-scan` — Explore `pickletools.genops` for exhaustive global enumeration without executing the pickle.
- [general] `shelve-dbm-raw-values` — Investigate `Shelf.dict` and dbm backend behavior for extracting raw value bytes without unpickling.
- [function] `tests/test_storage.py:TestRoundTrip` — Existing round-trip tests show the project’s testing style for persistence behavior.

## Beliefs

- `no-existing-unpickling-code` — The repository has zero matches for `Unpickler|find_class|pickle\.|joblib|shelve`, so there is no current pickle load path to hook.
- `storage-is-sqlite-only` — `reasons/storage.py:Storage` persists networks through SQLite `sqlite3.connect` and SQL schema operations, not through pickle/joblib/shelve.
- `joblib-is-not-a-direct-dependency` — `pyproject.toml` does not list `joblib` as a required or explicit optional dependency; it may arrive only transitively.
- `storage-shim-is-thin` — `reasons_lib/storage.py` is a 3-line re-export shim from `reasons.storage`.
- `existing-tests-do-not-cover-pickle` — `tests/test_storage.py` and `tests/test_roundtrip.py` cover SQLite and markdown round-trips, not pickle/joblib/shelve scanning.
