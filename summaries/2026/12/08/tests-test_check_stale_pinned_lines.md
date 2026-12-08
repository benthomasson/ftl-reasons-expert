---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# File: tests/test_check_stale_pinned_lines.py

## Purpose

This file is a **regression/integration test suite** for the "pinned-lines" staleness feature in `reasons.check_stale`. Its role is to verify that staleness detection follows the specific lines a node pinned to in a source file (via `pin_lines`), rather than the whole file, and that the two available detection strategies — a **content-hash** path and a **`--git` (diff-based)** path — produce equivalent verdicts.

It owns four responsibilities:

1. Correct **storage** of per-range hashes (`pinned_lines_hash`) and whole-file hashes (`source_hash`) when pinning/rehashing.
2. Correct **verdicts**: `fresh`, `content_changed`, or `lines_moved` under many edit shapes (edit inside/outside, insert above/inside/below, delete, cut-and-paste, append's, trailing-newline changes).
3. **Legacy/backfill semantics** for nodes that were pinned before lines hashes existed.
4. **Robustness**: binary files, non-UTF8 content, out-of-range pins, and CLI reporting.

## Key Components

### Fixture & helpers (module-level)

| Helper | Contract |
|---|---|
| `_lines(n)` | Returns `["line 1", ..., "line n"]`. |
| `_write(path, lines)` | Writes lines joined by `\n` plus a trailing newline. |
| `_git(repo, *args)` | Runs `git` in `repo` with `check=True` (raises on failure). |
| `_commit(repo, msg="change")` | `git add -A` then `git commit -m`. |
| `repo` (fixture) | Initializes a git repo in `tmp_path`, configures user, writes 10-line `source.md`, commits `"init"`. Returns `tmp_path`. |
| `_pinned_net(repo, start=3, end=4)` | `Network` with node `"n"` whose `source_hash` = full-file hash; calls `pin_lines(net, "n", start, end, db_dir=repo)`. |
| `_check(net, repo, git_aware=False, upgrade_hashes=False)` | Calls `check_stale(...)` and returns only `results`. |
| `_head(repo)` | `git rev-parse HEAD` stdout (stripped). |
| `_legacy_pin(repo, start, end)` | A node with `pinned_sha` and `pinned_lines` **but no** `pinned_lines_hash` — models pre-backfill pins. |
| `_verdict(results)` | Normalises to `("fresh",)` or `(reason, new_lines_or_None)`. |
| `EDITS` (dict) | Named edit transformations applied in the cross-mode parity test. |

### Test classes

- **`TestHashesStored`** — validates `hash_lines`, `hash_sources(force=...)`, and `pin_update` populate/refresh `pinned_lines_hash`; `hash_lines(3,4)` is invariant under edits at line 8.
- **`TestPinnedStaleness`** — parametrized `@pytest.mark.parametrize("git_aware", [False, True])`: verifies hash and git paths agree on fresh/stale under edits, insertions, moves, append. Also asserts a moved node **keeps its original pin**.
- **`TestMovedDuplicates`** — when the pinned text appears in two places after an edit, the *nearest* match wins, and `matches` reports the ambiguity count.
- **`TestBackfill`** — exercises `upgrade_hashes=True` to backfill `pinned_lines_hash` when the file is unchanged; verifies no backfill without the flag or when the file changed. Includes an **API-level** test through `api.check_stale` (verifying `lines_unhashed` / `lines_backfilled` counters).
- **`TestGitLineMapping`** — tests `file_lines_changed_since` (insertion-between vs. insertion-above) and the git-path's behavior for legacy pins (`bumped` counter, backfilling).
- **`TestCli`** — end-to-end via `run_cli("check-stale")` with `init`/`add`/`hash-sources`/`pin-lines`. Asserts exit codes (`0` fresh/moved, `1` stale) and output tokens (`"MOVED  n"`, `"3-4 -> 5-6"`, `"lines: 3-4"`, `"0 fresh, 1 stale (of 1 checked)"`).
- **`TestPinOutsideFile`** — pins beyond EOF raise `ValueError("...10 lines")`, must not mutate metadata, Cli returns 1 with `"outside"` in stderr; existing out-of-range pins fall back to whole-file staleness.
- **`TestBinaryAndUndecodable`** — binary (`\x00`) and non-UTF8 (`\xe9`) files must not crash and must not receive `pinned_lines_hash`; whole file decides.
- **`TestMapLinesThroughHunks`** — unit tests of the pure function `map_lines_through_hunks` against `(old_start, old_count, new_start, new_count)` tuples.
- **`TestPinLinesRehashesFile`** — `pin_lines` re-runs `hash_file` so `source_hash` reflects the *current* file.
- **`TestUnhashableAfterTheFact`** — a file that becomes binary after a pin has its `pinned_lines_hash` dropped on forced rehash.

### Module-level parametrized/scenario tests

- `test_git_path_without_lines_hash_agrees_on_fresh_only` — over `EDITS`: when the hash path says `fresh`, the git legacy path must also say `fresh` **and** store `sha256(b"line 3\nline 4")`. Otherwise both must report `content_changed` with nothing stored.
- `test_git_path_pin_numbered_after_its_commit_stores_nothing` — pins whose line numbers refer to a version *newer* than `pinned_sha` never backfill.
- `test_git_path_final_newline_added_is_fresh` — adding only a final newline is not a content change for the pinned range.

## Patterns

- **Fixture-driven repositories**: each test gets an isolated git repo (`tmp_path`) initialized through the `repo` fixture, so hash/git modes are exercised against real git.
- **Dual-mode parametrization**: `@pytest.mark.parametrize("git_aware", [False, True], ids=["hash","git"])` forces parity between the two detection strategies.
- **Property-style parameterised dict**: `EDITS` is a curated edit list; the cross-mode test iterates it and asserts cross-path agreement as a *property* (fresher-implies-fresher).
- **Sentinel-hiding helper**: `_check` returns just `results`, but where `bumped`/`upgraded` matter the tests call `check_stale` directly.
- **Legacy/backfill pattern**: `_legacy_pin` constructs a metadata shape that mimics pre-upgrade nodes so backfill logic can be exercised precisely.
- **Verdict normalisation**: `_verdict` collapses rich result dicts into a comparable tuple.
- **CLI as final integrator**: `TestCli` reuses `tests.test_cli.run_cli` to assert end-to-end click/argparse wiring.

## Dependencies

**Imports (fixture inputs)**:
- `reasons.api` — for `api.init_db`, `api.add_node`, `api.hash_sources`, `api.check_stale`, `api._with_network` (the last used only to mutate metadata directly in `TestBackfill.test_api_counts_unhashed_and_backfilled`).
- `reasons.check_stale` — under test: `check_stale`, `file_lines_changed_since`, `hash_file`, `hash_lines`, `hash_sources`, `map_lines_through_hunks`, `pin_lines`, `pin_update`.
- `reasons.network.Network` — in-memory node store used as the test input.
- `tests.test_cli.run_cli` — invokes the real CLI entrypoint.
- Stdlib: `hashlib` (for expected `sha256` values), `subprocess` (git).
- `pytest` for fixtures/parametrize.

**Imported by**: nothing in the repo layout (it is a leaf test module).

**Runtime dependencies**: a working `git` binary in `PATH` and the ability to write to `tmp_path`.

## Flow

Typical test execution:

1. `repo` fixture creates a git repo, writes 10 canonical lines, commits.
2. `_pinned_net` builds a `Network`, hashes the file (records `source_hash`), calls `pin_lines`, which stores `pinned_lines="3-4"` and `pinned_lines_hash=sha256("line 3\nline 4")`.
3. Test generates an **edit** (`EDITS[name]()`), writes to `source.md`, and (for the hash-mode + git-mode pairs) `_commit`s.
4. `_check` calls `check_stale(net, db_dir=repo, git_aware=..., upgrade_hashes=...)`:
   - Has `pinned_lines_hash` → compute `hash_lines(current)`. Equal → fresh. Otherwise try to relocate through hunks (`file_lines_changed_since`/`map_lines_through_hunks`). If a mapping is found and matches → `lines_moved`. Otherwise → `content_changed`.
   - Has `pinned_lines` **but no** `pinned_lines_hash` → whole-file check (`source_hash`). With `upgrade_hashes=True` and unchanged file, backfill `pinned_lines_hash`.
   - No pin → whole file decides.
5. `_verdict`/direct dict inspection asserts the reason string, `new_lines`, `matches`, `bumped`, and metadata state after the call.
6. `TestCli` drives the same state through `run_cli`, asserting on stdout text, stderr, and exit code.

The `map_lines_through_hunks` cases map the pinned range `3-4` through a single hunk and either return a shifted `(start, end)` or `None` (content changed). The parametrization covers change below/above, insertions at the top/just above/inside/below, deletions above, and changes overlapping the range.

## Invariants

- **Pin shape**: a pinned node stores a string `pinned_lines` (e.g. `"3-4"`) and, if the file is UTF-8 text, a `pinned_lines_hash` (sha256 of `"\n".join(lines[start-1:end])`, no trailing newline — see `hashlib.sha256(b"line 3\nline 4")` in the parity test).
- **Line-granularity requires the hash**: without `pinned_lines_hash`, the whole file's `source_hash` decides.
- **Binary / non-UTF8 → no lines hash**: files containing `\x00` or invalid UTF-8 never receive `pinned_lines_hash`; `hash_sources(force=True)` **drops** an existing line hash if the file has become binary.
- **`pin_lines` bounds-checks** the range against `len(file_lines)` and raises `ValueError` mentioning `"{N} lines"` if out of range; on failure the node's `pinned_lines` metadata is **not** mutated, and the CLI surfaces exit code 1 with `"outside"` in stderr.
- **`pin_lines` refreshes `source_hash`** to the current file hash even when the node already had one (see `TestPinLinesRehashesFile`).
- **Moved nodes do not auto-repin**: a `lines_moved` verdict reports `old_lines`, `new_lines`, and `matches` but leaves `pinned_lines` untouched — the user must re-pin.
- **Backfill is conservative**: `upgrade_hashes=True` only backfills when the whole-file `source_hash` still matches. If the file has changed, no `pinned_lines_hash` is stored and the whole file decides (`content_changed`).
- **Git-path fresh parity**: for legacy pins, the git path may only record `pinned_lines_hash` when the pinned text at `pinned_sha` hashes to the currently stored value — which is exactly when the hash path also says `fresh`. It leaves nothing stored (and reports `content_changed`) otherwise.
- **`bumped` semantics**: `bumped` counts nodes whose `pinned_sha` advanced; non-backfilled paths return `bumped == 0`.
- **Trailing newline handling**: an added final newline alone is `fresh` (it does not register as a change to the pinned range).

## Error Handling

- **`pin_lines` validation**: raises `ValueError` for ranges past EOF; tests assert the message and that metadata is untouched (`test_pin_past_the_end_is_refused`).
- **CLI translation**: `run_cli("pin-lines", ..., "10", "11")` returns `code == 1` and `"outside" in err` — this exercises the CLI's conversion of the `ValueError` into a non-zero exit with a friendly message.
- **Encoding failures are swallowed into a safe fallback**: reading binary or non-UTF8 content does not raise — the code simply declines to record a `pinned_lines_hash`, and `file_lines_changed_since` treats un-decodable diffs as "changed" (`test_file_lines_changed_since_on_a_binary_diff_says_changed`). A non-UTF8 diff in the git path does not crash (`test_non_utf8_diff_does_not_crash_git_path`).
- **Short/empty slice after truncation**: if a file has shrunk so the pinned range now hashes an empty/absence slice, that is explicitly **not** treated as fresh (`test_short_slice_lines_hash_is_not_fresh` forces `sha256("")` and expects `content_changed`).
- **Ambiguous move detection is not silent**: rather than raising, ambiguity is surfaced via `matches > 1`, and the nearest occurrence is selected.

## Topics to Explore

- [file] `reasons/check_stale.py` — The module under test; dispatch between hash mode and git-aware mode lives here.
- [function] `reasons/check_stale.py:map_lines_through_hunks` — Pure line-mapping algorithm whose semantics the `TestMapLinesThroughHunks` parametrization directly documents.
- [function] `reasons/check_stale.py:check_stale` — Main entry point; encodes backfill, `bumped`/`upgraded`, and reason-string contracts asserted throughout this file.
- [file] `tests/test_check_stale.py` — Sibling test suite for whole-file staleness, providing the baseline behavior this file extends to line granularity.
- [general] `pin-lines-cli-surface` — How `run_cli("pin-lines"/"hash-sources"/"check-stale")` wires into `reasons/cli.py` and reports stale/moved/fresh counts.

## Beliefs

- `pinned-lines-hash-requires-decodable-text` — A node receives `pinned_lines_hash` only when the source file is valid UTF-8 text; binary or non-UTF8 files never get one.
- `pin-lines-rejects-out-of-range` — `pin_lines` raises `ValueError` for a range past the end of the file and leaves node metadata unchanged.
- `moved-verdict-preserves-pin` — A `lines_moved` verdict reports the new mapped range but does not update `pinned_lines`; the user must re-pin explicitly.
- `git-path-backfills-only-on-match` — In `git_aware=True` mode, `pinned_lines_hash` is stored only when the pinned text at `pinned_sha` matches the currently stored hash; otherwise nothing is stored and the whole file decides.
- `hash-and-git-paths-agree-on-fresh` — For every edit in `EDITS`, both detection paths produce `fresh` under exactly the same conditions (asserted by `test_git_path_without_lines_hash_agrees_on_fresh_only`).
- `binary-conversion-drops-lines-hash` — Forced `hash_sources` on a file that has become binary removes an existing `pinned_lines_hash`.
