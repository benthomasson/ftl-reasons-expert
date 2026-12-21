---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-20
---

# Topic: How `.stem` differs from `.name` and why `storage.py` prefers it for project names

# `.stem` vs `.name` — and why `storage.py` uses `.stem` for project names

## 1. The pathlib distinction

Both are attributes of `pathlib.Path` that inspect the **final path component**, but they disagree about the extension:

| `Path(...)` | `.name` | `.stem` | `.suffix` |
|---|---|---|---|
| `/home/u/reasons.db` | `reasons.db` | `reasons` | `.db` |
| `my.project.sqlite` | `my.project.sqlite` | `my.project` | `.sqlite` |
| `archive.tar.gz` | `archive.tar.gz` | `archive.tar` | `.gz` |
| `reasons` (no extension) | `reasons` | `reasons` | *(empty)* |
| `.hidden` | `.hidden` | `.hidden` | *(empty)* |

Three behaviors matter:

1. **`.name` keeps the suffix; `.stem` drops it.** The invariant `p.name == p.stem + p.suffix` always holds.
2. **Only the *last* suffix is stripped** — `archive.tar.gz` → `archive.tar`, not `archive`.
3. **When there's no suffix, `.stem == .name`.** A leading dot (dotfiles) is *not* treated as a suffix separator, so `.hidden` keeps its dot in both.

So `.stem` is the "logical filename" and `.name` is the "physical filename."

## 2. The two call sites in `reasons/storage.py`

`storage.py` derives a default project name from the database file in exactly two places:

- **Line 227:** `project_name = self._project_name or self.db_path.stem` — an explicitly set name wins; the stem is a *fallback*. Note the `or`: an empty-string `_project_name` also falls through to the stem.
- **Line 361:** `meta.setdefault("project_name", self.db_path.stem)` — when persisting metadata (presumably into the `network_meta` key/value table declared in `SCHEMA`, fed by `build_meta` from `.metadata`), the stem fills in only if the key is *absent*. Unlike line 227's `or`, `setdefault` will **not** replace a pre-existing empty string — a subtle semantic difference between the two sites.

The observations only read lines 1–120, so the enclosing method names aren't visible, but the shapes are recognizable: line 227 looks like a `project_name` accessor, line 361 like the meta-persistence path.

## 3. Why `.stem` is the right choice here

The module docstring (lines 1–4) says this is a **SQLite database** — so the file conventionally carries a `.db` / `.sqlite` tail. The project name is a **logical identity**; the filename is a **physical artifact**. Using `.stem`:

1. **Keeps the storage format out of the identity.** The project stored in `reasons.db` is named `reasons`, not `reasons.db` — otherwise the format suffix leaks into the `network_meta` table and whatever renders `project_name` downstream.
2. **Survives extension renames.** Renaming `project.db` → `project.sqlite` changes `.name` but not `.stem`, so the derived identity is stable across file-format or convention changes.
3. **Never does worse than `.name`.** For extensionless paths the two coincide (see table), so `.stem` is the strictly safer default.
4. **Centralizes extension handling in pathlib.** The searches found *zero* uses of `.suffix`, `with_suffix`, or hardcoded `.db` — no manual string slicing. `.stem` is the single point where the extension is dealt with, delegated to the standard library.

## 4. Edge cases this choice exposes

- Multi-dot filenames: `my.project.db` → project name `my.project` (only the last suffix goes).
- Dotfile databases: `.reasonsdb` → project name `.reasonsdb` (leading dot is preserved, not stripped).

Unrelated but worth disambiguating: the `FTS_TOKENIZE = "porter unicode61"` comment near the top uses "stem" in the *linguistic* sense (Porter word stemming for full-text search). That has nothing to do with `Path.stem`.

## 5. What the observations don't tell us

- **The enclosing symbols for lines 227 and 361** — lines 120–516 were never read, so we don't know the method names or how `_project_name` / `db_path` are initialized.
- **The `[Pp]roject` search is demonstrably broken.** It reported 0 matches in `storage.py`, yet both `.stem` hits *literally contain* `project_name` in the same file. Treat its "no other project logic" conclusion — and the 0-match test search — as unreliable.
- **No consumers of `project_name`** are visible (CLI output, exports, `build_meta`), so the downstream cost of extension leakage is inferred, not observed.
- **No suffix enforcement** on `db_path` appears anywhere, so the edge cases above are reachable.

## Topics to Explore

- [file] `reasons/storage.py` — Read lines ~200–380 to identify the methods enclosing lines 227 and 361, plus `__init__` to see how `db_path` and `_project_name` are set.
- [function] `reasons/metadata.py:build_meta` — Builds the meta dict that line 361's `setdefault` mutates; reveals which keys pre-exist and when the stem fallback actually fires.
- [general] `project-name-consumers` — Trace where `project_name` is read (CLI banners, export filenames, `network_meta` queries) to see the concrete impact of extension leakage.
- [general] `pathlib-suffix-semantics` — Verify `stem`/`suffix` behavior for `archive.tar.gz`, dotfiles, and extensionless names in a REPL; only the last suffix is stripped.
- [general] `db-extension-conventions` — Check CLI argument parsing and docs for whether `db_path` is expected to end in `.db`, since no suffix validation appeared in the searched code.

## Beliefs

- `stem-strips-only-last-suffix` — `Path.stem` removes only the final suffix: a DB file named `my.project.db` yields project name `my.project`, and `archive.tar.gz` yields stem `archive.tar`.
- `stem-equals-name-when-suffixless` — When `db_path` has no suffix, `db_path.stem == db_path.name`, so choosing `.stem` never produces a worse result than `.name`.
- `explicit-project-name-overrides-stem` — At `reasons/storage.py:227`, `self._project_name or self.db_path.stem` means the stem is used only when `_project_name` is unset or an empty string.
- `meta-setdefault-fills-only-missing-key` — At `reasons/storage.py:361`, `setdefault` writes the stem-derived name only when the `project_name` key is absent from the meta dict; an existing value (even an empty string) survives.
- `stem-decouples-project-name-from-extension` — Renaming the database file's suffix (e.g., `.db` → `.sqlite`) changes `db_path.name` but leaves the stem-derived project name unchanged.
