---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-06
---

# Topic: Query libraries.io, deps.dev, or GitHub dependents for `ftl-reasons`.

# Querying libraries.io, deps.dev, or GitHub dependents for `ftl-reasons`

## Short answer

**The codebase does not implement any of this.** There is no HTTP client, no API key handling, and no CLI command or API function that talks to libraries.io, deps.dev, or `api.github.com` for the published `ftl-reasons` package. The word **“dependents”** appears 364 times in the search, but every match is an *internal* concept — a reverse index over the belief-network graph — not a package-ecosystem query.

So the instruction “query libraries.io/deps.dev/GitHub dependents” describes something a developer would run **out-of-band** (a web request, a CLI command like `deps.dev/list-dependents`, a GitHub GraphQL query, etc.), not something `ftl-reasons` does internally.

## What the observations actually show

### 1. `dependents` in this repo means “beliefs that depend on this belief”

Every hit for the regex `dependents|dependencies|…` is inside the Truth Maintenance System (TMS):

- `reasons/__init__.py:38` — `dependents: set[str] = field(default_factory=set)  # reverse index` — a field on the `Node` dataclass, documented as a reverse index.
- `reasons/network.py:31-48` — `Network._rebuild_dependents()` rebuilds that index from `justification.antecedents` and `justification.outlist`. The docstring calls it *“the single canonical implementation.”*
- `reasons/network.py:52-79` — `Network.verify_dependents()` checks that the live index matches what the justifications imply.
- `reasons/compact.py:44,131,146` — sorts nodes by `len(n.dependents)` for display; this is graph centrality, not package usage.
- `reasons/derive.py:440,480,485` — `has_dependents` flag controls whether to enumerate beliefs downstream of a premise.
- `reasons/import_agent.py:31-37` — `_fixup_dependents(network)` re-derives the reverse index after an import.
- `reasons/mcp_server.py:76,147,161` — MCP tool descriptions talk about cascading “OUT to all dependents.”

None of these mention PyPI, npm, GitHub, libraries.io, or deps.dev. The search term `PyPI|pypi` produced zero actual matches in the snippets returned.

### 2. `ftl-reasons` is only referenced as the *local package identity*, not an ecosystem query target

The 148 matches for `ftl-reasons` are all git plumbing:

- `.git/config:7` — `url = git@github.com:benthomasson/ftl-reasons.git` — the canonical upstream repo.
- `.git/FETCH_HEAD` lines 1–26 — branch names of the fetched remote, most truncated.
- `.git/logs/…` — reflog entries mentioning the author (`Ben Thomasson <bthomass@redhat.com>`) and the initial commit hash `0cc147a…`.

No file in the working tree references `ftl-reasons` as a PyPI/GitHub slug to be *looked up*.

### 3. The only place outside `.git` that names the distribution is `metadata.py`

`reasons/metadata.py:14-21`:

```python
def _get_generator() -> str:
    try:
        from importlib.metadata import version
        v = version("ftl-reasons")
    except Exception:
        v = "unknown"
    return f"ftl-reasons/{v}"
```

This resolves the **installed version** of the current distribution and stamps it into exported metadata (`build_meta`, `reasons/metadata.py:24-56`). It is the only reason the string `ftl-reasons` shows up in Python source — it is a provenance marker, not a lookup key.

### 4. Packaging identifies the distribution but declares no URLs

`pyproject.toml`:

- `name = "ftl-reasons"` (line 7)
- `version = "0.59.0"` (line 8)
- `dependencies = []` (line 12) — **the package has zero required runtime dependencies**
- Optional extras: `test`, `pg`, `test-pg`, `cluster`, `mcp`, `api`, `vertex`, `langfuse`, `openai`, `llm`
- **No `[project.urls]` section** — no declared Homepage, Source, or Repository URL.

Because there is no `[project.urls]`, PyPI metadata for `ftl-reasons` (if published) will not link to the GitHub repo automatically. Any consumer using `libraries.io` or `deps.dev` will see the package name/version but not a canonical source pointer. The git remote URL in `.git/config` is the only place the repo address is recorded, and `.git` is not shipped with the sdist/wheel.

### 5. No GitHub API client exists

Regex `github|api\.github\.com|GH_TOKEN|GITHUB_TOKEN` matched 32 times, but:

- `reasons/check_stale.py:298` — `re.match(r'(https://github\.com/[^/]+/[^/]+/blob/).+', url)` — a **URL parser**, not an HTTP caller.
- All other hits are in `tests/test_roundtrip.py`, `tests/test_hf_default_org.py`, `tests/test_import_hf.py`, `tests/test_pin_sources.py` — they treat `https://github.com/...` as a *string to be pinned to a commit SHA* or round-tripped through export formats.

No call to `requests.get("https://api.github.com/...")`, no `GH_TOKEN`/`GITHUB_TOKEN` env read, no dependents-graph traversal.

## What’s missing / what you’d have to add

To actually answer “who depends on `ftl-reasons`?” the code would need:

1. **A new HTTP client** (e.g., `reasons/ecosystem.py`) that calls one of:
   - `https://libraries.io/api/pypi/ftl-reasons/dependents?api_key=…`
   - `https://api.deps.dev/v3/systems/PYPI/packages/ftl-reasons:dependents` (deps.dev’s dependents endpoint)
   - GitHub GraphQL `repository(owner:"benthomasson", name:"ftl-reasons") { usedBy { … } }` — but `usedBy` only reflects repos that declare a dependency, and this package has `dependencies = []` in reverse direction (few will depend on it).
2. **A CLI subcommand** wired into `reasons/cli.py` (the existing `cmd_*` pattern at lines 26+ would be the template) and a corresponding `api.py` function following the `add_node`/`retract_node` style.
3. **A URL declaration** in `pyproject.toml` under `[project.urls]` so PyPI metadata advertises the source repo, which is what libraries.io/deps.dev key off of.

None of those exist today. The observations don’t show a `reasons/ecosystem.py` or similar — that’s the missing piece.

## Topics to Explore

- [file] `reasons/check_stale.py` — Contains the only regex parsing of `https://github.com/…` URLs; shows how the codebase already extracts owner/repo from a source URL and would be the natural place to graft a GitHub API caller.
- [file] `pyproject.toml` — Adding `[project.urls]` here is the minimal change that makes the package discoverable via libraries.io/deps.dev; also note `dependencies = []` means GitHubs `usedBy` graph is likely sparse.
- [function] `reasons/metadata.py:_get_generator` — The only place the distribution name `ftl-reasons` is read back at runtime; a template for resolving installed package identity before making an ecosystem query.
- [function] `reasons/network.py:Network._rebuild_dependents` — Clarifies that “dependents” here means *beliefs justified by this belief*, so you don’t confuse the internal concept with the ecosystem concept when adding new code.
- [general] `pypi-metadata-vs-git-remote` — The gap between `pyproject.toml` (no `[project.urls]`) and `.git/config` (real repo URL) explains why external services may not know where the source lives.

## Beliefs

- `dependents-is-internal-tms-index` — The `dependents` field on `Node` (`reasons/__init__.py:38`) and `Network._rebuild_dependents` (`reasons/network.py:31`) are a reverse-justification index inside the belief graph, not a package-ecosystem dependents query.
- `no-external-dependency-service-clients` — No source file calls `libraries.io`, `api.deps.dev`, or `api.github.com`; the only GitHub-aware code is URL parsing in `reasons/check_stale.py:298` and test fixtures.
- `ftl-reasons-has-no-declared-project-urls` — `pyproject.toml` declares `name = "ftl-reasons"` and `version = "0.59.0"` but omits a `[project.urls]` table, so published distribution metadata carries no canonical source link.
- `ftl-reasons-version-resolves-via-importlib-metadata` — `reasons/metadata.py:_get_generator` obtains the running version through `importlib.metadata.version("ftl-reasons")`, falling back to `"unknown"` on `Exception`.
- `no-runtime-dependencies-declared` — `pyproject.toml` line 12 sets `dependencies = []`; all ecosystem integrations (`psycopg`, `mcp`, `langchain-anthropic`, `openai`, `sentence-transformers`, etc.) live in `[project.optional-dependencies]`.
