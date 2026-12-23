---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Function: cmd_defeat_with_scope in reasons/cli.py

# `cmd_defeat_with_scope` — Explanation

## 1. Purpose

This is the CLI handler for `reasons defeat-with-scope`. In this truth-maintenance system, a node's *justification* can be defeated by attaching a **defeater** to its outlist — a graph-native alternative to a string-annotated retraction. Whereas the sibling command `defeat-justification` takes a free-text `reason` and creates a bare defeater, `defeat-with-scope` constructs a defeater that is **grounded in evidence**: a set of "scope beliefs" become the defeater's antecedents (per the parser help: *"Defeat a justification with scope beliefs as antecedents"*), plus a `missing_property` describing what the target's justification failed to establish.

This exists so that defeats are auditable, traceable, and themselves attackable — the defeater is a real node in the graph resting on real beliefs, not just metadata. It's the manual entry point for what the `review-beliefs --auto-defeat` pipeline does programmatically (that path calls `api.defeat_with_scope` directly, bypassing this handler).

Per the module docstring, it follows the file's pattern: a thin wrapper that validates input, calls an `api` function, and formats the result dict for the terminal.

## 2. Contract

**Preconditions**
- The backend must be SQLite: `args.pg` is falsy **and** `REASONS_PG_CONNINFO` is unset. Checked first, before any file I/O.
- `args.scope_file` must point to an existing, UTF-8-decodable file containing a top-level **JSON object** (not an array — see Error Handling).
- That object must contain non-empty (truthy) `scope_findings` and `missing_property` keys.
- `args.justification_index` must be a valid 0-based index into the target node's justifications (enforced downstream by the api).

**Postconditions**
- On success: the database has been mutated by `api.defeat_with_scope` (defeater created/linked, truth values re-propagated), a human-readable summary is on stdout, and the process exits 0.
- On handled failure: a single `Error: ...` line on stderr, nothing on stdout, exit code 1.

**Invariants**
- Guard ordering is fixed: PG check → file existence → JSON parse → field validation → api call → rendering. Each check short-circuits with `exit(1)`.
- CLI `--reason-type` always wins over the scope file's `defeat_reason_type` (short-circuit `or`).
- The target node's own status change is always reported separately from the dependent cascade count.

## 3. Parameters

The function receives an argparse `Namespace` built by `main()`:

| Attribute | CLI source | Type | Notes / edge cases |
|---|---|---|---|
| `pg` | `--pg` (top-level) | `str \| None` | Accessed via `getattr` defensively; triggers the SQLite-only guard. Also checked via `os.environ["REASONS_PG_CONNINFO"]`. |
| `scope_file` | `--scope-file` (required) | path `str` | Must exist. Only truthiness of the extracted fields is validated — no schema check on `scope_findings`. |
| `node_id` | positional | `str` | Target node. Nonexistent node → `KeyError` from the api layer. |
| `justification_index` | positional | `int` | 0-based. Out-of-range → `IndexError` from the api layer. |
| `type` | `--type` | `None` or one of `invalid-inference`, `over-generalizes`, `duplicate-of`, `superseded-by` | Defaults to `"invalid-inference"` via `args.type or "invalid-inference"`. |
| `reason_type` | `--reason-type` (dest=`reason_type`) | `None` or one of 7 failure-mode choices | Falls back to the file's `defeat_reason_type`, then `""`. |
| `defeater_id` | `--defeater-id` | `str \| None` | Custom defeater node ID; passed through as `None` if absent. |
| `db` | `--db` (top-level) | path `str` | Defaults to `api.DEFAULT_DB`. Passed as `db_path`, **not** through `_backend_kwargs`. |

**Scope file schema** (validated here only for non-emptiness; the real schema lives in the api layer):

```json
{
  "scope_findings": ["..."],       // required, must be truthy
  "missing_property": "...",       // required, must be truthy
  "defeat_reason_type": "scope-mismatch"  // optional; used only if --reason-type absent
}
```

The field names exactly match the per-result fields in `review-beliefs` JSON reports (`scope_findings`, `missing_property`, `defeat_reason_type`), which is the likely origin of these files.

**Assumptions not enforced by the type system:**
- The top-level JSON value is a dict — a JSON array causes `data.get(...)` to raise an uncaught `AttributeError`.
- `scope_findings` is a list of finding objects the api understands; a truthy string or dict passes this function's validation and fails (or misbehaves) deeper in the stack.
- `missing_property` is a string; any truthy JSON value passes.
- When called outside argparse (e.g., tests building a hand-rolled `Namespace`), `pg`, `reason_type`, and `defeater_id` may be absent — hence the `getattr` defaults.

## 4. Return Value

The function returns `None` — it either prints and falls off the end (exit 0) or calls `sys.exit(1)`. There is no machine-readable output mode (no `--format json`, unlike `check-quotes` or `status`).

It **consumes** a result dict from `api.defeat_with_scope` with this contract:

| Key | Access | Meaning |
|---|---|---|
| `justification_index`, `node_id`, `defeater_type`, `defeater_id`, `scope_belief_ids`, `changed` | `result[...]` (required) | A missing key here would raise `KeyError` **after** the try block — uncaught. |
| `defeat_reason_type` | `result.get(..., '')` (optional) | Only defensively-accessed key. |

`changed` is a list of node IDs whose truth values changed; `scope_belief_ids` are the belief IDs backing the defeater.

## 5. Algorithm

1. **SQLite-only guard**: if `--pg` was passed or `REASONS_PG_CONNINFO` is set, print to stderr and `exit(1)`. This duplicates `_require_sqlite` inline (as `cmd_defeat_justification` also does) rather than calling the helper.
2. **Local import**: `import json as json_mod` — redundant, since `json` is already imported at module level. A copy-paste wart; `json.loads` would work identically.
3. **File check**: `Path(args.scope_file).exists()` — missing file → error, exit 1. (Note the TOCTOU gap: the file could vanish between `exists()` and `read_text()`.)
4. **Parse**: `json_mod.loads(scope_path.read_text())`. This is **outside** the try block — malformed JSON escapes the graceful error path (see §7).
5. **Extract with defaults**: `scope_findings` defaults to `[]`, `missing_property` to `""`.
6. **Validate truthiness**: empty `scope_findings` → error + exit; then empty `missing_property` → error + exit. Only the *first* failing check is reported — no error aggregation.
7. **Resolve `reason_type`**: CLI flag (`getattr` for robustness) `or` file's `defeat_reason_type` `or` `""`.
8. **Call the api**: `api.defeat_with_scope(node_id, justification_index, scope_findings, missing_property, defeater_type=..., defeater_id=..., defeat_reason_type=..., db_path=args.db)`. Note it passes `db_path` directly, never `_backend_kwargs(args)` — consistent with the PG guard.
9. **Render**:
   - Header: `Defeated justification {index} of {node_id}`.
   - Defeater line: `Defeater: {id} ({label})` where `label` is `"{type}, {reason_type}"` if a reason type exists, else just the type.
   - Scope beliefs: count plus one bullet line per ID.
   - Cascade: split `changed` into the target (`"{node_id} went OUT"`) vs. the rest (`"Cascade: N dependent belief(s) affected"`). The local variable `went_out` is a misnomer — it holds *all* changed IDs excluding the target, regardless of direction, and the message says "affected", not "went OUT".

## 6. Side Effects

- **Database mutation** (via the api): creates/links the defeater node whose antecedents are the scope beliefs, adds it to the target justification's outlist, and re-propagates truth values — the `changed` list and downstream dependents are the observable evidence of the cascade.
- **Process**: terminates with `sys.exit(1)` on every handled error path.
- **I/O**: reads the scope file (read-only — it is never modified); writes to stdout (results) and stderr (errors).
- **No global state**: the function is side-effect-free with respect to Python-level state apart from the local `json_mod` import (which mutates `sys.modules` only trivially).

## 7. Error Handling

**Handled gracefully** (stderr + exit 1):

| Condition | Where caught |
|---|---|
| PG backend requested | inline guard, before any I/O |
| Scope file missing | `exists()` check |
| `scope_findings` absent/empty | truthiness check |
| `missing_property` absent/empty | truthiness check |
| `KeyError` (unknown node), `ValueError` (invalid arguments), `IndexError` (bad justification index) | `except` around the api call |

**Unhandled** (raw traceback, non-zero exit via exception):

- `json.JSONDecodeError` — a subclass of `ValueError`, so it *would* have been caught, but `loads()` sits outside the try block. This is the sharpest edge in the function.
- `AttributeError` — top-level JSON is an array/scalar, so `data.get` fails.
- `UnicodeDecodeError` — non-UTF-8 scope file.
- `OSError` family beyond the pre-checked non-existence (permissions, file deleted between check and read).
- Any api exception outside `{KeyError, ValueError, IndexError}` (e.g., a `sqlite3.DatabaseError` from a corrupt DB).
- `KeyError` from a malformed *result* dict, since rendering happens after the try block.

The practical consequence: users who hand-edit a scope file and introduce a JSON syntax error get a stack trace instead of the one-line error every other failure mode produces.

## 8. Usage Patterns

Dispatched from `main()`'s `commands` dict (`"defeat-with-scope": cmd_defeat_with_scope`) as `commands[args.command](args)` — the standard registration pattern for all ~90 commands in this file.

```
reasons defeat-with-scope my-node 0 \
    --scope-file scope.json \
    --type over-generalizes \
    --reason-type scope-mismatch \
    --defeater-id defeater-my-node-scope
```

Caller obligations:
- Author the scope file first; it must be a JSON object with non-empty `scope_findings` and `missing_property`. A natural source is a single entry from a `review-beliefs` JSON report in `reviews/`.
- Run against SQLite only — this is one of the commands with no PostgreSQL implementation.
- Know the justification index (from `reasons show <node>` output).
- Exit code is the only machine-readable signal: 0 = applied, 1 = any handled failure.

Programmatic callers (notably `tests/test_cli.py`) may construct a `Namespace` by hand; the `getattr` calls on `pg`, `reason_type`, and `defeater_id` exist to tolerate such partial namespaces.

## 9. Dependencies

- **stdlib**: `os` (env var), `sys` (stderr/exit), `pathlib.Path`, `json` (re-imported locally as `json_mod`).
- **`reasons.api`**: `api.defeat_with_scope` does all real work; `api.DEFAULT_DB` supplies the `--db` default (set in `main()`).
- **argparse contract**: relies on `main()` having registered the subparser with `dest="reason_type"` for `--reason-type`.
- **Transitive**: the SQLite persistence layer and the TMS propagation engine (outlists, IN/OUT cascades) behind the api.

---

## Topics to Explore

- [function] `reasons/api.py:defeat_with_scope` — The real implementation: how `scope_findings` become `scope_belief_ids`, how the defeater is attached to the justification's outlist, and how the cascade is computed and returned in `changed`.
- [function] `reasons/cli.py:cmd_defeat_justification` — The sibling command that creates a bare, text-reasoned defeater; comparing the two shows exactly what "with scope" adds and how much rendering logic they share.
- [function] `reasons/cli.py:cmd_review_beliefs` — The `--auto-defeat` path calls `api.defeat_with_scope` directly, revealing where the scope-file field names (`scope_findings`, `missing_property`, `defeat_reason_type`) originate.
- [file] `tests/test_cli.py` — Existing coverage of this command's error paths (PG guard, missing file, empty fields) and stdout formatting.
- [general] `truth-maintenance-outlists` — How defeaters block justifications via outlists, why IN/OUT cascades happen, and how this differs from hard retraction (`retract`) — the conceptual foundation for this command.

## Beliefs

- `defeat-with-scope-requires-sqlite-backend` — The command exits 1 before any file I/O when `--pg` or `REASONS_PG_CONNINFO` is set; there is no PostgreSQL implementation.
- `cli-reason-type-overrides-scope-file-reason-type` — A `--reason-type` value on the command line takes precedence over the scope file's `defeat_reason_type` key, which itself defaults to empty string.
- `scope-file-json-parse-errors-are-uncaught` — Malformed JSON in the scope file raises an uncaught `json.JSONDecodeError` traceback because `loads()` executes outside the `try/except` that only wraps the api call.
- `defeat-with-scope-passes-db-path-directly` — Unlike commands using `_backend_kwargs(args)`, this handler passes only `db_path=args.db` to the api, never `pg_conninfo` or `domain_id`.
- `defeat-result-requires-scope-belief-ids` — The rendering code requires `scope_belief_ids` and `changed` keys in the api result dict; `defeat_reason_type` is the only key accessed defensively via `.get`.
