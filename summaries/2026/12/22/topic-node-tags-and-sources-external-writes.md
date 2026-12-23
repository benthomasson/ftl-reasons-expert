---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Trace `add_tags`/`add_source` and verify whether `save()`’s snapshot-and-restore behavior matches the intended delete semantics.

# Tracing `add_tags` / `add_source` and the `save()` Snapshot Question

Short version: **the trace dead-ends almost immediately, and the verification cannot be completed as posed.** The observations surface the entry points and a substantial snapshot pipeline, but the three things you need to compare — a `save()` implementation, its restore behavior, and a statement of intended delete semantics — are all missing. Here's what the evidence does support, and where it runs out.

## 1. The entry points exist and are unique — but we only have their signatures

- **`add_tags`** — single definition at `reasons/api.py:1010`: `def add_tags(node_id: str, tags: list[str], db_path: str = DEFAULT_DB, ...)` (signature truncated in the observation).
- **`add_source`** — single definition at `reasons/api.py:1079`: `def add_source(node_id: str, source_ref: str, source_type: str = "", ...)`.

Both are module-level API functions keyed on `node_id` and parameterized by `db_path`, meaning they open their own SQLite connection rather than mutating an in-memory object — the write path must be inline SQL or a call into `reasons/storage.py` (which imports `sqlite3`, plus `Node`, `Justification`, `Nogood`, and `Network`).

**The trace stops here.** The observation tools captured only the `def` lines, not the bodies. We cannot see whether these functions write the node row directly, delegate to storage, or route through the proposal system. That last option is a live possibility: `tags_json` appears as a column on the **proposals** table (`reasons/api.py:6080, 6165, 6242, 6313`), so "tags" exist in at least two places, and which one `add_tags` touches is exactly what matters for the delete-semantics question.

## 2. There is no `save()` to inspect

The pattern search `def (save|delete|remove)` returned **zero matches**. Within the indexed corpus, no function or method begins with `save`, `delete`, or `remove` — which breaks the question's premise. Three explanations, in order of plausibility:

1. **Persistence uses different names or inline SQL.** Writes may be `UPDATE ... SET tags_json = ...` inline in `api.py` or in storage functions named `upsert`/`persist`/`store`.
2. **`save()` lives outside the search scope.** `reasons/storage.py` imports `Network` from `reasons/network.py`, which was never read; a `Network.save()` method there would be invisible to a scoped search.
3. **The search scope was narrower than assumed.** Note that the test-scope search for `add_tags|add_source|delete|snapshot` also returned 0, while the source search for `snapshot` returned 47 — those two results are only reconcilable if the searches ran over **disjoint corpora**. Every zero-result here means "zero in that scope," not "absent from the repo."

Don't be misled by `reasons_lib/storage.py`: it's a 3-line compatibility shim (`from reasons.storage import *`). The real storage layer is `reasons/storage.py`.

## 3. Every "snapshot" in the corpus belongs to the proposal subsystem

All 47 snapshot references map onto one pipeline:

| Concern | Location | What happens |
|---|---|---|
| Schema | `reasons/storage.py:132` | `snapshot_json TEXT DEFAULT '{}'` — a column on the **proposals** table, not nodes |
| Proposal creation ×3 | `api.py:6065/6080–6086`, `6149/6165–6170`, `6296/6313–6319` | Build a `snapshot` dict, `json.dumps(snapshot)` into INSERT (a fourth write site at 6242) |
| Proposal detail | `api.py:6399–6427` | `"snapshot": json.loads(row[11])` |
| Resolve/apply | `api.py:6461–6560` | Load `snapshot_json` → `proposed_config = snapshot` (6511) → **drift checks** (6534–6541, repeated 6555–6558) |

There's also a second, unrelated snapshot concept in `reasons/pubsub.py` (lines 8, 24, 94): before/after truth-value snapshots diffed to produce `ChangeEvent`s. Notably, the pubsub layer "sees before/after snapshots, not which operation triggered the change" — so it can't even tell you whether a change came from `add_tags`, a proposal apply, or a delete. Any discussion of "snapshots" here must disambiguate proposal snapshots from pubsub diff snapshots.

## 4. Is the observed behavior "snapshot-and-restore"? No — it's "refuse-on-drift"

The only snapshot-restore-adjacent code visible implements **optimistic concurrency**:

1. At proposal time, record the node's `truth_value` and `text_hash` into `snapshot_json`.
2. At apply time, treat the snapshot as the *proposed new configuration* (`proposed_config = snapshot`, `api.py:6511`).
3. Require the live node to still match the snapshot's recorded state (`6534–6541`, `6555–6558`); on mismatch, fail with `"Truth value drifted: was ..."`.

What is **not** anywhere in the matches:

- No code writes `snapshot_json` *back into* the nodes table. The snapshot is a **precondition record plus proposed state**, not an undo image.
- No `DELETE FROM`, no tombstone column, no restore function, no `def delete`.

## 5. Verdict

**Unverifiable as posed — and the partial evidence suggests a semantics gap:**

- If "save()'s snapshot-and-restore" means the proposal apply path (the only snapshot machinery that exists), the actual contract is *check-preconditions-then-apply*, not *apply-then-restore*. It protects an operation from hitting a drifted node, but it implements no rollback.
- If the intended delete semantics is "a failed/rejected delete leaves the node untouched," refuse-on-drift satisfies it only by never mutating — not by restoring.
- If the intended semantics is "soft delete, restorable from the proposal snapshot," nothing in the matches ever restores from `snapshot_json` — a likely mismatch.
- The arbiter is missing entirely: the docs scope has **zero** matches for `delete|snapshot|restore`, and the test scope has **zero** matches for `add_tags|add_source|delete|snapshot`. Intended delete semantics are neither documented nor tested where the searches looked.

## 6. What's missing to finish the trace

1. The bodies of `add_tags` (`api.py:1010`–~1078) and `add_source` (`api.py:1079`+).
2. The actual persist/delete code: `reasons/storage.py` internals and `reasons/network.py` (home of the `Network` class), especially any `DELETE FROM` statements the `def`-name search couldn't catch.
3. The function names owning `api.py:6065`, `6149`, and `6296` — three proposal-creation sites, one of which may be the delete-proposal creator whose semantics you're verifying.
4. Confirmation of the search scopes behind the three zero-result searches.

---

## Topics to Explore

- [function] `reasons/api.py:add_tags` — Read the body from line 1010 to see whether tags are written directly to the node row or routed through the proposal system, and whether any snapshot is taken before writing.
- [function] `reasons/api.py:add_source` — Same question at line 1079; also check how `source_type=""` is stored and whether sources are append-only or replace-on-save.
- [file] `reasons/storage.py` — The real SQLite layer behind the `reasons_lib` shim; search it for `DELETE FROM`, transaction helpers, and persist routines with names the `def (save|delete|remove)` search would have missed.
- [general] `proposal-apply-flow` — The `api.py` region 6065–6560: three proposal-creation sites plus the resolve path that loads `snapshot_json`, applies it as `proposed_config`, and drift-checks; identify the owning functions and whether any failure path restores node state.
- [general] `delete-semantics-spec` — The searched docs and tests contain no mention of delete/snapshot/restore; find the actual statement of intended delete behavior (README, design notes, git history) so the verification has a target.

## Beliefs

- `no-save-delete-remove-definitions` — In the indexed corpus, no function or method definition begins with `save`, `delete`, or `remove`, so the `save()` referenced in the task has no locatable definition.
- `proposals-table-contains-snapshot-json` — `snapshot_json` is a column on the proposals table (`reasons/storage.py:132`), and every snapshot reference in `reasons/api.py` (lines 6065–6560) belongs to the proposal create/detail/resolve flow, not to node persistence.
- `snapshot-drift-check-prevents-apply` — Proposal application compares the snapshot's recorded `truth_value`/`text_hash` against the live node (`api.py:6534–6541`, `6555–6558`) and aborts with a "Truth value drifted" error on mismatch — refuse-on-drift, not restore-on-failure.
- `reasons-lib-storage-re-exports-reasons-storage` — `reasons_lib/storage.py` is a three-line shim (`from reasons.storage import *`); the actual SQLite storage implementation lives in `reasons/storage.py`.
- `searched-tests-and-docs-omit-delete-semantics` — The test scope contains zero matches for `add_tags|add_source|delete|snapshot` and the docs scope zero for `delete|snapshot|restore`, so intended delete semantics are neither documented nor covered in those scopes.
