---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-25
---

# Line 65 in reasons/export_card.py

# Line 65: `# --- YAML frontmatter ---` in `export_card`

Line 65 is a **section marker comment** inside `export_card()`. It doesn't execute anything — it draws the boundary between the function's two phases: **stats computation** (lines 46–63) and **output serialization** (line 66 onward). Everything after this comment assembles the returned document as a flat list of strings, starting with the YAML frontmatter block that HuggingFace-style cards put between `---` fences at the top of `README.md`. The explanation below covers the full function, with emphasis on the frontmatter block this line introduces.

## 1. Purpose

`export_card()` renders a belief network as a **HuggingFace-compatible "EEM card"**: a single Markdown document with machine-readable YAML frontmatter (schema version, license, tags, belief statistics) followed by a human-readable body (stats table, CLI usage, file inventory, quality summary). Line 65 marks where that document assembly begins. It exists because the card must be publishable to a HF dataset repo, where the hub parses the frontmatter for metadata — so the function needs both a machine-readable header and a readable body, built from the same computed stats.

## 2. Contract

**Preconditions** (assumptions *not* enforced by the type system):

- `network.meta` is a mapping supporting `.get` with keys `"project_name"` and `"created_at"` (missing keys tolerated via `.get`).
- `network.nodes` is a dict of node-id → node, where each node has a `truth_value` attribute and a `justifications` attribute (list or None), and optionally `supporting_justification` (an int index or None).
- `truth_value` is effectively **binary**: anything that isn't exactly `"IN"` is counted as `"OUT"` (line 54–55). A hypothetical `"UNDEC"` node silently inflates `beliefs_out`.
- `network.nogoods` supports `len()`.
- `build_meta()` returns a dict containing at least `"schema_version"`, `"project_name"`, and `"generator"` — accessed with `[]`, so missing keys raise `KeyError`.
- All user-supplied strings (`license`, `domain` items, `source_repos` items, `base_network`) are **YAML-safe plain scalars**: no `": "`, no leading `-`, `?`, `&`, `*`, `#`, etc. Several are interpolated unquoted (see Algorithm), so unsafe values corrupt the frontmatter with no error raised here.
- The justification graph is either acyclic or only mildly cyclic (see Error Handling re: recursion depth), and antecedent node IDs referenced by justifications may dangle (`_node_depth` treats missing nodes as depth 0 rather than raising).

**Postconditions**: returns a complete, non-empty `str` containing one frontmatter block delimited by `---` lines plus a Markdown body. The output is deterministic for a given network (Python dict ordering), except that `max_depth` on cyclic graphs can depend on node insertion order.

**Invariants**: frontmatter always contains exactly one `license:` key, `domain:` and `source_repos:` keys in either block style or inline `[]`, and a closing `---` followed by a blank line before the body.

## 3. Parameters

| Parameter | Type | Default | Notes |
|---|---|---|---|
| `network` | `Network` | required | The only required argument; duck-typed at runtime — see contract above. |
| `domain` | `list[str] \| None` | `None` | Domain tags for frontmatter. Falsy (None or `[]`) → emits `domain: []`. If a *string* is passed instead of a list, `for d in domain` iterates characters, emitting one bogus YAML list item per character — the type hint does not prevent this. |
| `license` | `str` | `"mit"` | Emitted **unquoted** as `license: {license}`. Should be an SPDX-style identifier HF recognizes. Note: the name shadows CPython's `site` builtin `license` object — harmless in this scope, but a lint-level smell. |
| `base_network` | `str] \| None` | `None` | Parent EEM identifier. Emitted quoted (`"..."`) or as `null` when falsy. |
| `source_repos` | `list[str] \| None` | `None` | Source repo identifiers; same block-vs-`[]` behavior and same string-iteration hazard as `domain`. |

## 4. Return Value

Returns a `str` — the full card contents. The list ends with `""`, so `"\n".join(lines)` produces a document ending in exactly **one trailing newline** (`...\n<license>\n`), ready for `Path.write_text()` without modification. There is no error channel: for any input the function can't handle, it raises rather than returning a partial card or sentinel. Callers must handle exceptions themselves and are responsible for writing the string to disk (typically `README.md`).

## 5. Algorithm

1. **Metadata** (46–52): `build_meta()` is called with the project name, node count, and created-at pulled from `network.meta`. `project_name` falls back to `"eem"` if the meta result is falsy.
2. **Stats** (53–63): `total`, `in_count` (nodes with `truth_value == "IN"`), `out_count = total - in_count`, `premises` (nodes with falsy `justifications` — empty list *or* None), `derived`, `nogood_count`, `max_depth` via a shared-memo scan of `_node_depth` over all node IDs (`default=0` for empty networks), and `retraction_pct` (integer-formatted percentage, guarded against division by zero).
3. **Frontmatter assembly** (65–101, the block line 65 labels): builds a line list:
   - Opening `---`, then `schema_version` and `project_name` **quoted**, and the literal `type: eem`.
   - `domain`: block style (`domain:` + `  - <tag>` per item) if non-empty, otherwise flow style `domain: []`.
   - `license:` interpolated **unquoted**.
   - `base_network`: quoted string or `null`.
   - `source_repos`: block or `[]`.
   - Numeric stats (`beliefs_total`, `beliefs_in`, `beliefs_out`, `premises`, `derived`, `nogoods`), then `generator` **unquoted**, then the closing `---` and a blank separator line.
4. **Markdown body**: title derived from `project_name` (`-`/`_` → spaces, `.title()`-cased), a Stats table, "How to Use" CLI snippets, a Files table asserting a specific repo layout (`network.json`, `reasons.db`, `README.md`), a Quality summary, a limitations disclaimer, and the license.
5. **Join** (final line): `"\n".join(lines)`.

Sample frontmatter produced after line 65:

```yaml
---
schema_version: "1.0.0"
type: eem
project_name: "my-project"
domain:
  - reasoning
license: mit
base_network: null
source_repos: []
beliefs_total: 42
beliefs_in: 40
beliefs_out: 2
premises: 10
derived: 32
nogoods: 0
generator: reasons 0.1.0
---
```

Note the deliberate **asymmetric quoting**: `schema_version`/`project_name`/`base_network` are wrapped in quotes (protecting spaces/special chars); `license`, `generator`, `domain` items, and `source_repos` items are bare plain scalars. The stats appear twice — in frontmatter (machine-readable) and in the body table (human-readable) — deliberately redundant for downstream tooling vs. readers.

## 6. Side Effects

**None externally.** The function is pure: it reads `network`, mutates only local objects (`memo` passed into `_node_depth`, the `lines` list), performs no I/O, writes no files, makes no network calls, and does not modify the network. The only "side effect" is on the *caller's* obligations — the returned string must be written somewhere to be useful.

## 7. Error Handling

There is **no try/except anywhere** — the strategy is fail-fast via exceptions:

- `KeyError`: `meta["schema_version"]`, `meta["project_name"]`, `meta["generator"]` — surfaces only if `build_meta` violates its contract.
- `AttributeError`: missing `nodes`/`nogoods`/`meta` on the network, or missing `truth_value`/`justifications` on a node.
- `RecursionError`: `_node_depth` recurses per antecedent; a linear justification chain longer than ~1000 nodes (default recursion limit) crashes. Cycles *are* handled — `memo[nid] = 0` is written **before** recursing, so revisiting an in-progress node returns 0 and terminates the loop (at the cost of order-dependent, undercounted depths on cyclic graphs).
- Guarded against: `ZeroDivisionError` (line 63's `if total > 0`) and `ValueError` from `max()` on an empty sequence (line 61's `default=0`).
- **Silent failure mode**: unsafe strings interpolated unquoted into the frontmatter don't raise here — they produce invalid or misparsed YAML that only breaks downstream when HF (or any YAML parser) reads the card.

## 8. Usage Patterns

Called from an export/publish command that packages a reasons project as a HF dataset repo:

```python
card = export_card(
    network,
    domain=["reasoning", "belief-revision"],
    license="mit",
    source_repos=["github.com/org/repo"],
)
(repo_dir / "README.md").write_text(card)
```

Caller obligations: (a) write the returned string yourself; (b) ensure the repo layout actually matches the hardcoded Files table (`network.json` present, `reasons.db` gitignored); (c) pass YAML-safe, HF-recognized license identifiers and slug-style tags; (d) trust that the advertised `reasons` subcommands (`init`, `import-json`, `search`, `explain`, `show`) exist in the CLI — the card advertises them unconditionally.

## 9. Dependencies

- **Internal**: `reasons.metadata.build_meta` (supplies `schema_version`, `project_name`, `generator` — a hard runtime contract) and `reasons.network.Network` (imported only for the type annotation; access is duck-typed).
- **External**: none. No stdlib imports, and notably **no YAML library** — the frontmatter is hand-rolled with f-strings, which is the root of the escaping assumptions above.

## Topics to Explore

- [function] `reasons/export_card.py:_node_depth` — The memoized recursive depth computation behind `max_depth`; study the cycle-guard (`memo[nid] = 0` pre-seeding) and the `supporting_justification` index fallback.
- [file] `reasons/metadata.py` — Where `schema_version`, `project_name`, and `generator` originate; `export_card` raises `KeyError` if `build_meta` omits them.
- [file] `reasons/network.py` — The `Network`/node/justification model this function duck-types against (`truth_value`, `justifications`, `supporting_justification`, `nogoods`).
- [general] `yaml-injection-safety` — Compare this hand-rolled frontmatter with `yaml.safe_dump` to see exactly which escaping guarantees are being skipped and how a tag like `a: b` breaks the card.
- [general] `huggingface-card-conventions` — Which frontmatter keys (`license`, `tags`, `pretty_name`) HF actually parses and validates, and how unknown keys like `type: eem` are treated.

## Beliefs

- `out-count-classifies-non-in-as-out` — `beliefs_out` is computed as `total - in_count`, so any node whose `truth_value` is anything other than exactly `"IN"` (including `None` or `"UNDEC"`) is counted as OUT.
- `frontmatter-emits-unquoted-scalars` — `license`, `generator`, `domain` items, and `source_repos` items are interpolated into the frontmatter without quotes or escaping; a value containing `": "` or a leading `-`/`#` produces invalid or misparsed YAML.
- `node-depth-memo-breaks-justification-cycles` — `_node_depth` writes `memo[nid] = 0` before recursing into antecedents, so cyclic justification graphs terminate instead of recursing infinitely.
- `export-card-performs-no-io` — `export_card` reads only from `network` and returns the card as a string; writing it to `README.md` is entirely the caller's responsibility.
- `empty-network-produces-zeroed-card` — With zero nodes, `retraction_pct` is `"0%"` (guarded division) and `max_depth` is `0` (via `default=0`), so an empty network still yields a valid card rather than an exception.
