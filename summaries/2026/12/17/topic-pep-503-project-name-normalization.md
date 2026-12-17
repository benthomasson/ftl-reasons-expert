---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-17
---

# Topic: Defines how `ftl_reasons` / `ftl.reasons` / `ftl-reasons` all normalize to `ftl-reasons`; required to correctly match `requires_dist` keys.

## Explanation

### What the observations actually show

The prompt frames this as "defines how `ftl_reasons` / `ftl.reasons` / `ftl-reasons` all normalize to `ftl-reasons`," but the observations do **not** support that framing. In fact, they show the opposite: there is no normalization logic in this codebase, and there is no `requires_dist` matching logic at all.

Three pieces of evidence:

1. **`find_requires_dist_handling` returned `total_count: 0`** — no file in the scanned codebase references `requires_dist`, `Requires-Dist`, or any variant. The premise of the prompt ("required to correctly match `requires_dist` keys") describes behavior that does not exist in the observed code.

2. **`find_package_name_normalization` returned `total_count: 0`** — there is no call to `packaging.utils.canonicalize_name`, no `re.sub(r"[-_.]+", "-", ...)`, no PEP 503 canonicalization helper, and no ad-hoc normalizer. Nothing in the observed code collapses `.` or `_` into `-`.

3. **`reasons/metadata.py` hardcodes the canonical form.** The only "normalization" that happens is that the code simply never uses the alternate spellings. `_get_generator()` (lines 13–21) always:

   ```python
   v = version("ftl-reasons")          # line 18 — canonical form, hardcoded
   return f"ftl-reasons/{v}"           # line 21 — canonical form, hardcoded
   ```

   It never accepts a user-supplied name, never iterates over candidates, and never rewrites input. So `ftl_reasons` / `ftl.reasons` / `ftl-reasons` do not "all normalize to `ftl-reasons`" in this repo — the repo only ever *emits* `ftl-reasons`.

### Where the real normalization must be happening

The one place the three spellings *would* be treated as equivalent is inside the standard library:

- `importlib.metadata.version("ftl-reasons")` (line 18) — CPython's `importlib.metadata` performs PEP 503 normalization internally on the requested name and on the distribution names it discovers in `site-packages`. That is why a wheel published as `ftl_reasons`, `ftl.reasons`, or `ftl-reasons` would be found by the literal query `"ftl-reasons"`.

That normalization is a **stdlib guarantee, not a codebase guarantee**. The codebase is simply a well-behaved PEP 503 consumer that always passes the canonical form.

### Why the "`requires_dist` keys" premise is unsupported

`requires_dist` is the key that the `importlib.metadata` / PEP 566 `Requires-Dist:` metadata (and `packaging.metadata.Metadata.requires_dist`) exposes. If a downstream consumer were iterating `Requires-Dist:` entries from a built wheel and comparing them to a package name derived from a source file, it would need to canonicalize both sides — because PEP 508 allows any of the three separators in the left-hand side of a requirement specifier.

But nothing in the observations shows such a consumer:
- No code reads `importlib.metadata.requires(...)`.
- No code reads `distribution(...).requires`.
- No code parses `Requires-Dist:` blocks.
- No code compares a `requires_dist` value against `ftl-reasons`.

So the claim "required to correctly match `requires_dist` keys" is **not demonstrated by the codebase snapshot**; it is a statement about what a *hypothetical future* consumer would need, not about what exists.

### What the hardcoding *does* guarantee today

The consistent use of `ftl-reasons` across all observable surfaces:

- **Metadata generator string** — `reasons/metadata.py:13-21` emits `"ftl-reasons/<version>"`.
- **CLI version output** — `reasons/cli.py:3395` uses `_pkg_version('ftl-reasons')`.
- **Docs / install hints** — `reasons/cluster.py:6,30`, `reasons/llm.py:210,217,254`, `reasons/mcp_server.py:1,20` all spell it `ftl-reasons[...]`.
- **Tests pin the hyphenated form only** — `tests/test_metadata.py:22,45,115`, `tests/test_metadata_extended.py:55,143`, `tests/test_export_card.py:107`, `tests/test_pg_dispatch.py:111`, `tests/test_roundtrip.py:262,265`. No test asserts that `ftl_reasons` or `ftl.reasons` gets produced or accepted.

In other words, the codebase is internally consistent by **discipline (always spell it `ftl-reasons`)**, not by **conversion (normalize all spellings)**. Those are different properties, and only the first is evidenced.

### What's missing if you want to answer the prompt as written

To truly document "how the three spellings normalize," you would need one of:

1. A `packaging.utils.canonicalize_name` call (or equivalent PEP 503 regex) somewhere in the codebase.
2. A code path that reads `Requires-Dist:` entries and compares them against a project name.
3. A test asserting `canonicalize_name("ftl_reasons") == canonicalize_name("ftl.reasons") == "ftl-reasons"`.

None of these appear in `find_requires_dist_handling`, `find_package_name_normalization`, or `reasons/metadata.py`. If those exist, they live outside the searched paths (e.g., a build script, a `pyproject.toml` resolver, or a `packaging` wrapper module not covered by the grep pattern). The snapshot provided does not contain them.

## Topics to Explore

- [function] `reasons/metadata.py:_get_generator` — The single source of truth for the generator string; hardcodes `ftl-reasons` and delegates name resolution to `importlib.metadata.version`.
- [file] `pyproject.toml` — To confirm the declared distribution name is itself spelled `ftl-reasons` (which would make any downstream `Requires-Dist:` matching trivial).
- [general] `pep-503-canonicalization` — How `importlib.metadata` and `packaging.utils.canonicalize_name` collapse `.`, `_`, `-` to `-`; this is the behavior the prompt is describing, but it's not in this repo.
- [general] `requires-dist-consumers` — Search the broader repo (or any downstream tool) for `requires`, `distribution(...).requires`, or `requires_dist` to find where the claimed "matching" logic actually lives.
- [file] `tests/test_roundtrip.py` — Lines 262–265 exercise a `ftl-reasons` repo key in markdown round-trips; a good spot to see the canonical spelling enforced in tests.

## Beliefs

- `generator-string-hardcodes-hyphenated-name` — `_get_generator` in `reasons/metadata.py:13-21` always returns a string beginning with `"ftl-reasons/"`, regardless of how the installed distribution was named upstream.
- `version-lookup-uses-canonical-form` — `reasons/metadata.py:18` calls `importlib.metadata.version("ftl-reasons")` with the PEP 503 canonical spelling, delegating name normalization to the stdlib.
- `no-requires-dist-handling-exists` — The codebase snapshot contains zero references to `requires_dist` (search returned `total_count: 0`), so any claim that this repo matches `requires_dist` keys is unsupported by the code.
- `no-in-repo-pep-503-normalizer` — There is no call to `canonicalize_name` and no `re.sub` collapsing `[-_.]` to `-` anywhere in the observed files (search returned `total_count: 0`).
- `tests-assert-only-hyphenated-form` — All generator-string assertions (`tests/test_metadata.py:22,45,115`, `tests/test_metadata_extended.py:55,143`, `tests/test_export_card.py:107`) check for the literal `"ftl-reasons/"` prefix; none test acceptance of `ftl_reasons` or `ftl.reasons`.
