---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: the fact that `moved` and `truncated_hash` do not trigger `exit(1)` while real `stale` does is a first-class design decision for CI; worth confirming with the maintainers whether any pipeline depends on the current behavior.

## The exit-code taxonomy of the stale check

Short version: this codebase deliberately separates "your evidence **text** changed" (fatal) from "your evidence **moved**" and "the hash couldn't be fully compared" (non-fatal), and that split is enforced by string-matching on `reason` values at two different layers of the stack. But the exit-code behavior that the split feeds into is never exercised by this repo's own CI, tests, or docs — which is exactly why the "confirm with maintainers" caveat is the right instinct.

### The taxonomy lives in the core checker

`reasons_lib/check_stale.py` is a 3-line backwards-compat shim (`from reasons.check_stale import *`); the real module is `reasons/check_stale.py` (765 lines). Its docstring defines three distinct outcomes:

- **Real stale** — the source file changed since the node was created, detected by comparing the stored `source_hash` against a fresh SHA-256 (the `hash_file` helper, whose docstring pointedly says "Full SHA-256 hash of file content (64 hex chars)").
- **Moved** (`lines_moved`) — for nodes pinned to a line range (`pinned_lines`, `pinned_lines_hash`), the pinned text is intact but sits at different line numbers. The docstring is explicit: such a node "is reported as moved (reason `lines_moved`) with the new numbers" — i.e., *not* stale.
- **Truncated** (`truncated_hash`) — emitted at `reasons/check_stale.py:313` and, in a parallel implementation, at `reasons/pg.py:910`. The observations don't include the surrounding code, so the precise trigger is unconfirmed; the "Full ... (64 hex chars)" phrasing suggests it concerns stored hashes that aren't full-length and can't be compared directly, but that's inference.

### The split is enforced at two different layers — an important asymmetry

Both front doors to the checker partition on the `reason` string, but not the same reason, and not in the same place.

**API layer** — `reasons/api.py:2805-2806`:

```python
moved = [r for r in results if r.get("reason") == "lines_moved"]
stale = [r for r in results if r.get("reason") != "lines_moved"]
```

with `moved` returned under its own key (`reasons/api.py:2813`), documented at `reasons/api.py:2769` ("listed under `moved` (with `old_lines`, `new_lines` ...)") and typed at 2776 (`"moved": list[dict]`).

**CLI layer** — `reasons/cli.py:1158-1159`:

```python
truncated = [i for i in result["stale"] if i.get("reason") == "truncated_hash"]
stale     = [i for i in result["stale"] if i.get("reason") != "truncated_hash"]
```

Now notice the asymmetry the grep exposes: across 139 `moved` matches in the repo, **none are in `reasons/cli.py`**. The CLI never references `lines_moved`. So for moved nodes to be non-fatal in the CLI, that filtering must happen *upstream* — either the CLI consumes the API payload (whose `"stale"` key already excludes `lines_moved` per `api.py:2806`/`2813`), or the core's result dict separates them. Meanwhile, the `truncated_hash` split happens *inside* the CLI itself. Two non-fatal reasons, two enforcement points, possibly in different modules. The guarantee is emergent from the plumbing, not enforced at a single chokepoint.

### Why "first-class design decision" is justified — and where it's fragile

Evidence it's deliberate:

- It's encoded redundantly (CLI + API), keyed on stable, greppable reason strings.
- The reason strings are the *tested* contract: `tests/test_check_stale.py:261` asserts `results[0]["reason"] == "truncated_hash"`.
- The API docstring documents the `moved` bucket as part of the return contract (`reasons/api.py:2769-2776`).
- The rationale is coherent: `lines_moved` is mechanically repairable (the checker already computes the new numbers), so failing a gate on it would turn any refactor that shifts line numbers into a build failure.

Evidence it's fragile — and why the maintainer question matters:

1. **In-repo CI never runs the check.** `.github/workflows/` contains exactly one file, `tests.yml`, and a search for `stale` across it returns zero matches. Every pipeline consuming this exit code is external to the repo, and therefore invisible to anyone reading the code.
2. **The exit code itself is untested.** A search for `exit|returncode|return_code|sys.exit` in the stale tests returns zero matches. Tests pin reason strings; nothing pins which bucket produces which exit code.
3. **It's undocumented in the docs** (zero matches for `stale|truncated`); the API docstring is the only written statement of the contract.
4. **The reason strings are a de-facto protocol.** `cli.py:1158-1159` and `api.py:2805-2806` hard-code `"truncated_hash"` and `"lines_moved"`. External pipelines that grep output, or API clients that read `moved` vs `stale`, break silently if these strings change.
5. **The taxonomy exists in two implementations** (`reasons/check_stale.py:313` and `reasons/pg.py:910`) that can drift independently.
6. **The shim widens the blast radius**: `reasons_lib/check_stale.py` re-exports everything, so consumers on the legacy import path inherit taxonomy changes without editing their code.

Concrete regression scenario to raise with maintainers: suppose someone "simplifies" the CLI to call the core checker directly instead of the API payload, and the core's flat results list includes `lines_moved` items (which `api.py:2805-2806` implies it does). Moved nodes would start failing the gate, the entire test suite would still pass, and the first signal would be a downstream pipeline going red on a pure line-number shift.

### What the observations cannot confirm

- **The actual `exit(1)` call site is never shown.** `reasons/cli.py:1158-1159` proves the partitioning; the code that turns a non-empty `stale` list into a non-zero exit is not in evidence. "Real stale triggers exit(1)" is a plausible inference, not an observed fact.
- The code around `reasons/check_stale.py:313`, so the exact semantics of `truncated_hash` are unverified.
- Whether `result["stale"]` in the CLI is raw core output or the API's pre-filtered payload.
- What the CLI does with the `truncated` bucket after line 1159 (printed separately? suppressed?).
- The contents of `tests.yml` — whether it at least runs the full suite, indirectly covering the reason strings via `tests/test_check_stale.py`.

## Topics to Explore

- [file] `reasons/cli.py` — Read the code following lines 1158-1159 to find where the exit code is actually set and what happens to the `truncated` bucket after it's created; this is the one link the current observations don't show.
- [file] `reasons/api.py` — The check function documented at lines 2769-2776 and implemented at 2805-2813; determine whether the CLI's `result` dict is this payload, which would explain why cli.py never references `lines_moved`.
- [file] `reasons/check_stale.py` — The code around line 313 to pin down what condition emits `truncated_hash` (short/legacy stored hash vs. file truncated past the pinned range), plus the shape of the result dict consumers index as `result["stale"]`.
- [file] `reasons/pg.py` — The Postgres-backed checker around line 910 that duplicates the `truncated_hash` emission; verify its stale/moved/truncated taxonomy matches the file-based checker so the two can't drift.
- [diff] `reasons/cli.py` — Git history/blame on lines 1158-1159 to find when the `truncated_hash` split was introduced; the commit message may record the CI rationale that neither code comments nor docs state.

## Beliefs

- `cli-excludes-truncated-hash-from-stale-bucket` — `reasons/cli.py:1158-1159` splits `result["stale"]` into a `truncated` bucket (reason == `truncated_hash`) and a `stale` bucket (reason != `truncated_hash`).
- `api-excludes-lines-moved-from-stale-bucket` — `reasons/api.py:2805-2813` routes reason == `lines_moved` items to a separate `"moved"` return key and keeps all other reasons under `"stale"`.
- `truncated-hash-emitted-by-two-backends` — The `truncated_hash` reason is emitted by both the file-backed checker (`reasons/check_stale.py:313`) and the Postgres-backed checker (`reasons/pg.py:910`), so the taxonomy must be kept in sync across two implementations.
- `repo-ci-never-invokes-stale-check` — The repository's only workflow, `.github/workflows/tests.yml`, contains zero occurrences of `stale`, so any pipeline gating on the check's exit code lives outside this repo.
- `stale-tests-pin-reason-strings-not-exit-codes` — `tests/test_check_stale.py` asserts reason values (e.g., line 261: `results[0]["reason"] == "truncated_hash"`) but contains no assertions on exit codes or return codes.
