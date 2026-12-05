---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-05
---

# Topic: Enumerate `github.com/benthomasson/*` and `~/git/*` checkouts, then `rg 'from reasons_lib|import reasons_lib'`; the `.git/FETCH_HEAD` branch list suggests many sibling experiments may exist

# Enumerating `benthomasson` checkouts and grepping for `reasons_lib` imports

## What the command sequence is trying to answer

Three steps, each answering a different question:

1. **Enumerate `github.com/benthomasson/*` repos and `~/git/*` checkouts** — *"which cloned trees exist on this machine that could plausibly consume this package?"*
2. **`rg 'from reasons_lib|import reasons_lib'` over their contents** — *"does anything still import the old package name?"*
3. **Read `.git/FETCH_HEAD`** — *"is this repo a single line of development, or is it a fan of long-lived experiment branches where the rename may not have landed?"*

Steps 1 and 2 are the actual sweep; step 3 is the *hypothesis generator* explaining why the sweep matters.

## What the repo itself already tells us

The evidence in this checkout strongly suggests the grep target (`reasons_lib`) is a **legacy alias that this repo no longer uses internally**:

- `reasons_lib/__init__.py` is exactly 3 lines and is nothing but a shim:
  ```python
  """Backwards-compatibility shim — use ``import reasons`` instead."""
  from reasons import *  # noqa: F401,F403
  ```
  (line 2 is the whole implementation)
- `pyproject.toml` still **ships** it — line ~31 of the returned block: `packages = ["reasons", "reasons_lib"]`. So the shim isn't dead code; it is a published, installed artifact.
- `reasons/__init__.py` is the real surface: `Justification`, `Node`, and `Nogood` dataclasses (lines ~6, ~33, ~56 of that 59-line file). Note there is **no explicit `__all__`**, so `from reasons import *` in the shim re-exports whatever names are module-level — the dataclasses, plus `dataclass`/`field` (an unintended leak, since `from dataclasses import dataclass, field` is at line 3 and the module defines no `__all__` to suppress it).
- `CLAUDE.md` documents the intent explicitly in the Project Structure block: `reasons/  # importable as 'import reasons' (also aliased as reasons_lib for backwards compat)`, and the *What This Is* section records the prior naming history: *"Previously called 'rms' — renamed because tool name ablation showed 'rms' confused LLMs by 5pp."*

So the shim exists for **out-of-tree consumers**. That is precisely why an in-tree `rg` is the wrong place to look, and why you first enumerate sibling checkouts.

## What the `rg` result does and does not prove

`reasons_lib_import_usage.total_count == 0`.

Interpretation, with caveats:

- **Expected**: nothing inside `ftl-reasons` imports `reasons_lib` — the internal code says `import reasons`.
- The pattern cannot match `reasons_lib/__init__.py` itself, since that file says `from reasons import *`. So a zero hit does **not** mean the shim is unused; it means nobody *points at* it from within this tree.
- The reported scope is unstated. `rg` skips `.git/` and respects `.gitignore` by default, so this is a working-tree grep of the current checkout only — it says nothing about the ~110 branches in `FETCH_HEAD`, and nothing about the other clones.

## What `.git/FETCH_HEAD` actually shows (partly correcting the premise)

`FETCH_HEAD` has **111 lines**:

- Line 1: `f675923…` — *mergeable*, `branch 'main' of github.com:benthomasson/ftl-reasons`.
- Lines 2–111: **110 lines, all `not-for-merge`**, and — critically — **all of them are `of github.com/benthomasson/ftl-reasons`**. Every branch named in the file belongs to the *same repository*, e.g. `258-hive-proposal-lifecycle`, `add-api-llm-providers`, `cluster-list`, `feature/network-cache`, `pg-backend`, `issue-190-*`.

So `FETCH_HEAD` is **not** evidence of many sibling *repositories*; it is a snapshot of one fork's branch fan — the residue of a `git fetch` that pulled all remote heads. `.git/config` line 7 confirms the single remote in the returned matches: `url = git@github.com:benthomasson/ftl-reasons.git`.

Two caveats on that reading:

- `benthomasson_references` reports `total_count: 115` but only returned 26 matches (truncated). The unseen remainder could name other repos; the observations can't rule that out.
- `FETCH_HEAD` is append-last-fetch, not a branch inventory. It is stale by construction and says nothing about what refs still exist now. `git for-each-ref` is the real answer.

### Why the branch list nonetheless supports the "many sibling experiments" intuition

The names are a *rename-risk map*. Every branch forked before the `reasons_lib → reasons` commit still has old-style imports in its tree, and a `git grep` on `main` will never see them. The smoking gun is right there in the list:

- `rename-reasons-lib-to-reasons` — `8a2b15362b483f3ae420085ad2fac92e2b64d1cf`. This is the rename commit itself. Everything is measured against it.
- `port-merge`, `port-sync-status`, `port-stats-list-nogoods`, `fix/port-nogood-fixes-from-reasonsforge` — four branches whose names reference **rebasing/porting work across trees**, one of them explicitly naming `reasonsforge`. That is a strong hint of a *second* codebase outside this repo, which is exactly the kind of thing the `~/git/*` sweep is meant to find, and the most likely real consumer of `reasons_lib`.
- The long tail (`issue-*`, `fix/issue-*`, `feature/*`, `pgapi-*`) is a classic trunk-with-many-stale-experiment-branches layout.

## What is missing (and why the conclusion is provisional)

The observations contain the *output of step 3* and the *config/shim context*, but **not the output of steps 1 and 2**:

1. No listing of `~/git/*` directories — we cannot say how many checkouts exist, nor name any.
2. No `gh repo list benthomasson` / `git ls-remote` output — the set `github.com/benthomasson/*` is unknown.
3. No per-repo `rg` results — `total_count: 0` is scoped to *this* tree only.
4. The `rg` invocation isn't stated (flags, paths, `--no-ignore`, `--hidden`). Results are not reproducible from the observation alone.
5. `.git` listing is partial (113 entries, mostly `objects/` fan-out dirs); `refs/`, `packed-refs`, and `HEAD` are absent, so we can't cross-check `FETCH_HEAD` against live refs.

To actually settle the question:

```bash
# what exists locally
ls -d ~/git/*/ 2>/dev/null | while read d; do printf '%s\t%s\n' "$d" "$(git -C "$d" remote get-url origin 2>/dev/null)"; done

# what exists remotely
gh repo list benthomasson --limit 200 --json name,url

# the real sweep — working trees AND every branch of every checkout
for d in ~/git/*/; do
  rg -n --no-ignore --hidden -g '!.git/objects' 'from reasons_lib|import reasons_lib' "$d"
  git -C "$d" grep -nE 'from reasons_lib|import reasons_lib' $(git -C "$d" for-each-ref --format='%(refname)' refs/heads refs/remotes) 2>/dev/null
done
```

The second loop is the important one: it is what `FETCH_HEAD` is hinting you need, because a stale branch's old import is invisible to any working-tree grep.

## Topics to Explore

- [file] `reasons_lib/__init__.py` — The entire backwards-compatibility surface is one wildcard re-export; confirm whether adding `__all__` to `reasons/__init__.py` is needed to stop `dataclass`/`field` leaking through it
- [repo] `benthomasson/freasonsforge` (branch `fix/port-nogood-fixes-from-reasonsforge`, `8f97107`) — The port-* branches imply a second codebase that is the most probable external `reasons_lib` consumer
- [diff] `rename-reasons-lib-to-reasons` (`8a2b1536`) — The rename commit; any branch not containing this SHA is a candidate source of lingering `reasons_lib` imports
- [general] `gh-repo-enumeration` — Run the enumeration steps the observations omitted; without them the zero-match result is scoped to one working tree only
- [general] `cross-branch-grep` — `git grep` across all `refs/heads` + `refs/remotes`; `FETCH_HEAD` is stale state, not a branch inventory

## Beliefs

- `reasons-lib-is-backwards-compat-shim` — `reasons_lib/__init__.py` contains only a docstring and `from reasons import *`; it defines no behavior of its own.
- `reasons-lib-ships-in-distribution` — `pyproject.toml` lists `packages = ["reasons", "reasons_lib"]`, so the shim is installed for external consumers even though the tree never imports it.
- `no-in-tree-reasons-lib-imports` — An `rg 'from reasons_lib|import reasons_lib'` over this checkout returns zero matches, meaning the shim's only callers are out-of-tree.
- `reasons-lib-shim-leaks-stdlib-names` — Because `reasons/__init__.py` defines no `__all__` and imports `dataclass`/`field` at line 3, `from reasons import *` re-exports both into the `reasons_lib` namespace.
- `fetch-head-enumerates-branches-not-repos` — All 110 non-mergeable `FETCH_HEAD` entries reference `github.com:benthomasson/ftl-reasons`; the file evidences branch fan-out within one repo, not sibling repositories.
- `reasons-lib-import-requires-post-rename-commit` — `reasons_lib` only resolves to the shim once the tree contains commit `8a2b1536` (`rename-reasons-lib-to-reasons`); branches forked earlier retain real `reasons_lib` packages.
