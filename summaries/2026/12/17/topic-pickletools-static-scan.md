---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Explore `pickletools.genops` for exhaustive global enumeration without executing the pickle.

# Exploring `pickletools.genops` for exhaustive global enumeration

## Verdict: The observations do not contain this code

The two probe searches returned **zero matches**:

- `pickletools|genops|pickle|Unpickler|find_class` → `total_count: 0`
- `GLOBAL|STACK_GLOBAL|REDUCE|BUILD|INST|OBJ|EXT1|EXT2|EXT4` → `total_count: 0`

The only safety-term hits (15 matches under `allowlist|denylist|whitelist|safe_load|restricted|exhaustive|enumeration`) are **unrelated** to pickle. They are:

- Access-tag checks in `tests/test_access_tags.py`, `tests/test_embeddings.py`, `tests/test_build_wiki.py`, `tests/test_check_quotes.py`, `tests/test_cli.py` — all part of the RMS **access-control** feature (`reasons/cli.py:838`, `reasons/cli.py:375`).
- One `yaml.safe_load` in `tests/test_export_card.py:15`.

The observed codebase is the **`reasons` belief-network system** — an ATMS/RMS-style dependency graph persisted in SQLite. Its file-ingest surface is:

- `reasons/import_beliefs.py` → `parse_beliefs`, `parse_nogoods`, `import_into_network` — pure regex parsing of markdown.
- `reasons/import_agent.py` → `_normalize_markdown`, `_normalize_json`, `_import_claims`, `_sync_claims` — reads `.md` or `.json` and namespaces claims under `agent:...`.
- `reasons/storage.py` → `Storage.save` / `Storage.load` — serializes to SQLite tables (`nodes`, `justifications`, `nogoods`, …), never to pickle.

None of these files import `pickle`, subclass `Unpickler`, override `find_class`, or accept an opaque binary blob. **There is no deserialization-by-pickle path to enumerate.**

## What `pickletools.genops` would do (conceptual)

Since the task is about a technique, here is what an implementation *would* look like and why it is the correct primitive — so you can evaluate any future PR that introduces one:

1. **The safety problem.** `pickle.loads` is not a parser; it is a *virtual machine*. When it hits an opcode like `GLOBAL`, `STACK_GLOBAL`, `REDUCE`, `BUILD`, `INST`, `OBJ`, or `EXT1/2/4`, it invokes `find_class(module, name)` and then may **call** the resulting object. A malicious payload can therefore execute arbitrary imports and function calls during "just loading" a file.

2. **The `genops` escape hatch.** `pickletools.genops(data)` is a *pure opcode stream disassembler*. It yields `(opcode, arg, pos)` tuples and **never touches `find_class`**, never imports a module, never calls `__reduce__`. The pickle is treated as inert bytes. This is what makes "exhaustive enumeration without execution" possible.

3. **Exhaustive global enumeration.** To collect every `(module, name)` the pickle *could* reference, you would walk `genops` output and record operands of:

   - `GLOBAL` — arg is the literal `"module.name"` string (e.g., `b"os\nsystem\n"`).
   - `STACK_GLOBAL` — operands are **pushed earlier** on the stack. Exhaustive resolution therefore requires simulating the basic stack/memo ops (`SHORT_BINUNICODE`, `BINUNICODE`, `BINUNICODE8` push, `MEMOIZE`/`PUT`/`PUT` variants, `GET`/`BINGET`/`LONG_BINGET`, `POP`, `DUP`) to know what `(module, name)` `STACK_GLOBAL` will consume. This is why "exhaustive" is more work than just reading `GLOBAL` args.
   - `EXT1` / `EXT2` / `EXT4` — these are copyreg extension codes; resolving them requires the *local* `copyreg._extension_registry` (which is populated only after `register_extension` runs), so this part of enumeration is environment-dependent and cannot be fully static.

4. **Why "exhaustive" matters.** Even if `REDUCE`/`BUILD` are unreachable during actual unpickling (e.g. behind a `STOP` or a conditional), `genops` still surfaces them, so an allowlist/denylist audit covers *every* global a stack-tracking simulator would resolve — not just the ones that happen to execute on the test machine.

## What is missing from the observations

To ground this explanation in real code from this repo, the observations would need to include at minimum:

- **Any pickle ingestion surface.** No file in the snapshot calls `pickle.load`, `pickle.loads`, `pickletools.genops`, or `Unpickler`. (Possible locations would be model-cache loading, `embeddings.py` vector-file loading, or an export/import path — none shown here.)
- **A `find_class` override or subclass.** The safety-search window covers this; total is 0.
- **A format dispatcher** (e.g. a `magic == b"\x80"` sniff) routing a blob to a pickle parser. `reasons/import_agent.py` branches only on `.md` vs `.json` (`_normalize_markdown` vs `_normalize_json`), so no binary route exists.
- **The `pickletools` stdlib itself.** Its source is not in the codebase snapshot, so even the `(opcode, arg, pos)` yield contract cannot be cited to a line here.

Conclusion: the technique is correct and the security rationale is sound, but **the observations contain no implementation of it in this repo** — treat the task as greenfield rather than as a review of existing code.

## Topics to Explore

- [file] `reasons/import_agent.py` — Closest analogue to untrusted-file ingestion here; see `_normalize_markdown` and `_normalize_json` for how the codebase dispatches on format, the natural insertion point for a binary/pickle branch.
- [file] `reasons/import_beliefs.py` — Shows the "parse, never execute" pattern (`parse_beliefs`, `parse_nogoods`, `import_into_network`) — the same discipline `genops` enforces for pickle.
- [function] `reasons/import_agent.py:_sync_claims` — Handles untrusted external state with explicit retract/assert bookkeeping; useful model for the *state-machine* half of a safe-import pipeline once globals have been enumerated.
- [general] `pickle-opcode-stack-simulation` — Study how `STACK_GLOBAL`, `MEMOIZE`/`PUT`/`GET`, and `EXT1/2/4` must be tracked to make enumeration truly exhaustive, not just `GLOBAL`-only.
- [general] `untrusted-deserialization-surface` — Where in `reasons/api.py` or `reasons/cli.py` a future `--format=pickle` would land; audit for allowlist hooks before any such path can be added.

## Beliefs

- `pickletools-not-imported` — No `pickle`, `pickletools`, `genops`, `Unpickler`, or `find_class` reference exists in any file returned by the observations (two probe searches returned 0 matches each).
- `pickle-opcode-handling-absent` — No `GLOBAL`, `STACK_GLOBAL`, `REDUCE`, `BUILD`, `INST`, `OBJ`, or `EXT1/2/4` handling exists in the observed code.
- `import-agent-parses-json-and-markdown-not-pickle` — `reasons/import_agent.py` normalizes inputs through `_normalize_markdown` (regex-parsed markdown) and `_normalize_json`; it has no binary or pickle code path.
- `storage-serializes-via-sqlite` — `reasons/storage.py:Storage.save` and `Storage.load` persist and restore the network using SQLite tables, not pickle.
- `safe-deserialization-precedent-is-yaml-safe-load` — The only safe-loader call in the observations is `yaml.safe_load` at `tests/test_export_card.py:15`, unrelated to the pickle surface.
