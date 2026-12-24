---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-23
---

# Topic: Whether `export`/`import-json` preserves separators or silently rewrites them between platforms.

# Does `export` / `import-json` rewrite path separators between platforms?

**Short answer: everything observable says *preserve, don't rewrite*** — path-bearing fields like `source` and repo paths are treated as opaque strings, serialized verbatim by `json.dumps`, and asserted byte-for-byte in the round-trip tests. Preservation here happens **by omission**: there is no normalization code in view, so nothing rewrites anything. But there are three important caveats: the core `api.export_network` / `api.import_json` implementations were never read, the grep evidence is demonstrably mis-scoped, and one *genuine* silent cross-platform rewrite does exist — just for line endings/encoding, not path separators.

## What the code actually does

**Export** — `cmd_export` in `reasons/cli.py` (≈ line 1040, within the lines 0–1200 excerpt):

```python
def cmd_export(args):
    data = api.export_network(visible_to=_parse_visible_to(args), **_backend_kwargs(args))
    output = json.dumps(data, indent=2)
    if args.output == "-":
        print(output)
    else:
        Path(args.output).write_text(output)
```

Three steps, zero path handling. `json.dumps` is lossless for strings: a backslash path like `repo\a.md` is escaped as `repo\\a.md` in the file and restored exactly by `json.loads`. Platform separators only matter for *where* the output file lives (`args.output`), never for what's *inside* it.

**Import** — `cmd_import_json` (≈ line 950) is a pure passthrough: it forwards `args.json_file` to `api.import_json` and surfaces `FileNotFoundError` (confirmed by `test_missing_file_raises` in `tests/test_import_json.py`). No path munging at the CLI layer.

## Evidence from the round-trip tests

- `tests/test_import_json.py::test_round_trip_premises` adds a node with `source="repo/a.md"`, exports to a JSON file, imports into a fresh DB, and asserts `node_a["source"] == "repo/a.md"` — a path field surviving export → file → import **byte-for-byte**.
- The markdown sibling path shows the same pattern: `test_all_fields_survive` (`tests/test_roundtrip.py`) asserts `n1.source == "repo/api.py"` after `export_markdown` → `import_into_network`, and `test_repos_preserved` (≈ line 255) confirms a hardcoded macOS absolute path `/Users/ben/git/ftl-reasons` is written verbatim into the `## Repos` section.
- `test_double_round_trip_stability` asserts export → import → export produces identical output (modulo `updated_at` lines) — on a *single* platform.

## Why the grep results don't prove as much as they appear

`find_path_separator_handling` (searching for `os.sep`, `as_posix`, `PurePosix`, `normpath`, `replace('\\'...)`) and `find_separator_and_newline_mentions` both returned **zero matches** — which *looks* like proof that no normalization exists anywhere. But the same battery of greps reported zero matches for `import-json|import_json` (`locate_import_json_command`), even though `cmd_import_json` and `api.import_json` demonstrably exist in `reasons/cli.py`. The greps were therefore scoped to something that excludes the source tree (most likely docs). Their emptiness certifies only that **the documentation is silent** — `search_docs_for_export_import_behavior` found no mention of export/import-json, separators, or Windows at all. The code is the only spec, and the relevant modules (`reasons/api.py`, `reasons/storage.py`) weren't read.

## The caveats that matter

1. **Cross-platform transfer is never tested.** Every round-trip test runs in one process on one machine via `tmp_path`. The claim "an export made on Linux imports identically on Windows" is an extrapolation from single-platform verbatim behavior plus the absence of visible normalization code — not a tested guarantee.
2. **There IS a silent cross-platform rewrite — of the file's bytes, not its content.** `Path(args.output).write_text(output)` uses platform-default newline translation (LF → CRLF on Windows) and platform-default encoding (cp1252 rather than UTF-8 on a stock Windows Python). The JSON-parsed content round-trips fine either way, but the export *file* will differ byte-for-byte between platforms, and non-ASCII node text could even raise `UnicodeEncodeError` on Windows.
3. **Preservation ≠ canonicalization.** Because nothing normalizes, a Windows-entered backslash path (`repo\a.md`) round-trips verbatim — and then won't resolve on POSIX (breaking downstream consumers like `check-stale`/`hash-sources`). Conversely, forward-slash paths work everywhere since Win32 accepts them. Portability is delegated to data-entry discipline, not export logic. Notably, *every* path literal in both test suites uses forward slashes, and `test_round_trip_full_network` skips unless `~/git/physics-pi-meta` exists — the suite is written for a POSIX dev machine and never exercises backslash inputs or Windows execution.

## What's missing from the observations

- The bodies of `api.export_network` and `api.import_json` (`reasons/api.py`) — if `import_json` replays through `add_node` versus direct dict insertion, and whether either touches path strings.
- `reasons/storage.py` — the SQLite layer between the API and disk.
- Any CI configuration showing whether tests run on a Windows matrix.
- `publish_hf`/`import_hf` internals — these move the same JSON across machines via HuggingFace, the most likely real-world cross-platform transfer path.

## Topics to Explore

- [function] `reasons/api.py:export_network` — The actual serializer behind `cmd_export`; verify it's a pure dict dump of the network with no path transformation (never read in these observations).
- [function] `reasons/api.py:import_json` — Determines whether nodes are rebuilt via `add_node` or inserted directly; the last place separator rewriting could hide.
- [file] `reasons/storage.py` — SQLite persistence layer; the `_load_network` helper in `tests/test_roundtrip.py` shows it round-trips `Network` objects, so check how `source` strings are stored and loaded.
- [general] `windows-ci-matrix` — Whether CI runs the suite on `windows-latest`; the only way the forward-slash assumptions and `write_text` encoding behavior actually get exercised.
- [general] `export-file-encoding` — Audit every `Path.write_text`/`read_text` call site (including the test fixtures) for missing `encoding="utf-8"` and `newline="\n"`, since `cmd_export` currently relies on platform defaults.

## Beliefs

- `cmd-export-performs-no-path-transformation` — `cmd_export` in `reasons/cli.py` serializes `api.export_network()` output with `json.dumps(data, indent=2)` and writes it via `Path.write_text`, without touching any field's path separators.
- `import-json-round-trips-source-verbatim` — `tests/test_import_json.py::test_round_trip_premises` asserts `source == "repo/a.md"` after export → JSON file → import, demonstrating path strings survive byte-for-byte.
- `export-file-bytes-are-platform-dependent` — Because `Path(args.output).write_text(output)` uses platform-default newline translation and encoding, an export file written on Windows has CRLF endings and locale encoding while its JSON-parsed content is unchanged.
- `docs-omit-export-import-json-behavior` — The repo's docs contain zero mentions of export/import-json, separators, or Windows (`search_docs_for_export_import_behavior`: 0 matches), so cross-platform serialization behavior is undocumented.
- `roundtrip-tests-use-only-posix-path-literals` — Every path literal in `tests/test_import_json.py` and `tests/test_roundtrip.py` uses forward slashes (plus one hardcoded macOS path `/Users/ben/git/ftl-reasons`), so backslash inputs and Windows execution are untested.
