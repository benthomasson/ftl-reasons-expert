---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-16
---

# Topic: With no flag SDK, behaviour toggles ride on argparse (`--any`, `--exhaust`, `--visible-to`); decide whether that pattern is a deliberate invariant or a gap worth addressing before the next major release.

## Verdict

Based on the observations, I would treat **argparse as the flag surface as a deliberate invariant**, not as a missing flag SDK. These are not deployment-time feature flags; they are user-invoked command modes / request parameters:

- `--any` changes the semantics of a write operation.
- `--exhaust` changes derive execution.
- `--visible-to` limits what is shown/published/exported.

The CLI is the packaged public entry point: `pyproject.toml` maps `reasons = "reasons.cli:main"`, and `reasons_lib/cli.py`, `reasons_lib/api.py`, and `reasons_lib/ask.py` are compatibility shims to `reasons.*`. The package also has no runtime dependencies, so adding a flag SDK would be an architectural shift rather than a small cleanup.

That said, the current pattern has **specific release-quality gaps** that should be addressed before a major release.

## Evidence

### `--any` is a domain-mode option, but has a cross-backend gap

`--any` is defined in two parser locations in `reasons/cli.py`:

- `reasons/cli.py:3417` — `add`
- `reasons/cli.py:3435` — `add-justification`

It maps into API behavior via `any_mode`: `reasons/api.py:287`, `reasons/api.py:324`, `reasons/api.py:413`, and `reasons/api.py:457`. Tests in `tests/test_any_mode.py` verify that it creates one justification per premise, survives single retractions, preserves outlists, and avoids false restoration hints.

But PostgreSQL paths explicitly reject it:

- `reasons/api.py:313-314` — `raise NotImplementedError("any_mode is not supported with PostgreSQL")`
- `reasons/api.py:432-433` — same check on add-justification

Since PostgreSQL is an optional dependency (`pg = ["psycopg[binary]>=3.1"]` in `pyproject.toml`), exposing `--any` uniformly at the CLI while one backend rejects it is a contract gap, not necessarily a flag-SDK gap.

### `--visible-to` is repeated and has inconsistent semantics

`--visible-to` appears in 23 parser definitions across `reasons/cli.py` from roughly `3521` through `4342`. It is not just duplicated; the help text varies:

- “Only show nodes…” (`reasons/cli.py:3521`)
- “Only allow if…” (`reasons/cli.py:3610`)
- “Only publish nodes…” (`reasons/cli.py:3817`)
- “Only export nodes…” (`reasons/cli.py:3837`)
- “Only include nodes…” (`reasons/cli.py:4094`)

The underlying visibility logic is centralized in `reasons/api.py:_is_visible` at `reasons/api.py:36-45`, using subset semantics. But API behavior is not uniform:

- `get_status` filters nodes based on visibility: `reasons/api.py:814`
- `show_node` raises `PermissionError` when not visible: `reasons/api.py:957-959`
- `explain_node` also raises `PermissionError`: `reasons/api.py:1118-1120`

This is the biggest gap before a major release. If `--visible-to` is meant as authorization, an optional `visible_to: list[str] | None = None` parameter is dangerous and should be clarified. If it is just a view/export filter, the docs and help strings should say that consistently.

### `--exhaust` looks like a stable derive mode, but coverage is unclear

`--exhaust` is defined at `reasons/cli.py:3663` as a `store_true` option. It is documented as a derive saturation mode:

- `CHANGELOG.md:76` — “`--exhaust` flag on `derive`: repeat until saturation”
- `reasons/cluster.py:35` — “Cache embeddings across derive rounds for `--exhaust` mode.”

The observations do not show direct tests for `--exhaust`, so before 1.0 I would add contract tests around derive saturation and make sure the flag is intentionally public.

## Assessment

### Deliberate invariant

Keep argparse as the CLI toggle mechanism. These flags are explicit, command-scoped, observable, and tied to user intent. They are not hidden rollout flags, environment-specific feature gates, or experiment assignments. A flag SDK would add complexity without solving the observed problems.

### Gaps worth addressing

1. **Fix the `--any`/PostgreSQL contract.** Either implement `any_mode` for PostgreSQL or reject it at CLI/parser validation for PG-backed operations with a clear message.

2. **Centralize `--visible-to` parser construction.** Twenty-three duplicated definitions invite help-text drift and inconsistent behavior. A local helper like `add_visible_to_argument(parser)` is enough; no SDK required.

3. **Decide whether `--visible-to` is authorization or filtering.** The current mix of filtering in `get_status` and `PermissionError` in `show_node`/`explain_node` should be documented and tested.

4. **Add `--exhaust` contract coverage.** If it is public, it needs tests beyond the changelog and docstring.

5. **Document the policy.** Add a short ADR or README note saying behavior toggles are explicit CLI/API parameters, not runtime feature flags. That makes the invariant deliberate rather than accidental.

## Missing observations

The observations are not sufficient to prove every flag is forwarded correctly. `find_toggle_usage_in_code` reports `total_count: 280`, but only a short sample is shown. We also do not see the full argparse dispatch handlers, complete `--exhaust` tests, or any security model for `--visible-to`.

## Topics to Explore

- [file] `reasons/cli.py` — Inspect parser dispatch around lines 3417-4342 to confirm every `--any`, `--exhaust`, and `--visible-to` argument is forwarded to the corresponding API call.
- [function] `reasons/api.py:_is_visible` — Verify subset visibility semantics and whether the function is an authorization primitive or merely a display filter.
- [file] `tests/test_any_mode.py` — Review existing `--any` behavior coverage and identify missing PostgreSQL/CLI contract tests.
- [general] `visible-to-security-model` — Determine whether `--visible-to` is intended as access control; if so, optional `visible_to=None` defaults need a major-release decision.
- [file] `reasons/derive.py` — Trace `--exhaust` and `any_mode=p.get("mode") == "any"` at line 664 through derive rounds and saturation behavior.

## Beliefs

- `argparse-is-primary-toggle-surface` — All observed toggles (`--any`, `--exhaust`, `--visible-to`) are defined as argparse options in `reasons/cli.py` and map to explicit API parameters or modes.
- `any-mode-raises-on-postgresql` — PostgreSQL API paths in `reasons/api.py` raise `NotImplementedError` when `any_mode` is true at lines 313-314 and 432-433.
- `visible-to-uses-subset-check` — `reasons/api.py:_is_visible` treats `visible_to` as an allowed tag set and requires all node `access_tags` to be contained in it.
- `visible-to-is-defined-in-23-parser-locations` — The observation set shows 26 total toggle-definition matches, of which 23 are `--visible-to` definitions across `reasons/cli.py`.
- `exhaust-is-a-derive-saturation-mode` — `--exhaust` is defined in `reasons/cli.py:3663` and documented as a derive saturation mode in `CHANGELOG.md:76` and `reasons/cluster.py:35`.
