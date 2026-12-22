---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: How `run_cli("pin-lines"/"hash-sources"/"check-stale")` wires into `reasons/cli.py` and reports stale/moved/fresh counts.

# How `pin-lines` / `hash-sources` / `check-stale` wire together

## The call chain

`run_cli` is **not** defined in `reasons/cli.py` — it's the test harness in `tests/test_cli.py` (imported at ≈ line 20 of `tests/test_check_stale_pinned_lines.py`). It drives the real CLI in-process. The full chain:

```
tests/test_check_stale_pinned_lines.py::TestCli (≈ line 302)
│  run_cli("pin-lines", "n", "3", "4", db_path=db)   →  returns (out, err, code)
▼
tests/test_cli.py:run_cli                     ← body NOT observed
│  builds argv ("pin-lines n 3 4 --db <db>" — inferred from call sites
│  like run_cli("add", "n", "claim", "--source", "log.md", db_path=db))
▼
reasons/cli.py  (4468 lines; only 0–800 observed)
│  argparse dispatch → cmd_pin_lines / cmd_hash_sources / cmd_check_stale
│  (names follow the file's cmd_* convention; bodies are past line 800)
▼
reasons/api.py                                ← NOT observed
│  api.pin_lines / api.hash_sources / api.check_stale(db_path=…)
│  opens the Network via api._with_network(db, write=True), saves on exit
▼
reasons/check_stale.py  (765 lines; only 0–200 observed)
│  pin_lines(net, "n", 3, 4, db_dir=…)
│  hash_sources(net, db_dir, force=…)
│  check_stale(net, …) → (results, upgraded, bumped)
▼
reasons/network.py:Network                    ← node + metadata store
```

Two structural notes:

- `reasons/cli.py`'s module docstring (lines 0–4) declares the architecture: *"Thin wrappers around reasons.api — each command calls an api function and formats the result dict for terminal output."* Every observed handler follows it (e.g., `cmd_add` at ≈ line 35 calls `api.add_node(..., **_backend_kwargs(args))`, prints, and exits 1 on errors). `_backend_kwargs(args)` is how `db_path`/`--pg` threading works; it's defined past line 800.
- `reasons_lib/cli.py` and `reasons_lib/check_stale.py` are 3-line `from reasons.cli import *` / `from reasons.check_stale import *` shims, so the old package path still lands in the same code.

## What each command does

### `hash-sources`
→ `check_stale.hash_sources(net, db_dir, force=False)` → `store_source_hashes(node, path)` (≈ line 118) per sourced node:
- `node.source_hash = hash_file(path)` — full-file SHA-256 (`hash_file`, ≈ line 22).
- If the node has `pinned_lines` metadata, also store `pinned_lines_hash` via `hash_lines(path, start, end)` (≈ line 63). `hash_lines` returns `None` when the range runs past EOF or the file is binary / not UTF-8 (`_text_lines`, ≈ line 35); in that case any stored lines hash is **dropped** so the whole file decides.
- `--force` re-hashes even after the file changed (re-baselining) — `test_hash_sources_force_refreshes_lines_hash`.

In the CLI test `_setup` (≈ lines 304–312), `hash-sources` runs **before** `pin-lines`, so there it only fills `source_hash`; the lines hash is written by `pin-lines`.

### `pin-lines`
Positional args `node_id start end` → `pin_lines(net, "n", 3, 4, db_dir=…)`. Its contract is pinned by `test_pin_lines_stores_lines_hash` (≈ line 67): afterwards `metadata["pinned_lines"] == "3-4"` and `metadata["pinned_lines_hash"] == hash_lines(path, 3, 4)`. The source path is found via `resolve_source_path` (≈ line 147): agent repo → `db_dir` → `repos` dict by first path component → `~/git/<repo>/…` fallback. In the test, `source="log.md"` (no slash) resolves through `db_dir` because the test chdirs into `tmp_path` where both `reasons.db` and `log.md` live.

Hash details that matter downstream: `_hash_slice` rejoins newline-stripped lines with `b"\n"` and `_split_lines` drops the trailing empty element "as git numbers them" — so appends never disturb a pin's hash, and edits outside the range don't either.

### `check-stale`
→ `api.check_stale(db_path, upgrade_hashes=…)` → module `check_stale(net, repos, db_dir, upgrade_hashes, git_aware)` (signature ≈ line 188; docstring truncated at line 200) → returns `(results, upgraded, bumped)`. The api layer wraps this into a **dict** that at minimum carries `lines_unhashed` and `lines_backfilled` (`test_api_counts_unhashed_and_backfilled`, ≈ lines 240–252); `lines_unhashed` is computed by `count_unhashed_pins` (≈ line 136), which counts IN nodes with a source hash, pinned lines, and no lines hash.

## How a verdict is decided

The module docstring (lines 0–13) defines the taxonomy: stale = stored `source_hash` no longer matches; a pinned node is stale **only if its lines' text changed**; intact text at different numbers = **moved** (`lines_moved`). Per IN node with a source:

- **Pinned with a stored `pinned_lines_hash`** → `locate_pinned_lines` (≈ line 87):
  - hash matches at the pinned numbers → **fresh** (produces no result row at all);
  - otherwise every same-width window of the file is scanned: found → **moved** with the occurrence *nearest* the old start (`matches` = occurrence count); not found → **stale** (`reason: "content_changed"`).
- **Pinned but no lines hash** (legacy pin, or binary/short file) → the **whole file** decides. This is why an insertion above the pin is merely *moved* for a hashed pin (`test_moved_after_insertion_above`) but *stale* for a legacy pin (`test_git_path_without_lines_hash_moved_is_stale_as_before`, ≈ line 271).
- **Unpinned** → whole-file comparison → `content_changed` on any edit.

Two optional modes (per the truncated docstring): `upgrade_hashes=True` upgrades truncated stored hashes that prefix the current full hash and backfills lines hashes *only when the file is unchanged*; `git_aware=True` lets nodes with `pinned_sha` skip content hashing when no commits touched the file since that SHA (via `file_lines_changed_since` + `map_lines_through_hunks`, both past line 200), and when the pinned range still stands at its numbers, bumps `pinned_sha` to HEAD and backfills the lines hash (the `bumped` counter — `test_git_path_bumps_sha_and_backfills_lines_hash`, ≈ line 286). `TestPinnedStaleness` asserts the hash and git paths agree on verdicts. The `re`/`subprocess`/`date` imports at lines 13–17 hint at git-diff parsing and timestamps in the unread body.

## How the counts are reported

The `TestCli` tests (≈ lines 302–341) pin down the observable contract after `_setup` (add → hash-sources → pin-lines 3–4 on a 10-line file):

| Edit | Result row | Summary line | Exit |
|---|---|---|---|
| line 8 (outside pin) | none | `All 1 nodes with sources are fresh.` | 0 |
| insert 2 lines above pin | `MOVED  n` … `3-4 -> 5-6` | `0 fresh, 1 moved, 0 stale (of 1 checked)` | 0 |
| line 3 (inside pin) | `STALE  n` … `lines: 3-4` | `0 fresh, 1 stale (of 1 checked)` | 1 |

Semantics: **fresh = checked − reported** (fresh nodes emit no rows); **exit 1 iff stale > 0** (lint-style, CI-usable — moved is informational); `(of N checked)` is the IN-with-sources population examined. Note the asymmetry: the stale-case summary omits the moved segment entirely while the moved-case still prints `0 stale`, implying a summary built as `"{fresh} fresh"` + `", {moved} moved"` (only when moved > 0) + `", {stale} stale (of {checked} checked)"`. **That construction is inferred** — the actual f-string lives in the unread `cmd_check_stale`. Also: a moved node keeps its old pin (`pinned_lines` stays `"3-4"`); re-baselining is a separate step (`pin_update`, or `hash-sources --force`).

## What the observations don't establish

1. `cmd_pin_lines` / `cmd_hash_sources` / `cmd_check_stale` and the argparse registration — `reasons/cli.py` is 4468 lines and only 0–800 were read (the read cuts off mid-`cmd_defend`). All CLI formatting above is reconstructed from test assertions.
2. `run_cli` itself — `tests/test_cli.py` was never read.
3. `reasons/api.py` — never read; only call signatures and two result keys are visible through tests.
4. `reasons/check_stale.py` lines 200–765 — bodies of `check_stale`, `hash_sources`, `pin_lines`, `pin_update`, `file_lines_changed_since`, `map_lines_through_hunks`. Only `content_changed` and `lines_moved` reason codes are evidenced; others (e.g., missing source file) may exist.
5. Whether these commands support `--pg` (several other commands hard-fail under `--pg`), and whether `--git`/`--upgrade-hashes` are exposed as CLI flags.
6. Both grep observations report `total_count: 0` for patterns that demonstrably appear in the read content (`run_cli("pin-lines", …)` is literally in the test file) — treat those grep results as a tooling failure; they neither confirm nor deny where the wiring lives.

## Topics to Explore

- [function] `reasons/cli.py:cmd_check_stale` — The unread formatter that prints `STALE`/`MOVED` rows and the "X fresh, Y moved, Z stale (of N checked)" summary; confirm the conditional "moved" segment and the exit-code logic (lives past line 800 of 4468).
- [file] `reasons/check_stale.py` — Lines 200–765 hold the actual `check_stale` loop plus `pin_lines`, `hash_sources`, `pin_update`, `file_lines_changed_since`, and `map_lines_through_hunks` — where verdict ordering, the `upgraded`/`bumped` counters, and git-diff line mapping are really computed.
- [function] `tests/test_cli.py:run_cli` — The in-process harness: how `db_path=` becomes `--db`, how stdout/stderr/exit code are captured, and whether it calls `reasons.cli.main` or builds the parser directly.
- [file] `reasons/api.py` — The wrapper layer and `_with_network`, which owns loading/saving the `Network` that `check_stale` mutates, and converts the module's `(results, upgraded, bumped)` tuple into the CLI-facing result dict (`lines_unhashed`, `lines_backfilled`, …).
- [general] `git-aware-staleness` — How `pinned_sha`, `file_lines_changed_since`, and `map_lines_through_hunks` interact: why insert-above is *moved* for a hashed pin but *stale* for a legacy pin, and exactly when the git path bumps SHAs and backfills lines hashes.

## Beliefs

- `pin-lines-writes-pinned-lines-and-hash` — The `pin-lines` command stores both `pinned_lines` ("start-end") and `pinned_lines_hash` (SHA-256 of those lines' newline-stripped text) in the node's metadata.
- `stale-nodes-cause-nonzero-exit` — `check-stale` exits 1 only when at least one checked node is stale; a moved-only result exits 0.
- `pinned-lines-hash-prevents-false-stale` — A node with a valid stored `pinned_lines_hash` reads fresh when edits occur outside its pinned range, on both the hash and git-aware paths.
- `missing-lines-hash-falls-back-to-whole-file` — A pinned node without a stored `pinned_lines_hash` is judged by the whole-file hash, so an insertion above the pin reports `content_changed` rather than `lines_moved`.
- `moved-verdict-preserves-pinned-lines` — A `lines_moved` result leaves the node's `pinned_lines` metadata at its old value; re-baselining requires `pin_update` or `hash-sources --force`.
