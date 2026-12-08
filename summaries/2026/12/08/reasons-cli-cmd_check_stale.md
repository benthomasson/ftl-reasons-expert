---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-08
---

# Function: cmd_check_stale in reasons/cli.py

## `cmd_check_stale` — Explanation

### 1. Purpose

`cmd_check_stale` is the CLI handler for the `reasons check-stale` subcommand. It asks `reasons.api.check_stale()` to scan every IN belief that has a source file, determine whether the source is still fresh, and then formats the result dict into a human-readable terminal report. Because the freshness check is the mechanism behind "did this belief's evidence go stale?", this function is the primary way users see source drift and the primary way CI can gate on it (via the exit code).

Its printed report groups problems into four buckets that the API already distinguishes:

- **Upgrades/bumps/backfills** — housekeeping the API may have done (hash length upgrades, pinned-SHA auto-bump, line-hash backfill).
- **STALE / DELETED** — real drift.
- **MOVED** — text is unchanged but the pinned line range shifted.
- **Truncated hashes** — the node has a short hash that can't be reliably compared yet.

The function exists (rather than putting presentation into `api.check_stale`) because the CLI module is explicitly documented as a thin formatting layer.

### 2. Contract

**Preconditions**

- `args` is the argparse namespace produced by the `check-stale` sub-parser in `main()`. In particular:
  - `args.upgrade_hashes` **must exist** — this code reads it directly (no `getattr` fallback), and it's only set because `main()` adds `--upgrade-hashes` with `action="store_true"`. A namespace without that attribute would raise `AttributeError` immediately.
  - `args.git` is read defensively via `getattr(args, "git", False)`, so it is safe to omit.
  - `args.db` exists when running against SQLite; `args.pg` / `args.domain_id` (or env vars) exist when running against PostgreSQL — see `_backend_kwargs`.
- `api.check_stale` is importable and callable with `upgrade_hashes=bool`, `git_aware=bool`, and the backend kwargs.

**Postconditions**

- Terminal output has been written (stdout for the report; nothing on stderr in this function).
- If `--upgrade-hashes` (or `--git`) caused DB mutations in the API, those mutations are already committed by the time this function returns or exits.
- The process exits with code `1` **iff** `result["stale"]` contained at least one item whose `reason != "truncated_hash"`. Otherwise it falls off the end with code 0 (even if `moved` is non-empty).

**Invariants the function assumes but does not enforce**

- `result` always has `checked`, `stale`, `moved` keys. (`upgraded`, `sha_bumped`, `lines_backfilled`, `lines_unhashed` are optional via `.get`.)
- Every `stale` item has `node_id` and `source`; non-`source_deleted` items also have `old_hash` and `new_hash`.
- Every `moved` item has `node_id`, `source`, `old_lines`, and `new_lines`, where `new_lines` is a string of the form `"<start>-<end>"`.
- `moved` items may have `matches` (int, default 1) and `pinned_lines` (optional).
- `result["checked"]` is the total number of nodes that had a source and were eligible for the check — *not* `len(stale) + len(moved) + fresh`, because truncated-hash entries are dropped from the summary arithmetic (see §5).

### 3. Parameters

| Name | Meaning | Type / shape |
|------|---------|--------------|
| `args` | The argparse `Namespace` for `check-stale`. | Namespace |
| `args.upgrade_hashes` | Read directly. When `True`, tells the API to (a) rewrite truncated hashes to full length and (b) store a lines-hash for line-pinned nodes whose file is unchanged. | `bool` (must be present) |
| `args.git` | Read via `getattr(..., False)`. When `True`, tells the API to resolve staleness against the pinned git SHA instead of reading the working tree. | `bool` (optional) |
| `**_backend_kwargs(args)` | Splits into either `db_path=args.db` (SQLite) or `pg_conninfo=..., domain_id=...` (PostgreSQL). The helper can call `sys.exit(1)` itself if `--pg` is given without `--domain-id` / `--project-id` / env var. | dict |

Edge cases worth noting:

- If the user runs `check-stale` with `--pg` but no `--domain-id`, `_backend_kwargs` exits `1` *before* `api.check_stale` is ever called — so this function assumes `_backend_kwargs(args)` returns successfully.
- `args.upgrade_hashes` has no default here. If someone builds a Namespace manually (as in tests) they must set it or the call raises `AttributeError` in the `api.check_stale` arguments expression.

### 4. Return Value

The function returns `None` implicitly on the "all fresh" path (after `print(...); return`).

It terminates the process with `SystemExit(1)` when any non-truncated stale item exists — which argparse's dispatcher in `main()` does not catch, so this is the actual way the CLI signals failure to a shell.

There is **no return value** for the caller to inspect; the only observable effects are stdout and the exit code. Callers are expected to be a shell, a CI job, or `argparse`'s dispatch — all of which read exit code, not a Python return.

### 5. Algorithm

1. **Invoke the API**
   ```python
   result = api.check_stale(
       upgrade_hashes=args.upgrade_hashes,
       git_aware=getattr(args, "git", False),
       **_backend_kwargs(args),
   )
   ```
   All real logic (file reads, hashing, git). Any DB mutations that `--upgrade-hashes` / `--git` trigger happen here.

2. **Emit housekeeping messages** (only if the corresponding count is truthy):
   - `upgraded` — "Upgraded N truncated hash(es) to full length."
   - `sha_bumped` — "Auto-bumped N pinned SHA(s) (content unchanged)."
   - `lines_backfilled` — "Stored N pinned-lines hash(es)."
   - `lines_unhashed` — a multi-line NOTE explaining that line-pinned nodes without a lines-hash are being compared against the whole file, plus guidance to run `--upgrade-hashes` or `--git`.

3. **All-fresh short circuit**
   ```python
   moved = result.get("moved", [])
   if not result["stale"] and not moved:
       print(f"All {result['checked']} nodes with sources are fresh.")
       return
   ```
   Note the condition uses **`result["stale"]` including truncated entries**, so a run where the only "stale" entries are truncated hashes will *not* take this path — it will fall through, print a truncated warning, and produce a "N fresh, 0 stale" summary.

4. **Split stale into truncated vs. real stale**
   ```python
   truncated = [i for i in result["stale"] if i.get("reason") == "truncated_hash"]
   stale     = [i for i in result["stale"] if i.get("reason") != "truncated_hash"]
   ```
   Truncated hashes are treated as a housekeeping warning, not as a "stale belief", so they are deliberately removed from the loop and from the exit-code trigger.

5. **Print real stale items, one block each**
   - `reason == "source_deleted"` → two lines: `DELETED  <node_id>` and `source: <source>`.
   - Otherwise → `STALE  <node_id>`, `source: <source>`, optionally `lines: <pinned_lines> (text changed)` when `pinned_lines` is present, and `hash: <old_hash> -> <new_hash>`.
   - A blank line is printed after each item for readability.

6. **Print moved items, one block each**
   ```python
   start, end = item["new_lines"].split("-")
   ```
   The `new_lines` string is assumed to be exactly `"<start>-<end>"` — no validation, no fallback if the format differs (a `ValueError` would escape). Each block:
   - `MOVED  <node_id>`
   - `source: <source>`
   - `lines: <old_lines> -> <new_lines> (text unchanged)`
   - if `matches > 1`: `text found in N places; nearest shown`
   - a ready-to-paste re-pin command: `re-pin: reasons pin-lines <node_id> <start> <end>`
   - blank line.

7. **Warn about truncated hashes** (after moved, before the summary):
   ```
   WARNING: N node(s) have truncated hashes.
     Run 'reasons check-stale --upgrade-hashes' to upgrade them.
   ```

8. **Print summary**
   ```python
   fresh = result["checked"] - len(stale) - len(moved)
   ```
   Note: `fresh` subtracts only `stale` and `moved`. Any entries in `truncated` are therefore counted inside `fresh`. This is an intentional-ish quirk (truncated hashes don't *prove* staleness), but it means the "N fresh" number can overstate freshness whenever truncated-hash items exist.

   Two summary forms:
   - With `moved`: `"{fresh} fresh, {N} moved, {M} stale (of {checked} checked)"`
   - Without `moved`: `"{fresh} fresh, {M} stale (of {checked} checked)"`

9. **Set exit code**
   ```python
   if stale:
       sys.exit(1)
   ```
   Only **non-truncated** staleness causes a non-zero exit. Moved nodes and truncated-hash warnings do **not** fail the command — that's the sanity check CI jobs care about.

### 6. Side Effects

- **Subprocess / filesystem**: reading source files and git data happens inside `api.check_stale`. This function itself does no file I/O.
- **Database mutations**: `api.check_stale` may upgrade truncated hashes, bump `pinned_sha`, and backfill `lines_hash` when the flags select those paths. This module adds nothing that prevents those writes.
- **stdout**: all report output.
- **stderr**: only via `_backend_kwargs` if the Postgres configuration is incomplete — the function body here never writes to stderr.
- **Process termination**: `sys.exit(1)` on real staleness.
- **Interactive terminals only**: since it's CLI output, calling this programmatically will spew to stdout; it's not designed to be imported as a library.

### 7. Error Handling

- **No `try/except`** anywhere in the function body. Any exception raised by `api.check_stale` (e.g. `FileNotFoundError` for a source, `RuntimeError` from git, `KeyError` from a malformed source) propagates to `main()` and then to Python's default handler — traceback to stderr and exit code 1. So the function is deliberately not defensive; it trusts `api.check_stale` to normalize error states into `result` fields.
- **`_backend_kwargs`** can terminate early with `sys.exit(1)` and a stderr message when `--pg` is set without `--domain-id`, before this function's logic runs.
- **Attribute access on missing keys**:
  - `args.upgrade_hashes` — hard `AttributeError` risk if some non-standard caller builds `args` without that attribute.
  - `item["node_id"]`, `item["source"]`, `item["old_hash"]`, `item["new_hash"]`, `item["new_lines"]`, `item["old_lines"]` — hard `KeyError` if the API ever returns a partly-populated item.
  - `item["new_lines"].split("-")` — hard `ValueError` if the range isn't `start-end`.
- **`SystemExit(1)`** on real staleness is the *intended* error signal, not an exception path — CI treats it as a failure but the CLI prints a full report first.

### 8. Usage Patterns

Typical invocations:

- `reasons check-stale` — read-only report; exit 1 if any source drifted.
- `reasons check-stale --upgrade-hashes` — also silently upgrades truncated hashes and backfills missing lines-hashes when files are unchanged (mutates the DB on the "fresh" path).
- `reasons check-stale --git` — uses the pinned commit SHA to resolve the source (avoids false positives when the working tree is dirty but the pin is untouched).
- CI: run the command and gate on exit code; the printed `N fresh, M stale (of K checked)` line is the audit trail.

Caller obligations / gotchas:

- **Exit code 0 does not mean "no truncated hashes."** Truncated hashes only produce a warning, and `moved` nodes never fail the command. If a pipeline wants to fail on *any* source drift, it must also grep for `"MOVED"` or `"WARNING"` in stdout — the exit code alone is incomplete.
- **`--upgrade-hashes` mutates the DB even on success.** Anyone running `check-stale --upgrade-hashes` should know the command is not read-only.
- **The "N fresh" count can be wrong when truncated hashes exist.** If strict correctness of the summary matters, the raw `result` returned by `api.check_stale` should be inspected (or the code adjusted to subtract `len(truncated)`).
- **`args.upgrade_hashes` must exist.** Programmatic use (tests, other entry points) must set it; only `args.git` uses the safe `getattr`.

### 9. Dependencies

- **`reasons.api.check_stale`** — the actual workhorse; this function is a pure formatter around its result dict. (Located in `reasons/api.py`.)
- **`_backend_kwargs`** (same file) — resolves `--db` vs `--pg`/`--domain-id` backend selection.
- **`sys`** — for `sys.exit(1)`.
- **`os`** — indirect only, via `_backend_kwargs` reading `REASONS_PG_CONNINFO` / `REASONS_DOMAIN_ID` / `REASONS_PROJECT_ID`.
- **argparse** — via `main()` adding `--upgrade-hashes` and `--git` to the `check-stale` sub-parser.

### Assumptions the type system does not enforce

- `args` has an `upgrade_hashes` attribute — if it doesn't, this fails at the `api.check_stale` call site rather than at argument parsing.
- `result["stale"]` and `result["moved"]` are always present (they use `[...]`, not `.get`), while `upgraded` / `sha_bumped` / `lines_backfilled` / `lines_unhashed` are optional (they use `.get`). This asymmetry is deliberate: the API guarantees the containers but only returns counters when nonzero.
- `moved[i]["new_lines"]` is a plain `"<int>-<int>"` string, not a dict / tuple / `range`. A schema change on the API side would silently `ValueError` here.
- `moved[i]["matches"]` (if present) is a non-negative int; a return of `matches == 1` suppresses the "found in N places" line.

---

## Topics to Explore

- [function] `reasons/api.py:check_stale` — the real workhorse; you need to know exactly what `reason="truncated_hash"` means, how `moved` is computed, and whether it can return `moved` and `stale` simultaneously for the same node.
- [function] `reasons/cli.py:_backend_kwargs` — determines whether `--pg` or `--db` is used, and can `sys.exit(1)` before you ever reach the API; important for understanding backend-invariant behavior of this command.
- [file] `tests/test_cli.py` — shows how `cmd_check_stale` is exercised (including argparse namespaces that need `upgrade_hashes` set), and whether truncated-hash-only runs are expected to exit 0.
- [general] `check-stale-exit-semantics` — the fact that `moved` and `truncated_hash` do not trigger `exit(1)` while real `stale` does is a first-class design decision for CI; worth confirming with the maintainers whether any pipeline depends on the current behavior.
- [general] `truncated-hash-freshness-caveat` — the summary arithmetic treats `truncated_hash` entries as "fresh" (`fresh = checked - len(stale) - len(moved)`), which can overstate freshness; worth understanding before trusting the "N fresh" number.

## Beliefs

- `stale-exit-code-ignores-moved-and-truncated` — `cmd_check_stale` calls `sys.exit(1)` only when at least one entry in `result["stale"]` has a reason other than `truncated_hash`; `moved` entries and truncated-hash entries never fail the command.
- `fresh-count-includes-truncated-hashes` — `fresh = result["checked"] - len(stale) - len(moved)` is computed after `truncated_hash` entries were removed from `stale`, so truncated-hash nodes are counted as fresh in the summary line.
- `upgrade-hashes-flag-mutates-database` — Passing `--upgrade-hashes` (or `--git` for line-hash backfill) causes `api.check_stale` to write to the database even when the report ends up "all fresh".
- `upgrade-hashes-arg-required` — `cmd_check_stale` reads `args.upgrade_hashes` directly (not via `getattr`), so any programmatic caller that builds the namespace must set that attribute or the call fails with `AttributeError`.
- `check-stale-output-is-pin-lines-command` — For each `moved` item, `cmd_check_stale` prints a ready-to-paste `reasons pin-lines <node_id> <start> <end>` command, matching the CLI grammar defined in `main()`.
