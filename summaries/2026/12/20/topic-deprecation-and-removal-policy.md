---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: Decide whether the project requires a warning window before deleting a package listed in `pyproject.toml`.

# Decision: No — nothing in this project requires a warning window before deleting a package from `pyproject.toml`

Based on the observations, there is no policy, convention, or enforcement mechanism anywhere in this repo that mandates a notice/deprecation period before removing a dependency entry. Here's the evidence, plus some caveats about risk even though it's not *required*.

## The evidence

**1. No policy text exists.** The grep for `warning window|grace period|notice period|cool.?off` returned **zero matches** across the entire repo. `CLAUDE.md`, `CONTRIBUTING.md`, and `.claude/skills/reasons/SKILL.md` say nothing about dependency removal policy — `CONTRIBUTING.md` is a boilerplate fork/branch/PR guide with no dependency governance at all.

**2. Every package in `pyproject.toml` is an optional extra.** The `[project]` table declares `dependencies = []` — the core package has *zero* runtime dependencies. Everything (`pytest`, `psycopg`, `sentence-transformers`, `scikit-learn`, `mcp`, the `langchain-*` stack, `langfuse`, `openai`) lives under `[project.optional-dependencies]`. Deleting any one of them disables an opt-in feature (`pg`, `cluster`, `mcp`, `llm`, ...) but cannot break the base install or the core `reasons` CLI.

**3. The project's only deprecation machinery is for CLI surfaces, not packages.** There are exactly three matches for "deprecat" in the whole codebase:

- `reasons/cli.py:3402` — an argument kept alive with `help="(deprecated alias for --domain-id)"`
- `reasons/cli.py:4300` — an entire subparser retained as `"Alias for 'repair' (deprecated)"`
- `reasons/api.py:4735` — `'deprecated'` in a word list next to `'outdated'`, `'fragile'`, `'brittle'`, `'hack'`, `'workaround'` — clearly a fragility/staleness keyword list for classifying belief text, not package management.

The `cli.py` pattern shows the maintainers' *style*: they keep old names working with a "(deprecated)" label rather than hard-removing them. That's a backwards-compatibility culture signal — but it's a convention applied to CLI commands and flags, not a formal warning-window requirement, and it doesn't extend to `pyproject.toml`.

**4. No enforcement mechanism.** `.github/workflows/` contains exactly one file (`tests.yml`). There's no policy bot, no CI gate on dependency diffs, nothing that would check whether a removal was pre-announced.

**5. Terminology trap worth flagging:** the grep for `pyproject|dependenc|...` produced 18 matches, but almost all of them are about the *belief* dependency network (the TMS domain — `--sl dep-a,dep-b`, "dependency chains", "dependency-directed backtracking"). None concern Python package management. A naive search for "dependency" in this repo would be very misleading.

## Caveats — "not required" is not "risk-free"

- **`reasons_lib` is different.** `[tool.setuptools] packages = ["reasons", "reasons_lib"]` also "lists packages" — and `reasons_lib` is documented in `CLAUDE.md` as a *backwards-compat shim* that re-exports from `reasons/`. If "deleting a package" means removing that entry, you'd break `import reasons_lib` for any downstream user. The shim's explicit purpose (backwards compatibility) makes that the one removal where a deprecation window would genuinely match project intent.
- **The `mcp` extra gates a console script.** `[project.scripts]` declares `reasons-mcp = "reasons.mcp_server:main"`. Delete the `mcp` extra and that entry point breaks at import time for anyone relying on it.
- **Dev-facing extras are load-bearing.** `test` is required for the canonical test invocation (`uv run --extra test pytest` per `CLAUDE.md`); `pg`/`test-pg` gate the PostgreSQL storage path.
- **Docs reference extras.** `README.md:198` discusses the embeddings feature and extras; removing one likely requires a docs update.
- **Version is 0.59.0** — pre-1.0 semver, conventionally carrying no stability guarantees, which further weakens any implied obligation.

## What the observations can't tell us

- The full contents of `README.md`, `CHANGELOG.md`, and `.github/workflows/tests.yml` were not read (only grep hits) — a policy could theoretically live there, though the dependency-policy grep surfaced nothing of the sort from those files.
- No git history for `pyproject.toml` was examined, so we can't see whether past removals were done with notices (informal practice vs. documented policy).
- We don't know the enclosing function of the keyword list at `reasons/api.py:4735`.

**Bottom line:** Nothing *requires* a warning window. But if you want to follow the project's own precedent (retained deprecated aliases at `cli.py:3402`/`cli.py:4300`), the low-friction path is: changelog entry marking the extra deprecated, one or two releases of notice, then removal — with extra care for `reasons_lib` and the `mcp` extra.

## Topics to Explore

- [file] `.github/workflows/tests.yml` — The only CI workflow; confirm which extras it installs so you know exactly what breaks when one is removed.
- [diff] `pyproject.toml` — Commit history reveals whether past dependency removals included deprecation notices, establishing informal convention even without written policy.
- [file] `CHANGELOG.md` — Full changelog shows whether dependency changes are documented per release, which would set the expected convention for a removal.
- [file] `README.md` — Documents features tied to extras (e.g., line 198 on embeddings); any extra removal requires matching doc updates.
- [general] `extras-blast-radius` — Map each optional extra to the feature or entry point it gates (mcp → `reasons-mcp` script, pg → SQLite/Postgres storage, cluster → embeddings) before deleting anything.

## Beliefs

- `ftl-reasons-has-no-core-dependencies` — The `[project]` table in `pyproject.toml` declares `dependencies = []`; every third-party package is confined to `[project.optional-dependencies]` extras.
- `no-warning-window-policy-is-documented` — Grep for `warning window|grace period|notice period|cool.?off` returns zero matches repo-wide, and no governance doc (CLAUDE.md, CONTRIBUTING.md, SKILL.md) mandates a notice period before dependency removal.
- `deprecated-cli-aliases-are-retained` — The project's deprecation convention keeps old CLI names working with "(deprecated)" help text (`reasons/cli.py:3402` for `--domain-id`, `reasons/cli.py:4300` for the `research` alias of `repair`) instead of removing them.
- `reasons-lib-is-a-backwards-compat-shim` — `reasons_lib` is listed in `[tool.setuptools] packages` and documented in CLAUDE.md as a backwards-compat shim re-exporting from `reasons/`, so removing it breaks `import reasons_lib` for downstream users.
- `mcp-extra-enables-reasons-mcp-script` — The `mcp` extra (`mcp>=1.0`) supplies the import needed by the `reasons-mcp = "reasons.mcp_server:main"` console script declared in `[project.scripts]`, so deleting that extra breaks the entry point.
