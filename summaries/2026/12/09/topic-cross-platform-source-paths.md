---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: Whether the project has any documented convention (POSIX-only source strings, or normalized before storage) that enforces portability beyond what the code implicitly does.

# Portability conventions for source strings

## Short answer

**No.** There is no documented convention — and the code does not normalize source strings either. Whatever portability the project has comes entirely from the caller passing platform-appropriate paths; the library stores them verbatim and only ever resolves them with the host OS's own `Path` semantics.

## What the documentation says

The docs search (`search_docs_for_portability_conventions`) returned `total_count: 1`, and that single hit is a **false positive**:

- `CLAUDE.md:24` — `reasons/                # importable as \`import reasons\` (also aliased as reasons_lib for backwards compat)`. This is about the package import alias, not path separators.

The rest of the docs are silent:

- `README.md` (244 lines) documents `check-stale`, `check-quotes`, `pin-lines`, and `hash-sources` — all of which consume source file paths — but never states a POSIX-only rule or a normalization step. Example paths in the usage block are POSIX-looking (`agents-python:src/graph.py`) but that is convention-by-example, not a documented contract.
- `CONTRIBUTING.md` (45 lines) covers setup, tests, and PR hygiene only.
- `CLAUDE.md`'s "Design Decisions" section (lines ~92–98) enumerates SQLite, IN/OUT-only status, BFS propagation, entrenchment scoring, and the `reasons` vs `rms` naming — nothing about path portability.

## What the code actually does

The path-normalization search (`search_code_for_path_normalization`) found **3 hits, all false positives** — string escaping, not paths:

- `reasons/propose_update.py:256` — escapes `"` to `\"` in proposed text.
- `reasons/report_gated.py:66` and `:67` — escapes `|` to `\|` for markdown tables.

There is no occurrence of `as_posix`, `PurePosixPath`, `posixpath`, `normpath`, `os.sep`, or a backslash-to-slash replacement anywhere in the searched code.

What the code implicitly does instead (from `search_code_for_source_normalization`):

1. **Raw strings are persisted unchanged.**
   - `reasons/import_agent.py:53` and `:63` — `source=source_path`
   - `reasons/import_agent.py:300`, `:375`, `:453` — `source=claim["source"]` / `node.source = claim["source"]`
   - `reasons/import_agent.py:293`, `:390`, `:446` — `"imported_from": source_path`
   - `reasons/propose_update.py:103` — `source = node.get("source", "")`

2. **One derived location is resolved with native `Path`.**
   - `reasons/import_agent.py:271` and `:344` — `network.repos[agent_name] = str(Path(source_path).resolve().parent)`

   `Path(...).resolve()` is OS-native, so on Windows this emits `C:\...\src` with backslashes while on Linux it emits `/.../src`. That is the *opposite* of a POSIX-only convention — it is exactly the platform-dependence a POSIX-only rule would prevent.

## Consequence

Commands built on these strings — `check-stale`, `check-quotes`, `pin-lines`, `hash-sources` (see the README command table) — read whatever was stored. A database populated on Windows with `src\graph.py` will not resolve when checked on POSIX, and nothing in the docs or code warns about or repairs that.

## What's missing from these observations

- `search_code_for_source_normalization` reports `total_count: 294` but only ~30 lines were returned, so the sample is incomplete.
- `reasons/check_stale.py`, `reasons/storage.py`, and `reasons/merkle.py` were **not** read. If any implicit normalization exists (e.g., splitting on `/` when handling pinned line ranges, or normalizing before hashing), it would live there. Confirm before treating "no normalization anywhere" as final.

## Topics to Explore

- [file] `reasons/check_stale.py` — Resolves stored source strings against the filesystem; the most likely place an undocumented separator assumption hides.
- [function] `reasons/import_agent.py:_import_claims` — Where `source_path` becomes `node.source`, `imported_from`, and `network.repos`, verbatim or resolved.
- [file] `reasons/storage.py` — Determines whether `repos` and per-node `source` are persisted as-is, which fixes the round-trip behavior.
- [general] `source-path-roundtrip` — Whether `export`/`import-json` preserves separators or silently rewrites them between platforms.
- [general] `windows-ci-coverage` — Whether the test suite ever runs on Windows; absent that, any POSIX assumption would go undetected.

## Beliefs

- `no-documented-path-portability-convention` — README.md, CLAUDE.md, and CONTRIBUTING.md contain no rule requiring POSIX source strings or normalization before storage.
- `import-agent-stores-source-verbatim` — `reasons/import_agent.py` assigns `claim["source"]` and `source_path` to node source and `imported_from` metadata without separator conversion.
- `network-repos-uses-native-path-resolve` — `reasons/import_agent.py:271` and `:344` derive repo roots with `Path(source_path).resolve().parent`, producing OS-native rather than POSIX-normalized strings.
- `codebase-lacks-posix-path-primitives` — No `as_posix`, `PurePosixPath`, `posixpath`, `normpath`, or `os.sep` usage appears in the searched code; the only normalization-search hits are string-escaping in `propose_update.py` and `report_gated.py`.
- `source-strings-determine-staleness-checks` — `check-stale`, `check-quotes`, `pin-lines`, and `hash-sources` operate on the stored source string as supplied by the caller.
