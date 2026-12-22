---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Investigate whether `metadata["supersedes"]` and `metadata["superseded_by"]` are checked for consistency anywhere (this function trusts them but never validates them).

## Short Answer

No — nothing in the codebase validates the consistency between `metadata["supersedes"]` and `metadata["superseded_by"]`. The pairing is maintained *by convention* in exactly one place (`Network.supersede()` in `reasons/network.py`), at least one other path writes `superseded_by` directly without going through it, and every consumer — including `supersede()` itself — trusts the fields blindly. Assuming the function you're auditing is `Network.supersede()` (the only function observed touching both keys), the answer is global: no validator exists anywhere.

## The Evidence

### 1. Targeted searches come back empty

Two greps cut against the existence of any validation:

- `supersedes.*superseded_by|superseded_by.*supersedes` — **0 matches**. No line in the repo holds both keys, so there is no inline cross-check. Caveat: this is a single-line regex, so it can't rule out a *multi-line* comparison inside a function — but note that `supersede()` itself touches both keys on different lines (456 vs. 477), which is exactly why this grep alone isn't conclusive.
- `consisten|mismatch|valid` — **0 matches**. Nothing — no function, error message, log line, or test — uses the vocabulary of consistency checking. Zero hits for even "valid" repo-wide is unusual enough that I'd confirm search scope with a manual pass, but combined with the first grep it's strong evidence.

Also relevant: `reasons/metadata.py` is only about *project-level* export meta (`build_meta()` produces `schema_version`, `project_name`, `node_count`, etc.). There is no schema or validation home for the node-level supersedes pair anywhere in the metadata layer.

### 2. Where consistency is maintained — by construction, not by checking

`Network.supersede()` (`reasons/network.py:429`) is the single writer that updates both directions:

- Line 477: `target_node.metadata["superseded_by"] = new_id`
- Lines 489–490: reads the replacement node's `supersedes` list and appends `old_id` if absent

So *if* every mutation flows through this method, the invariant "`old.superseded_by == new` ⟺ `old ∈ new.supersedes`" holds. But that's discipline, not enforcement — the method never asserts the invariant on entry. The closest thing to a check is the idempotency log at lines 484–487 (`"superseded by {new_id} (unchanged)"`), which detects a repeat supersede, not a broken pairing.

Note the docstring (line 430): supersession is implemented "using the outlist mechanism" — truth-value propagation goes through justification outlists. The `supersedes`/`superseded_by` pair is *separate bookkeeping* on top of that. A corrupted pairing therefore won't break truth maintenance, but it will corrupt provenance display and (worse) transitive propagation.

### 3. Paths that can silently break the pairing

- **Markdown import writes one side directly.** `reasons/import_beliefs.py` parses `- Superseded by: X` lines (118–119) and copies them verbatim into metadata (253–254), with the claim template defaulting `superseded_by` to `""` (line 92). It never checks that `X` exists in the network, and it never touches `X`'s `supersedes` list — it *can't*, because it doesn't parse a `Supersedes:` field at all.
- **The markdown round-trip looks asymmetric.** The exporter emits `- Superseded by:` (`reasons/export_markdown.py:108–109`) and, in the observed matches, nothing emits `supersedes`. Combined with the importer only parsing `superseded_by`, a `supersedes` list does not survive an export→import cycle — you get one-sided references (A points at B; B doesn't list A).

### 4. Consumers that trust the fields

| Location | What it does |
|---|---|
| `reasons/network.py:456` | `supersede(..., transitive=True)` walks `metadata.get("supersedes", [])` to find ancestors — a stale or one-sided list silently changes propagation |
| `reasons/compact.py:103–104` | Renders `(superseded by: X)` — no existence check |
| `reasons/export_markdown.py:108–109` | Emits `- Superseded by: X` unconditionally |
| `reasons/mcp_server.py:191–194, 346` | `what_if` supersede simulation and `propose_supersede` — thin wrappers over the same unvalidated state; proposals are stored (line 275) without pair validation |

### 5. Tests don't cover it

`tests/test_metadata.py` and `tests/test_metadata_extended.py` exhaustively cover *project-level* meta (schema_version, project_name, created_at, node_count, round-trips) but never the node-level supersession fields. Per the grep above, no test anywhere mentions consistency or validation terminology.

## Verdict

The invariant is real but unenforced: one writer maintains it, at least two paths can break it (markdown import; hand-edited metadata), and zero code detects a break. If `supersede()` receives a network where the pair disagrees, it will propagate the inconsistency — including transitively — without raising an error.

## What the Observations Can't Establish

- The full body of `Network.supersede()` — we see fragments (lines 429–490) but not the middle of the function, so an internal existence check for `new_id` can't be fully ruled out. The visible code strongly suggests there is none.
- Only a sample of the 241 `supersed*` matches was shown; a dedicated test file or validator could hide in the unshown ~200 (though the zero-hit greps argue against it).
- Whether JSON import round-trips both fields symmetrically (JSON export likely serializes the full metadata dict, so probably fine — unconfirmed).
- Whether `retract_node` cleans up references to a retracted node, i.e., whether dangling `superseded_by` pointers can exist after retraction.

## Topics to Explore

- [function] `reasons/network.py:supersede` — Read the full method body to confirm there's no internal consistency assertion and to see exactly how `transitive=True` walks `supersedes` at line 456; this is the single writer maintaining the invariant.
- [file] `reasons/import_beliefs.py` — The markdown importer writes `superseded_by` straight from parsed text (lines 118–119, 253–254) without existence or reverse-link checks — the primary path that can break the pairing.
- [file] `reasons/export_markdown.py` — Verify whether the exporter ever emits the `supersedes` list or only `Superseded by:` (line 109); this determines whether the markdown round-trip is lossy for supersession data.
- [general] `retraction-cleanup` — Whether retracting a node removes it from other nodes' `supersedes` lists and clears dangling `superseded_by` pointers.
- [function] `reasons/mcp_server.py:propose_supersede` — How supersede proposals are stored and later applied; whether application re-runs `Network.supersede` or writes metadata directly.

## Beliefs

- `no-supersession-consistency-validation-exists` — Repo-wide greps find zero lines referencing both `supersedes` and `superseded_by` and zero occurrences of "consisten", "mismatch", or "valid"; no code validates the pairing.
- `supersede-writes-both-directions` — `Network.supersede()` (`reasons/network.py:429`) is the only writer that updates both fields together: `superseded_by` on the target (line 477) and `old_id` appended to the replacement's `supersedes` list (lines 489–490).
- `markdown-import-bypasses-supersede` — `reasons/import_beliefs.py` populates `superseded_by` directly from parsed markdown (lines 118–119, 253–254) without checking that the referenced node exists or updating its `supersedes` list.
- `transitive-supersede-trusts-supersedes-lists` — With `transitive=True`, `supersede()` propagates along `metadata.get("supersedes", [])` (`reasons/network.py:456`), so a one-sided or stale list silently changes propagation.
- `supersession-truth-uses-outlist-not-metadata` — Supersession's effect on truth values flows through the justification outlist mechanism (network.py:430 docstring), so the `supersedes`/`superseded_by` pair is bookkeeping metadata whose corruption affects provenance display and transitive walks, not truth maintenance.
