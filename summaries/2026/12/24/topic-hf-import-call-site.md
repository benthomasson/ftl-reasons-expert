---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Topic: Locate the CLI command that pipes `download_network`'s return value into `import_json` to resolve the string-vs-path ambiguity

# Locating the `import-hf` Pipeline

## The short answer

There is no line in `cli.py` that literally writes `import_json(download_network(...))`. The pipe lives in the **API layer**, inside a function in `reasons/api.py` spanning roughly lines 2383–2400 (almost certainly named `import_hf`, given the test module's docstring: *"Tests for import-hf — importing belief networks from HuggingFace"*). The CLI command that triggers it is **`import-hf`**, but note that its parser registration and handler were **not captured** in the observations — the `add_parser` enumeration was truncated (96 total matches, only 29 returned, ending at `trace-access-tags` on `cli.py:3608`).

## The `import-json` CLI command is a red herring

The only directly observed CLI command touching `import_json` is:

```python
# reasons/cli.py:987-989
def cmd_import_json(args):
    result = api.import_json(args.json_file, **_backend_kwargs(args))
```

registered at `reasons/cli.py:4410` as `"import-json": cmd_import_json,`. This command forwards a **user-supplied path** straight to `api.import_json` — it never calls `download_network`. It does not resolve any ambiguity because no download happens. The command you're looking for is its sibling, `import-hf`, whose handler (presumably `cmd_import_hf`, calling something like `api.import_hf(repo_id, ...)`) sits among the unreturned registrations past line 3608.

## Why the ambiguity exists

Both functions traffic in `str`, but mean fundamentally different things:

| Function | Location | The `str` means |
|---|---|---|
| `download_network(repo_id, token) -> str` | `reasons/hf.py:57` | the **contents** of the remote `network.json` |
| `import_json(json_file, db_path, ...)` | `reasons/api.py:2176` | a **filesystem path** to a JSON file |

The tests pin down both semantics:

- `tests/test_import_hf.py:90-93`: `result = download_network("user/repo", token="tok")` is immediately fed to `json.loads(result)` — the return value is JSON *text*.
- `tests/test_import_json.py:178`: `api.import_json("/nonexistent.json", db_path=db)` — the argument is treated as a *path* (and a missing one raises).

So `import_json(download_network(...))` would pass type checking and fail at runtime: JSON text is not a valid path. The type system cannot catch this; the codebase resolves it **by materializing the string to disk**.

## Where the pipe actually is

The glue in `reasons/api.py`:

```python
# reasons/api.py:2383
from .hf import download_network
...
# reasons/api.py:2385
json_str = download_network(repo_id, token=token)
...                                   # unobserved: writes json_str to a temp file
# reasons/api.py:2400
result = import_json(temp_path, db_path=db_path, ...)
```

The variable name `temp_path` at line 2400 is the tell: somewhere between lines 2385 and 2400 (not captured in the observations), the function writes `json_str` to a temporary file and hands its **path** to `import_json`. The full chain:

```
$ reasons import-hf user/repo
  └─ cli.py: cmd_import_hf(args)                      ← not observed; near dispatch table cli.py:4410
      └─ api.py: import_hf(repo_id, token, ...)       ← body fragments at api.py:2383-2400
          ├─ json_str = download_network(repo_id, token=token)   api.py:2385
          ├─ write json_str → temp file → temp_path              (unobserved)
          └─ result = import_json(temp_path, db_path=db_path, …) api.py:2400
              └─ api.py: import_json(json_file, db_path, …)      api.py:2176
                  └─ PG path: _pg_dispatch(..., "import_json", data=data)
                                                                 api.py:2194 → reasons/pg.py:2238
```

Note the network actually passes through **three representations**: JSON string (from HuggingFace) → temp-file path → parsed dict (`data`), since the PG-side method `reasons/pg.py:2238 def import_json(self, data)` accepts parsed data, not a path.

There is also a **second** call site, `reasons/api.py:2506` (`return import_json(temp_path, db_path=db_path, ...)`), which reuses the same temp-file pattern — likely a second entry point (a URL/domain-scoped variant or a wrapper). Its enclosing function is also unobserved.

## What the observations don't show

To fully "locate the CLI command," you would still need:

1. The `import-hf` `add_parser` registration in `cli.py` (among the 67 unreturned matches past line 3608 — note `import-json`'s registration is missing from the returned list too, despite the command provably existing, which confirms the truncation).
2. The handler `cmd_import_hf` and its dispatch-table entry near `cli.py:4410`.
3. The name and full body of the `api.py` function containing lines 2383–2400, and the function ending at line 2506.
4. The temp-file creation code between `api.py:2385` and `2400`.
5. Lines ~120–183 of `tests/test_import_hf.py` (only 120 of 183 lines were returned; the tail likely holds end-to-end tests of the API-level import, using the `from reasons import api` import at line 7).

## Topics to Explore

- [function] `reasons/api.py:import_hf` — The presumed glue function (body fragments at lines 2383–2400); confirm its name, signature, and the temp-file materialization step that resolves the string-vs-path ambiguity
- [file] `reasons/cli.py` — Find the `import-hf` parser registration past line 3608 and its handler near the dispatch table at line 4410, to see what arguments (repo_id, token, backend) the CLI forwards
- [function] `reasons/api.py:import_json` — Full signature and body: how it reads/parses the file, and how it branches between SQLite (`db_path`) and Postgres dispatch at line 2194
- [file] `tests/test_import_hf.py` — The unreturned tail (lines ~120–183) likely contains end-to-end `api.import_hf` tests that pin down the exact function name and temp-file behavior
- [general] `temp-file-bridging-pattern` — The broader pattern of bridging content-string APIs with path-based APIs via temp files, and whether `import_json` could instead accept parsed data (as the PG backend already does at `reasons/pg.py:2238`)

## Beliefs

- `download-network-produces-json-string` — `download_network` (`reasons/hf.py:57`) returns the raw JSON text of the remote `network.json` as a `str`, not a filesystem path; tests confirm this by passing its result directly to `json.loads` (`tests/test_import_hf.py:90-93`)
- `import-json-requires-file-path` — `api.import_json` (`reasons/api.py:2176`) interprets its first argument as a filesystem path and raises for nonexistent paths (`tests/test_import_json.py:178`)
- `import-hf-bridges-string-to-path-via-temp-file` — The import-hf flow resolves the string-vs-path mismatch by writing `download_network`'s return value to a temporary file and passing `temp_path` to `import_json` (`reasons/api.py:2385` → `2400`, with a second instance at `2506`)
- `cli-import-json-bypasses-download-network` — The `import-json` CLI command (`reasons/cli.py:987-989`, dispatch entry at `cli.py:4410`) forwards `args.json_file` directly to `api.import_json` and never invokes `download_network`
- `api-import-json-parses-before-pg-dispatch` — `api.import_json` parses the JSON file into `data` before dispatching to the Postgres backend (`reasons/api.py:2194`), whose method signature `import_json(self, data)` (`reasons/pg.py:2238`) accepts parsed data rather than a path
