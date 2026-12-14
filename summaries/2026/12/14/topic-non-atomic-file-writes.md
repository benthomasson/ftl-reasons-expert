---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: `Path.write_text` truncate-then-write means a crash mid-write corrupts the "crash-safe" partial report; exploring `os.replace`/temp-file patterns is the standard mitigation.

# Why `Path.write_text` Undermines the "Crash-Safe" Partial Report

## What `write_text` actually does

`Path.write_text(data)` is a thin wrapper around `open(path, "w").write(data)`. The `"w"` mode means the underlying `open(2)` is issued with `O_CREAT | O_WRONLY | O_TRUNC`. **Truncation happens at open time, before the first byte of the new content is written.** For any non-trivial payload (a JSON report, a large markdown export) the subsequent `write` can span multiple syscalls, so there is a window — the whole duration of the write — during which the file on disk is either 0 bytes or a truncated prefix of the new content. The previous valid contents are gone.

There is also no `fsync` anywhere in the observed call sites: `write_text` returns once the data is in the kernel page cache, so even a "successful" write is not durable against a machine crash until the kernel flushes it.

## Where the codebase relies on this for "crash-safe" partial output

The CLI uses `status="partial"` reports as a crash-survival mechanism: after each batch/result it re-writes the report so that if the run dies, the user still has the results accumulated so far.

- **Derive path:** `_write_derive_report(report_state, "partial")` is called at `reasons/cli.py:1781`, `1805`, `1825`, and `1835`. The actual write is `report_state["report_path"].write_text(json.dumps(report, indent=2))` at **`reasons/cli.py:1855`**.
- **Batch/streaming paths:** three command variants register `on_batch = (lambda results: _write_report(results, "partial")) ...` at **`reasons/cli.py:2736`, `2961`, `3062`**, and `_write_report` performs its write with `report_path.write_text(json.dumps(_build_report(results, status), indent=2))` at **`reasons/cli.py:2734`** (and similar sites at 2787, 2959, 3008, 3060).
- **Streaming "partial" JSON:** `reasons/cli.py:3135` writes a `"status": "partial"` document via `report_path.write_text(_json.dumps({...}))`, and `3175`/`3179`/`3189` do the same for other output files.

Each of these calls **truncates the good report from the previous call** before writing the new one. Concretely, for `_write_derive_report`:

1. Call #1 at line 1781 truncates `reason.json` to 0 bytes, then writes a valid partial report (batch 1).
2. Call #2 at line 1805 truncates that file to 0 bytes and starts writing (batches 1–2).
3. A `SIGKILL`, `MemoryError`, `KeyboardInterrupt`, or disk-full during step 2 leaves `reason.json` empty or ending mid-`}`. `json.load(...)` on the next consumer raises `JSONDecodeError`.
4. The file from step 1 — the entire point of the "crash-safe" contract — is unrecoverable.

A second, quieter failure mode: any external reader/monitor polling the report path can observe the zero-length window between `O_TRUNC` and the first write byte.

**The count in the observations makes the scope clear:** 219 `write_text` matches across the repo (many in `tests/test_check_stale.py`, but ~15 in `reasons/cli.py` alone including all report-writing paths), versus 30 "atomic pattern" matches, most of which are `tempfile.TemporaryDirectory()` in tests.

## The standard mitigation, and why it is already in this repo

The canonical fix is:

1. Write the new content to a temp file **in the same directory** as the target (same filesystem, so the rename is a `rename(2)` and not a copy — cross-device `rename` fails with `EXDEV`).
2. `flush` + `fsync` the temp fd (durability, so a power loss cannot leave a zero-length renamed file).
3. `os.replace(tmp, target)` — atomic on POSIX, and on Windows it replaces an existing destination (unlike `os.rename`, which raises there). Readers see either the old file or the new file; never a partial one.
4. Optionally `fsync` the containing directory for rename durability.

This repo already contains a working reference implementation for exactly this problem in **`reasons/build_wiki.py`**:

- Line 394: docstring — `"Replace the manifest atomically with {file name: set of sha256}."`
- Line 405: `fd, tmp = tempfile.mkstemp(dir=output_dir, prefix=MANIFEST_NAME + ".", ...)` — same directory as the target.
- Line 411: `os.replace(tmp, os.path.join(output_dir, MANIFEST_NAME))` — atomic swap.

`reasons/api.py` also uses `tempfile.NamedTemporaryFile(mode="w", suffix=".json", delete=False)` at lines **2395** and **2501**, but the observation does not return the lines immediately after the `with` block, so it is not visible whether those temp files are actually `os.replace`d into place or merely renamed/deleted. That is the one thing to verify before claiming equivalence with `build_wiki.py`.

So the correct remediation is not research — it is refactoring: introduce a single `_atomic_write_text(path, text)` helper (modeled on `build_wiki.py:394–411`), and route the 15+ report writes in `reasons/cli.py` — particularly line 1855 (`_write_derive_report`) and line 2734 (`_write_report`, used by the partial callbacks at 2736/2961/3062) — plus the streaming writes at 3135/3175/3179/3189 through it. That makes the "partial report" contract actually hold: every intermediate file the user finds after a crash is a complete, parseable report from some prior checkpoint.

## What is missing from the observations

- The bodies of `_write_report` and `_write_derive_report`. The call sites (`reasons/cli.py:2736`, `1781–1835`) and the matching writes (`2734`, `1855`) are visible, but not the surrounding function signatures, retry logic, or whether the report path itself is computed per call.
- The lines immediately following `reasons/api.py:2395` and `2501` — whether `os.replace` is called on those `NamedTemporaryFile(delete=False)` results.
- Any `fsync` usage anywhere in the repo (none appears in the returned snippets).
- Whether any `write_text` call passes `encoding=` explicitly (the shown calls pass only the content string, so encoding is locale-default — a secondary correctness issue for cross-platform output).

## Topics to Explore

- [file] `reasons/build_wiki.py` — The existing atomic-write template at lines 394–411 (`mkstemp(dir=...)` + `os.replace`); use it as the pattern for a shared helper.
- [file] `reasons/api.py` — Lines 2381–2501 use `NamedTemporaryFile(delete=False)` for JSON; check whether each block is followed by `os.replace` or a plain rename.
- [function] `reasons/cli.py:_write_report` — The shared writer for partial/final JSON reports (called via `on_batch` at 2736, 2961, 3062); converting this single call site fixes three commands.
- [function] `reasons/cli.py:_write_derive_report` — The derive-path equivalent; its write at line 1855 is invoked with `"partial"` four times (1781–1835), so it is the highest-risk repeat-truncation site.
- [general] `atomic-report-write` — The diff that introduces `_atomic_write_text(path, text)` and replaces the ~15 report writes in `reasons/cli.py`; the acceptance criterion is that killing the process mid-write always leaves a parseable prior report.

## Beliefs

- `path-write-text-truncates-target-before-writing` — `Path.write_text` opens the target with `O_TRUNC`, so a crash between open and completion leaves an empty or partial file rather than the previous contents.
- `write-report-uses-write-text` — `_write_report` writes JSON via `report_path.write_text(...)` at `reasons/cli.py:2734`, and is registered as the `"partial"` callback at lines 2736, 2961, and 3062.
- `derive-report-writes-use-write-text` — `_write_derive_report` writes via `report_state["report_path"].write_text(json.dumps(report, indent=2))` at `reasons/cli.py:1855`, including for its `"partial"` invocations at 1781–1835.
- `build-wiki-manifest-uses-os-replace` — `reasons/build_wiki.py` writes its manifest through `tempfile.mkstemp(dir=output_dir, ...)` at line 405 and `os.replace(tmp, target)` at line 411.
- `report-writes-lack-fsync-and-encoding` — The observed `write_text` report calls pass only the content string; none specify `encoding=` or an explicit `fsync`, so durability and encoding both depend on OS defaults.
