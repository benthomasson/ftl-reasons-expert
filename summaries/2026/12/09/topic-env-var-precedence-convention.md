---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-09
---

# Topic: How the repo treats legacy vs. canonical flag/env aliases elsewhere (e.g., `REASONS_PG_CONNINFO` handling in `reasons/cli.py:cmd_mark_duplicate` at ~176).

# How the repo handles legacy vs. canonical flag/env aliases

## Short version

There is **no centralized alias resolver**. Legacy-vs-canonical handling is done **inline, per-command**, using two patterns:

1. **OR-combining** a canonical flag with a canonical env var: `getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")`.
2. **Fallback chaining** of env vars where a canonical name is checked first and a legacy name is the fallback: `REASONS_DOMAIN_ID … or REASONS_PROJECT_ID`.

Deprecation is communicated **only via help text**, not via runtime warnings.

## 1. `REASONS_PG_CONNINFO` is canonical, not legacy

The `--pg` flag and the env var are treated as *interchangeable*, not as legacy↔canonical. Evidence:

- Help text at `reasons/cli.py:3398` reads: `"PostgreSQL connection string (or set REASONS_PG_CONNINFO)"` — the env var is a documented equivalent, not a deprecated shim.
- Every PG-gating site combines them with `or`:
  - `reasons/cli.py:156` (`cmd_mark_duplicate`) — `if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"):`
  - `reasons/cli.py:178` (`cmd_mark_superseded`)
  - `reasons/cli.py:200` (`cmd_defeat_justification`)
  - `reasons/cli.py:231` (`cmd_defeat_with_scope`)
  - `reasons/cli.py:286`, `:323` (further write commands)
- In the PG-dispatch path the same expression is captured into a local at `reasons/cli.py:1386` and `:1400`:
  ```python
  pg = getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")
  ```
- `tests/test_pg_dispatch.py:67,75,97` use `REASONS_PG_CONNINFO=postgresql://env` directly with no alias-shim, confirming it is treated as the canonical name.

There is **no alternative env name** for the connection string anywhere in the grep (no `REASONS_PG_CONNSTR`, no `PG_CONNINFO`). So `REASONS_PG_CONNINFO` itself is the canonical form.

The consequence of the `or` pattern is that **setting either `--pg` OR the env var triggers the same guard**. That is why `cmd_mark_duplicate` (line 156) exits with `"Error: mark-duplicate is not supported with --pg (no PgApi implementation)"` even if the user only set the env var and never passed `--pg`. The error message is slightly imprecise but the behavior is symmetric.

This duplicated pattern (six identical `if getattr(args, "pg", None) or os.environ.get(...)` checks around `cmd_mark_*` / `cmd_defeat_*`) is a code smell worth noting: any future alias for the PG env var would have to be added in six places.

## 2. Actual legacy aliases in this repo

### Env-var fallback: `REASONS_PROJECT_ID` → `REASONS_DOMAIN_ID`

`reasons/cli.py:1386-1390`:

```python
pg = getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")
...
or os.environ.get("REASONS_DOMAIN_ID")
or os.environ.get("REASONS_PROJECT_ID"))
```

`REASONS_DOMAIN_ID` is the canonical lookup; `REASONS_PROJECT_ID` is a **last-resort fallback**. Note carefully:

- The order matters — `REASONS_DOMAIN_ID` wins if both are set.
- There is **no warning emission** if only `REASONS_PROJECT_ID` is set; the swap is silent.

### Flag alias: `--project-id` → `--domain-id`

`reasons/cli.py:3402`:

```python
help="(deprecated alias for --domain-id)")
```

This is the closest thing to an explicit canonical/legacy flag pair. Only the help string is visible; the underlying `add_argument` call and whether it writes to the same `dest` as `--domain-id` are not shown. That's a gap — the behavior of this alias cannot be confirmed from the observations alone.

### Command aliases

- `reasons/cli.py:4299-4300`: `research` is registered as a subparser with help `"Alias for 'repair' (deprecated)"`. It is a **backward-compatible command alias**, again with only a help-string deprecation signal.
- `reasons/cli.py:3801`: `pull` is an alias for `import-hf with default org` — comment `# pull (alias for import-hf with default org)`.

### No "legacy-prefixed" flags

The pattern search `--[a-zA-Z_-]+.*legacy|legacy.*--` returned zero matches. So the repo does not use naming like `--legacy-pg` or `--pg-legacy`; legacy is conveyed via help text and fallback ordering, not by naming convention.

## 3. Gaps in the observations

- The `_backend_kwargs(args)` helper is called throughout (e.g., `cmd_init`, `cmd_add`, `cmd_retract`) but its body is not shown. If any central alias resolution exists, **it would live there** — this is the highest-priority file to inspect.
- The `add_argument` call behind `--project-id` at ~line 3402 is not shown — we don't know if `--project-id` shares `dest="domain_id"` with `--domain-id` (likely) or is post-processed.
- No runtime deprecation-warning path is visible: no `warnings.warn(...)` or `print(..., file=sys.stderr)` tied to legacy aliases. So either warnings don't exist, or they live in `_backend_kwargs`.

## Summary of the repo's actual policy

| Concern | Canonical form | Legacy form | How handled |
|---|---|---|---|
| PG connection string | `--pg` **or** `REASONS_PG_CONNINFO` (interchangeable) | — | Inline `or` at 6+ sites, no resolver |
| Domain ID | `--domain-id` / `REASONS_DOMAIN_ID` | `--project-id` / `REASONS_PROJECT_ID` | Help-text label + fallback `or` chain at 1389-1390 |
| Repair command | `repair` | `research` | Subparser alias, help text says deprecated |
| HF import | `import-hf` | `pull` | Subparser alias |
| Deprecation signal | help string only | — | No runtime warnings observed |

The takeaway: if you change `REASONS_PG_CONNINFO` handling in `cmd_mark_duplicate` (line 156), you must also touch lines 178, 200, 231, 286, 323, and 1386/1400, because there is no shared helper and no alias-resolution layer to fix in one place.

## Topics to Explore

- [function] `reasons/cli.py:_backend_kwargs` — Likely the only candidate for a shared flag/env resolver; if any alias logic is centralized, it is here.
- [file] `reasons/cli.py` — Read the `add_argument` block around lines 3380-3420 to confirm whether `--project-id` and `--domain-id` share a `dest` or are post-processed.
- [file] `tests/test_pg_dispatch.py` — Assertions at lines 44-97 codify the flag-vs-env precedence and will break if you rename or reorder the aliases.
- [file] `reasons/pg.py` — `PgApi.__init__(conninfo, domain_id)` defines the actual consumption contract for `--pg` / `REASONS_PG_CONNINFO`; useful to understand what downstream commands will receive after the guard passes.
- [general] `deprecation-policy` — Verify whether `research`, `pull`, `--project-id`, and `REASONS_PROJECT_ID` emit any runtime warning (none visible here), which tells you whether the "deprecated" labels are advisory or enforced.

## Beliefs

- `pg-flag-and-env-are-equivalent` — `--pg` and `REASONS_PG_CONNINFO` are OR'd together in every PG-gating check at `reasons/cli.py` lines 156, 178, 200, 231, 286, 323, 1386, 1400.
- `pg-env-var-is-canonical` — `REASONS_PG_CONNINFO` is the only PostgreSQL connection env var referenced in code (`reasons/cli.py`) or tests (`tests/test_pg_dispatch.py`); no alternate or legacy name exists.
- `domain-id-precedes-project-id` — `REASONS_DOMAIN_ID` is checked before `REASONS_PROJECT_ID` at `reasons/cli.py:1389-1390`, making the latter a silent fallback.
- `legacy-aliases-lack-runtime-warnings` — Deprecated aliases (`--project-id` at `reasons/cli.py:3402`, `research` at `:4300`) are labeled only in help text; no warning-emission code appears near them.
- `pg-guard-is-duplicated-per-command` — The `getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO")` guard is copy-pasted across at least six command functions rather than factored into a helper.
