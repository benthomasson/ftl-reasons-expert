---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-14
---

# Topic: Audit literal paths (e.g., `"assets/..."`, `"config/..."`) to determine whether base directories are baked in rather than composed at runtime.

# Path-Literal Audit: Are Base Directories Baked In?

## Bottom line

The evidence points to **relative leaf names as defaults, with the effective base directory resolved at runtime** (process CWD, an env var, or a CLI argument) rather than an absolute or package-relative base baked into string literals. Nothing resembling `"assets/…"`, `"config/…"`, `"data/…"`, or `os.path.join(PKG_ROOT, …)` appears in the sampled matches. The one repeated literal is the _filename_ `reasons.db`; `"wiki"` appears once as a default output-directory name. Both are overridable.

The catch: **all three sampled files are excerpts** (`storage.py` lines 1–260 of 516, `cli.py` 1–260 of 4468, `build_wiki.py` 1–220 of 645), and only 30 of 137 `literal_base_name_occurrences` are shown. So this is a strong signal, not proof. See "What's missing" below.

---

## What the audit regexes are actually catching

The three scan patterns have very different signal-to-noise ratios, and that matters for interpreting the counts.

**`literal_base_name_occurrences` (137 total) — mostly real, but mostly two shapes.**

Of the 30 shown:

| Shape | Examples | Is it a path? |
|---|---|---|
| SQLite filename default | `api.py:31 DEFAULT_DB = "reasons.db"`; `ask.py:383 db_path="reasons.db"`; `derive.py:647 db_path="reasons.db"` | Yes — a **relative filename**, no directory component |
| Default output dir | `api.py:4005 output_dir: str = "wiki"` | Yes — a **relative dirname**, no parent |
| Dict/JSON key | `check_quotes.py:406 "sources": [...]`; `api.py:990, 1933, 2343`; `cli.py:591-593`; `build_wiki.py:86` | **No** — false positive from the `sources` alternative |
| Prose in docstrings/help | `export_card.py:145`; `mcp_server.py:4,5,9,31`; `cli.py:2440, 3798-3825`; `api.py:4186, 4214` | **No** — strings describing behavior |
| Shell-command examples | `mcp_server.py:5,9` (`REASONS_DB=/path/to/reasons.db`) | No — documentation of the env var |

The `sources` alternative in the pattern `(assets|config|data|wiki|cards|exports|sources)` is the dominant false-positive source. Crucially, **zero matches contain `assets`, `config`, `data`, `cards`, or `exports`** in the 30 sampled rows — the only hits from that alternation are `wiki` and the JSON key `sources`.

**`slash_string_literals` (675 total) — almost entirely noise.**

The sampled 30 are uniformly non-path:
- f-string formatting: `ask.py:502` `f"Synthesizing (round {iteration + 1}/{max_iters})..."`, `compact.py:64,164`, `contradictions.py:164,238`, `export_card.py:63,116`
- prose in docstrings: `compact.py:14` `"chars/4 heuristic"`, `llm.py:70,81,104`, `merkle.py:131`, `metadata.py:15,44`
- URLs: `hf.py:10` `HF_BASE = "https://huggingface.co"`, `hf.py:68,108,145`
- HTTP routes / MIME types: `hf.py:98,112,152`
- version strings: `metadata.py:21` `f"ftl-reasons/{v}"`

The single filesystem hit is **`hf.py:21`**:

```python
token_path = Path.home() / ".cache" / "huggingface" / "token"
```

That is composed via `pathlib`, with the base (`Path.home()`) resolved at runtime — the opposite of baking. Note it uses `Path.home()` rather than `expanduser()`.

**`path_composition_patterns` (355 total) — the `.join\(` alternative is poisoning this.**

Nearly every sampled row is a **string** join, not a path join: `"\n".join(...)` in `ask.py:141,166,214,265`, `compact.py:85,144,166`, `derive.py:263,348,369,371,374,508,528,655,656,690,692`, `export_markdown.py:94,96,125,128`, `cli.py` `_print_restoration_hints`. The regex `.join\(` cannot distinguish `os.path.join` from `str.join`.

The genuinely path-relevant out-of-library hits are:

```python
# import_agent.py:271 and :344
network.repos[agent_name] = str(Path(source_path).resolve().parent)
```

Base directory derived from the **caller-supplied `source_path`** and resolved at runtime — again, composed, not baked.

**`runtime_base_resolution` (92 total) — this is the decisive evidence.**

`mcp_server.py:31-33`:

```python
"""Walk up from cwd looking for reasons.db, matching CLI behavior."""
if os.environ.get("REASONS_DB"):
    return os.environ["REASONS_DB"]
```

with `mcp_server.py:36`:

```python
candidate = os.path.join(d, "reasons.db")
```

So `reasons.db` is discovered by **walking up from CWD**, with an explicit `REASONS_DB` env override. The literal is a leaf filename; the directory is whatever the walk lands on.

---

## Where base directories are composed at runtime

The strongest single piece of evidence is `reasons/storage.py`'s `Storage.__init__`:

```python
def __init__(self, db_path: str | Path, project_name: str = ""):
    self.db_path = Path(db_path)
    self._is_new = not self.db_path.exists()
    self._project_name = project_name
    self.conn = sqlite3.connect(str(self.db_path))
```

`Storage` **never prepends a base**. It wraps whatever it is handed in `Path()`, checks existence, and passes it to `sqlite3.connect`. There is no `BASE_DIR`, no `__file__` anchoring, no `Path(__file__).parent`. The default `"reasons.db"` therefore resolves against the interpreter's CWD at `sqlite3.connect` time.

The CLI pipeline that feeds it is also parameterized, not baked:

- `cli.py:3396` — `parser.add_argument("--db", default=api.DEFAULT_DB, help="Path to database (default: reasons.db)")`
- `cli.py:3798, 3805, 3825` — `help="Initialize reasons.db if it doesn't exist"` (i.e. `--init` controls creation, path still comes from `--db`)
- `cli.py:156, 178, 200, 231, 286, 323, 1386` — `if getattr(args, "pg", None) or os.environ.get("REASONS_PG_CONNINFO"):` — backend selection is env/arg driven

For the wiki output, `api.py:4005` declares `output_dir: str = "wiki"` as a **defaulted parameter**, so callers override it; the name is a relative leaf, and the parent is again CWD unless the caller passes an absolute path. `build_wiki.py`'s excerpt contains `import os`, `import tempfile`, and `_page_name()` sanitization logic but no directory-construction code in lines 1–220 — the path is threaded in.

Other runtime-resolved bases: `hf.py:18` (`HF_TOKEN`), `hf.py:45` (`REASONS_HF_ORG`, default `DEFAULT_HF_ORG`), `llm.py:164,219,225,300` (`LANGFUSE_PUBLIC_KEY`, `GOOGLE_CLOUD_PROJECT`, `GOOGLE_CLOUD_REGION` default `"us-east5"`), `mind_service.py:15-17` (`MIND_SERVICE_URL`, `MIND_AGENT_ID`, `MIND_API_KEY`).

---

## Verdict by directory name

| Base | Baked in? | Effective resolution |
|---|---|---|
| `assets` | **Not found** in sampled matches | — |
| `config` | **Not found** | — |
| `data` | **Not found** | — |
| `cards` | **Not found** | — |
| `exports` | **Not found** | — |
| `wiki` | Relative default only (`api.py:4005`) | Parameter, then CWD |
| `.db` file | Relative filename only (`api.py:31`, `mcp_server.py:36`) | `REASONS_DB` env → CWD walk-up → `--db` default |
| HF cache | No (`hf.py:21`) | `Path.home()` at runtime |

One corroborating negative signal: `pyproject.toml` (35 lines, full file) declares `packages = ["reasons", "reasons_lib"]` and **no `[tool.setuptools.package-data]`**. If a baked `assets/` or `config/` tree shipped with the package, you would normally expect that stanza. Its absence is consistent with "no baked data directory," but it's weak evidence on its own — data could live outside the distribution.

---

## The real finding (and it's not "baked paths")

Nothing is baked, but the design is **CWD-relative by default**, which is a different hazard with the same blast radius. Because `DEFAULT_DB = "reasons.db"` and `Storage` does `Path(db_path)` → `sqlite3.connect`, invoking `reasons` from a subdirectory silently creates or opens a *different* database there. `mcp_server.py:31` acknowledges this explicitly — "Walk up from cwd looking for reasons.db, matching CLI behavior" — so the walk-up is a deliberate mitigation for the MCP entry point, but the CLI itself relies on `--db` / `REASONS_DB` for determinism.

The audit question asked whether bases are "baked in rather than composed at runtime." Answer: composed. The latent issue is that the default base is *ambient* (CWD) rather than *explicit*.

---

## What's missing from these observations

1. **107 of 137 `literal_base_name_occurrences` rows are not shown**, and the listing appears truncated after `cli.py:3825` (roughly `reasons/` files through the `c` range). Any `"assets/…"` literal in `construct/`, `export_*`, `import_*`, `pg_*`, `tests/`, or `scripts/` would be invisible here. The `reasons/` prefix on every match suggests the scan covered one directory only.
2. **`api.py` around line 4005** — the `output_dir="wiki"` default needs its surrounding function read to confirm whether it is joined with anything before use.
3. **`build_wiki.py` lines 220–645** — the excerpt stops in `_format_node`; the actual `os.makedirs` / `open(f"{output_dir}/{page}")` calls live later.
4. **`export_card.py` and `export_markdown.py`** — no output-path logic in the excerpts; `export_card.py:145` is only a README table row.
5. **No `tests/` or `scripts/` observations**, which is where baked fixture paths (`"tests/fixtures/…"`) typically hide and would be a legitimate finding.
6. The `expanduser|__file__|XDG` alternatives in `runtime_base_resolution` returned **no** visible matches — worth confirming rather than inferring.

Recommended narrowing for a re-run: require literals to be *arguments* to a path-consuming call, e.g. `(open|Path|sqlite3\.connect|os\.path\.(join|dirname|abspath)|makedirs)\(\s*["']` , and drop `\.join\(` in favor of `os\.path\.join\(|Path\(.*\)\s*/`.

---

## Topics to Explore

- [file] `reasons/storage.py` — Read lines 260–516 to confirm `save()`/`load()` never construct a path internally; `Storage.__init__` is the only place `db_path` should appear
- [function] `reasons/api.py:build_wiki` — Confirm how `output_dir: str = "wiki"` (line 4005) is joined and whether `os.makedirs` is CWD-relative
- [function] `reasons/mcp_server.py:find_db` — The CWD walk-up at lines 31–36 is the only explicit base-resolution routine; check its termination and `REASONS_DB` precedence
- [general] `cwd-relative-db-resolution` — Enumerate every call site that relies on the `"reasons.db"` default to assess how many commands break when invoked from a subdirectory
- [diff] `pyproject.toml` — If `[tool.setuptools.package-data]` is added later, that would signal a shift from runtime-composed to packaged/baked data paths

## Beliefs

- `storage-never-prepends-a-base-dir` — `Storage.__init__` wraps the caller's `db_path` in `Path()` and passes it unchanged to `sqlite3.connect`; no module-level base directory is referenced
- `reasons-db-default-is-cwd-relative` — `api.DEFAULT_DB = "reasons.db"` is a bare filename, so the effective directory is the process CWD unless `--db` or `REASONS_DB` supplies a path
- `REASONS_DB-env-overrides-cwd-walkup` — `mcp_server.py:32-33` returns `os.environ["REASONS_DB"]` before the CWD walk-up at line 36, making the env var strictly higher precedence
- `sources-literal-matches-are-json-keys` — The `"sources"` hits in `api.py:990,1933,2343`, `cli.py:591-593`, and `build_wiki.py:86` are dict/JSON field names, not filesystem paths
- `slash-literal-scan-is-dominated-by-non-paths` — All 30 sampled `slash_string_literals` are f-string formatting, docstrings, URLs, or HTTP routes; the only filesystem case (`hf.py:21`) is composed via `Path.home()`
- `wiki-output-dir-is-a-defaulted-parameter` — `api.py:4005` declares `output_dir: str = "wiki"` as a function default, so the output base is caller-supplied rather than baked
- `pyproject-declares-no-package-data` — `pyproject.toml` lists `packages = ["reasons", "reasons_lib"]` with no `[tool.setuptools.package-data]` stanza, consistent with shipping no baked data directory
