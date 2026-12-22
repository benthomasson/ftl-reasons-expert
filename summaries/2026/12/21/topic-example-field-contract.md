---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: Explore how `example` is stored in node metadata and rendered under `"Example:"` by the CLI.

# How `example` Is Stored in Node Metadata and Rendered by the CLI

## The short version

`example` is a free-form string stored under the `"example"` key of a **per-node metadata dict**. The CLI's `add` command accepts `--example` and forwards it to `api.add_node(example=...)`; `api.show_node()` returns it at `node["metadata"]["example"]`; and the `show` command renders it with exactly one statement, at `reasons/cli.py:575`:

```python
print(f"\nExample:\n  {indented}")
```

When no example is provided, the key is **omitted from metadata entirely** and the `"Example:"` section never prints.

```
reasons add n1 "A belief" --example "x = 1"        reasons/cli.py (add subcommand)
        │
        ▼
api.add_node("n1", "A belief", example="x = 1")   reasons/api.py
        │   "example" inserted into the node's metadata dict
        ▼
storage (SQLite/PostgreSQL)
        │
reasons show n1  →  api.show_node("n1")
        │   node["metadata"]["example"]
        ▼
print(f"\nExample:\n  {indented}")                reasons/cli.py:575
```

## 1. First, disambiguate: there are two "metadata" concepts

The grep hit at `reasons/metadata.py:40` is a **red herring**. That module builds *project-level export metadata* — its `build_meta(project_name, node_count, created_at)` returns `schema_version`, `created_at`, `updated_at`, `node_count`, and `generator` fields. The `"Example:"` at line 40 is just prose starting a usage example in `build_meta`'s docstring. `reasons_lib/metadata.py` is a 3-line backwards-compatibility shim re-exporting `reasons.metadata` — equally uninvolved.

The `example` we care about lives in the **per-node** metadata dict — the `node["metadata"]` mapping returned by `api.show_node`, where it sits alongside keys like `access_tags`. The lowercase-`example` grep over the metadata modules returning **0 hits** actually corroborates this: the node-level key isn't constructed in those modules at all; it must be built inside `reasons/api.py` (or storage code we haven't read).

Triage of the nine `"Example:"` grep matches:

| Match | What it actually is |
|---|---|
| `reasons/metadata.py:40` | Docstring prose inside `build_meta` — red herring |
| `reasons/api.py:4764` | Docstring showing `["belief-1", "belief-3"]` — illustrating a *list-of-node-IDs* field, unrelated |
| `reasons/cli.py:575` | **The only runtime rendering code** |
| `tests/test_example.py` (6 hits) | Contract assertions pinning the behavior |

## 2. Storage: an optional key in the per-node metadata dict

The implementation of `add_node` wasn't retrieved, but `tests/test_example.py` pins down its contract precisely:

- **Round-trip:** `api.add_node("n1", "Node one", example="x = 1 + 2", db_path=db)` (line 33) → `api.show_node("n1")["metadata"]["example"] == "x = 1 + 2"` (line 36). So `add_node` accepts an `example` kwarg that survives persistence.
- **Absence semantics:** with no `example`, the test asserts `"example" not in node["metadata"]` (line 42) — the key is *omitted*, never `None` or `""`. Consumers must use `.get()` / `in` checks, and the renderer can gate on presence.
- **Sibling keys:** `example` and `access_tags` coexist in the same dict (lines 46–50) — `example` is just one entry in a general per-node key-value mapping.
- **Multi-line values pass through:** a three-line snippet (line 83) is stored and shown back as three lines — no evident flattening or escaping.

## 3. CLI ingestion: `--example` on `add`

`run_cli("add", "n1", "A belief", "--example", "reasons add n1 'A belief'", ...)` (lines 56–59) results in `node["metadata"]["example"] == "reasons add n1 'A belief'"` (line 62) — the flag's value is forwarded **verbatim**, quotes included, into the metadata key.

One anomaly worth flagging: the search for lowercase `example` in `reasons/cli.py` returned **0 matches**, which is impossible given that `cli.py:575` literally contains `"Example:"` and the tests pass `--example` to the CLI. Those zero-hit searches were evidently mis-scoped (likely case-sensitive or otherwise broken) — treat them as unreliable. Consequently we never saw the argparse wiring for `--example`, only its behavior.

## 4. Rendering: one print statement at `reasons/cli.py:575`

From `print(f"\nExample:\n  {indented}")` plus the tests, the output contract is:

```
(blank line)
Example:
  x = 1
  y = 2
  print(x + y)
```

- A **blank line precedes the header** (the leading `\n` in the f-string).
- The header `Example:` is flush-left on its own line (the test matches it with `line.strip().startswith("Example:")`, line 91).
- **Every body line is indented.** The literal `"  "` in the f-string indents the first line; `indented` must supply the join for lines 2+. Whether it's `textwrap.indent(example, "  ")` (which would give the *first* line 4 spaces) or something like `example.replace("\n", "\n  ")` (uniform 2 spaces) can't be distinguished — the test only asserts `startswith("  ")` (line 102).
- **Line-count fidelity:** a 3-line example yields exactly 3 captured lines (line 101). The test's parser (lines 87–100) captures 2-space-indented lines, skips blanks, and stops at the first flush-left non-blank line — so the example block is terminated by the next section of `show` output or end of output.
- **Gated:** for a node without an example, `"Example:"` never appears in stdout (line 109) — line 575 must sit inside a conditional (e.g., `if example:` / `if "example" in metadata:`).
- **Verbatim content:** `"x = func()"` appears unmodified in stdout (line 79).

## 5. What the observations don't cover

- The bodies of `reasons/api.py:add_node` / `show_node` — where `example` enters the metadata dict, any validation, and how the dict is serialized into SQLite/PostgreSQL.
- The `show` handler surrounding `cli.py:575` — how `indented` is computed and the exact guard condition.
- Whether `update` supports `--example`: the test module docstring (line 1) claims "add, update, and show," but only `TestAddNodeExample` (line 30), `TestCmdAddExample` (line 53), and `TestCmdShowExample` (line 72) exist — either update coverage is missing or the docstring is stale.
- Lines 40–56 of `reasons/metadata.py` (only 40 of 56 lines were read), though its stated purpose suggests they're export-related.

## Topics to Explore

- [function] `reasons/api.py:add_node` — See where the `example` kwarg is inserted into the node's metadata dict, whether it's validated (type, multiline handling), and how metadata reaches the database.
- [function] `reasons/api.py:show_node` — The read side of the contract: how metadata is deserialized so `node["metadata"]["example"]` round-trips, and how key absence is preserved.
- [file] `reasons/cli.py` — Read the `show` handler around line 575 to learn how `indented` is built (textwrap vs. string replace) and what condition guards the print; also find the `add` subcommand's `--example` argparse wiring that the broken search missed.
- [general] `update-command-example-flag` — The test docstring promises `--example` on update, yet no update tests exist; verify whether `reasons update` can set or replace an example.
- [general] `node-metadata-persistence` — How per-node metadata dicts (`example`, `access_tags`) are serialized into SQLite/PostgreSQL rows — JSON blob column, join table, or something else.

## Beliefs

- `example-omitted-when-unset` — When `api.add_node` is called without `example`, the resulting node metadata contains no `"example"` key at all — never `None` or an empty string (`tests/test_example.py:42`).
- `example-rendering-requires-metadata-key` — The CLI `show` command prints the `"Example:"` header only when the node's metadata contains an example; for nodes without one, the string `"Example:"` never appears in stdout (`tests/test_example.py:109`).
- `cli-example-flag-maps-to-metadata-key` — The value passed to `reasons add --example` is stored verbatim as `node["metadata"]["example"]` via `api.add_node` (`tests/test_example.py:57-62`).
- `multiline-example-preserved-line-wise` — A multi-line example renders as exactly one indented output line per source line, each prefixed with at least two spaces (`tests/test_example.py:81-102`).
- `build-meta-is-export-metadata` — `reasons/metadata.py:build_meta` produces project-level export metadata (schema_version, project_name, node_count, generator) and does not construct, validate, or store the per-node `example` field.
