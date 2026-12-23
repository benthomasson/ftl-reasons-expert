---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-22
---

# Topic: Locate and read the lock file actually consumed at deploy time (no lock file appears in the observations).

# The Lock File Consumed at Deploy Time — A Negative Finding

## Short answer

**This task has no referent in the repo.** There is no lock file consumed at deploy time because (a) there is no deploy step, and (b) the lock file this project would use — `uv.lock` — is deliberately gitignored. The observations don't merely fail to show a lock file; they show *why* one can't participate in any checkout-based process.

## Evidence trail

### The project's lock file would be `uv.lock`, and it's excluded from version control

CLAUDE.md documents every command through `uv run ...` (e.g., `uv run --extra test pytest tests/ -v`), so the package manager is `uv` and the lock file format is `uv.lock`. `.gitignore` line 9 reads exactly:

```
uv.lock
```

That single line explains the absence: any tooling that enumerates tracked files will never see a lock file, and a fresh clone will never contain one. `uv` only materializes `uv.lock` when someone runs `uv lock`/`uv sync` locally — so at best it exists as an untracked, machine-local artifact.

### There is no deploy pipeline to consume a lock

- `.github/workflows` contains exactly one entry: `tests.yml`. No deploy, release, or publish workflow exists.
- All 9 `deploy` grep matches are false positives or domain content:
  - `.git/hooks/push-to-checkout.sample:43` — a comment about git's internal `push_to_deploy()` function.
  - `reasons/pg.py:4` — a docstring advertising "multi-tenant deployment" as a *feature* of the Postgres backend.
  - `tests/test_derive.py:786,794` (`safe-to-deploy`), `tests/test_network_cache.py:157`, `tests/test_build_wiki.py:42,106–114` (`deploy-ci-pipeline`, `deploy-prod`) — test fixtures where "deploy" is belief content, not infrastructure.

### No code touches a lock file

Of the 304 substring matches for `lock`, the visible sample contains exactly one real reference — `.gitignore:9`. Everything else is substring noise: `clock` in `.git/hooks/fsmonitor-watchman.sample` (lines 49–151), `block`/`blockers` in `reasons/mcp_server.py:558–569` and `reasons/report_gated.py:3–96`, `block` in `CHANGELOG.md:124`, and a domain comment at `reasons/import_agent.py:466` about keeping retracted nodes "locked." Nothing parses, verifies, or pins against `uv.lock`; there's no `uv sync --frozen` anywhere.

## What actually governs dependency versions

With no committed lock, whatever installs this package resolves against `pyproject.toml` at sync time:

- Core `dependencies = []` — the base package has **zero** runtime dependencies, so a bare install locks nothing.
- All real dependencies live in extras with floor-only constraints: `psycopg[binary]>=3.1`, `mcp>=1.0`, `langchain-anthropic>=0.3`, `sentence-transformers>=2.2`, etc.

So the "lock consumed at deploy time" is effectively: *the lower bounds in `pyproject.toml` plus whatever PyPI resolves that day*. Environments built at different times can legitimately differ — that's the practical consequence of `.gitignore:9`. The trade-off is deliberate: committing `uv.lock` is standard for applications; libraries often skip it since consumers resolve their own locks. But this project ships both library extras and CLI/MCP entry points (`reasons`, `reasons-mcp` in `[project.scripts]`), so there's no pinned record of the transitive tree the maintainers actually test against.

## What's missing to fully close this

1. **The content of `.github/workflows/tests.yml`.** We know it exists but haven't read it. It's the only automated consumer of the dependency spec. Whether it runs `uv sync` (regenerating `uv.lock` from `pyproject.toml` each run) or plain `pip install` determines what "lock" CI actually consumes.
2. **A root directory listing.** `uv.lock` could exist on disk untracked — gitignore means "don't track," not "doesn't exist." No observation listed the repo root.
3. **Deploy config outside `.github/workflows`.** The observations only enumerated `.github/workflows` and `.claude/skills`. A Dockerfile, platform config, or separate ops repo could consume a lock generated elsewhere — though nothing in the greps hints at one.
4. **The other ~280 `lock` matches.** Only ~24 were shown; given the pattern they're almost certainly more `block*`/`clock` noise, but that's unverified.

One suspicious gap: `pyproject.toml` declares `version = "0.59.0"` and a `CHANGELOG.md` exists, yet there's no release workflow. Whatever cuts releases — and therefore whatever "deploy time" means for this project — happens outside this repo's automation.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The repo's only workflow; reading it reveals how CI resolves dependencies (`uv sync` vs. `pip install`) and whether it regenerates `uv.lock` on every run.
- [general] `uv-lock-semantics` — How `uv` behaves with and without `uv.lock`, and what `--frozen`/`--locked` enforce; the reproducibility stakes of `.gitignore:9`.
- [general] `release-and-deploy-process` — v0.59.0 plus a CHANGELOG implies releases happen, yet no publish/deploy workflow exists; find where packaging and deployment actually occur.
- [file] `pyproject.toml` — The floor-only extra constraints (`mcp>=1.0`, `psycopg[binary]>=3.1`, …) that become the de facto resolution spec in the lock's absence.
- [file] `.gitignore` — The full ignore list; `uv.lock` sits alongside `dist/` and `build/`, grouping the lock with transient build artifacts.

## Beliefs

- `uv-lock-is-gitignored` — `.gitignore` line 9 excludes `uv.lock` from version control, so no fresh checkout of this repo can contain a lock file.
- `repo-has-no-deploy-workflow` — `.github/workflows` contains only `tests.yml`; no deploy, release, or publish automation exists in this repository.
- `absent-lock-causes-fresh-resolution` — Without a committed lock, any install resolves extras from `pyproject.toml`'s floor constraints (e.g., `mcp>=1.0`) at sync time, so environments built at different times can differ.
- `lock-grep-hits-are-substring-noise` — Of the visible `lock` matches, only `.gitignore:9` refers to a lock file; the rest are `clock`/`block*` substrings in git sample hooks and domain code (`reasons/report_gated.py`, `reasons/mcp_server.py`).
- `deploy-grep-hits-are-domain-content` — All 9 `deploy` matches are git sample-hook comments, a feature docstring (`reasons/pg.py:4`), or test fixture node names (`safe-to-deploy`, `deploy-prod`), not deployment tooling.
