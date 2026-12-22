---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-21
---

# Topic: The repo echoes `schema_version` but never validates it; worth tracing where version negotiation is actually enforced

# `schema_version` Is a Stamp, Not a Contract

Your suspicion is confirmed — and it's actually stronger than "echoes but never validates." There is **no version negotiation layer anywhere in this repo**, and the only thing resembling enforcement is a unit test that pins the constant so it can never be bumped. The compatibility "policy" is *freezing the version*, not *checking it*.

## Where the value comes from and where it goes

`SCHEMA_VERSION = "1.0"` is defined exactly once, at `reasons/metadata.py:11`. Every producer derives from it:

- `build_meta()` (`reasons/metadata.py:49`) embeds it in the in-memory meta dict (documented at `reasons/metadata.py:37`; carried on the network object at `reasons/network.py:25`).
- `reasons/storage.py:229` writes `("schema_version", SCHEMA_VERSION)` into the SQLite meta table.
- `reasons/pg.py:151` writes it into Postgres (importing the constant at `reasons/pg.py:129`).
- `reasons/export_markdown.py:25` and `reasons/export_card.py:68` render it into YAML frontmatter.

Note the exporters **echo the dict, not the constant** — they interpolate `meta["schema_version"]`. So whatever the dict holds after a load/import propagates verbatim on re-export.

## The read-side chokepoints: presence, not provenance

Only four sites touch an *incoming* `schema_version`, and they share an identical idiom — `for key in ("schema_version", "project_name", "created_at"):` — at `reasons/import_beliefs.py:183`, `reasons/api.py:2199`, `reasons/pg.py:2252`, and `reasons/pg.py:2400`.

Two observations about this idiom:

1. The tuple mixes a version, a name, and a timestamp — exactly the keys `build_meta`'s docstring lists. A loop written this way is almost certainly doing uniform per-key work (presence check or copy), because *value validation* of `schema_version` can't share a loop body with `project_name` — there's nothing to compare a name against.
2. The enforcement-vocabulary search (`unsupported|mismatch|incompatible`) returns **zero matches repo-wide**. A rejection path would very likely use at least one of those words.

And the one load path that touches versions does the *opposite* of enforcement: `reasons/storage.py:360` runs `meta.setdefault("schema_version", SCHEMA_VERSION)`. A legacy file with no version isn't flagged — it's silently back-stamped as current. The field can actively lie about provenance.

## No negotiation layer, including MCP

The search for `protocolVersion|protocol_version|negotiat` also returns zero matches. `reasons_lib/mcp_server.py` and `reasons_lib/mcp_client.py` are `import *` shims onto `reasons/mcp_server.py` / `reasons/mcp_client.py`, and even those real modules contain no handshake vocabulary. There is no external boundary at which a version is negotiated.

## The tests confirm the blind spot

Every test treats `schema_version` as data, not contract:

- `tests/test_metadata_extended.py:51` (`test_schema_version_constant`) asserts `SCHEMA_VERSION == "1.0"` — this **pins the constant**. Ironically, it's the repo's only enforcement, and it guards against *developers bumping the version*, not against *data arriving with the wrong one*.
- `tests/test_metadata.py:134-136` hand-writes frontmatter with `"1.0"`, parses it, asserts the parse round-trips — parser fidelity, not validation.
- `tests/test_metadata_extended.py:80` asserts export→import→re-export preserves the value — but this passes whether import *preserves* the source version or *re-stamps* via `build_meta()`, so it's silent on validation.
- The HF fixtures (`tests/test_hf_default_org.py:20`, `tests/test_import_hf.py:17`) hardcode `"1.0"`. If the constant ever bumped, these would become old-version imports and every test would still pass.

No test anywhere feeds a foreign version (`"0.9"`, `"2.0"`) into an import path.

## So where is negotiation enforced? Nowhere.

The system's strategy is implicit: the schema is frozen at `"1.0"`, all writers derive from one constant, and readers treat `schema_version` as a *required key whose value is never inspected*. The moment someone bumps `SCHEMA_VERSION` — or imports a foreign file — nothing detects it, and `storage.py:360`'s `setdefault` would relabel old rows as the new current version. If enforcement were added, the natural homes are the four import loops, a validator in `reasons/metadata.py` next to `build_meta()`, or the MCP boundary.

## Limits of this analysis

1. **Loop bodies are unread.** We only have the `for` statements; a body could raise with vocabulary outside the searched words (`"expected"`, `"unknown"`, bare `ValueError`). The heterogeneous-keys argument plus zero vocabulary matches makes this unlikely, but it's inference, not proof.
2. **`reasons/mcp_server.py` / `reasons/mcp_client.py` are unread** — only the `reasons_lib/` shims were opened. Greps suggest no handshake, but the modules weren't inspected.
3. **Preserve-vs-restamp on import is unknown** — it determines how a mismatched version propagates on re-export; the round-trip test passes either way.
4. **No search for other enforcement vocabulary** (`raise`, `ValueError`, `warn`, `"expected"`).

## Topics to Explore

- [function] `reasons/metadata.py:build_meta` — The sole meta constructor; check whether it accepts an incoming version or always stamps the constant, and whether `metadata.py` exports any validator the literal-string grep wouldn't surface.
- [file] `reasons/import_beliefs.py` — Read the loop body at line 183; this is the decisive evidence for whether the shared key-tuple idiom is presence/copy logic or hides a value comparison.
- [file] `reasons/storage.py` — Compare the meta write at line 229 with the `setdefault` backfill at line 360 to understand when loaded data gets silently re-stamped as current.
- [file] `reasons/mcp_server.py` — The real MCP implementation behind the `reasons_lib` shim; verify whether any payload validation occurs at the external boundary despite zero `protocolVersion` matches.
- [general] `version-bump-impact` — Trace what actually breaks if `SCHEMA_VERSION` becomes `"1.1"`: the pinned-constant test, hardcoded `"1.0"` fixtures, and which import/DB paths would accept old-stamped data without complaint.

## Beliefs

- `schema-version-value-never-validated-at-runtime` — No code path compares an incoming `schema_version` against `SCHEMA_VERSION`; repo-wide searches for "unsupported", "mismatch", and "incompatible" return zero matches.
- `storage-setdefault-backfills-missing-schema-version` — `reasons/storage.py:360` stamps the current `SCHEMA_VERSION` onto loaded data whose meta lacks the field, silently relabeling legacy files as current.
- `test-suite-pins-schema-version-at-1.0` — `tests/test_metadata_extended.py:51` asserts `SCHEMA_VERSION == "1.0"`, so the repo's only enforcement blocks constant bumps rather than rejecting foreign incoming data.
- `no-test-exercises-foreign-schema-version` — Every test fixture and assertion uses `"1.0"` or `SCHEMA_VERSION`; no test feeds an import path data stamped with a different version.
- `exporters-echo-meta-dict-schema-version` — `reasons/export_card.py:68` and `reasons/export_markdown.py:25` interpolate `meta["schema_version"]` rather than the constant, so whatever the dict holds — including a value carried through import — is written verbatim on export.
