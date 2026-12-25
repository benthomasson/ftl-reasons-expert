---
model: "openai:rits/zai-org/glm-5-3"
date: 2026-12-24
---

# Line 3814 in reasons/cli.py

# `--license` argument of the `publish` subcommand — `reasons/cli.py:3814`

```python
p.add_argument("--license", default="mit", help="License identifier (default: mit)")
```

This is not a function or class — it's a single statement inside `main()` that registers the `--license` option on the `publish` subparser (`p` was assigned the publish parser on line 3809). It exists so that when a user runs `reasons publish`, they can declare what license the published EEM (Epistemic Environment Model — the belief network artifact shared via HuggingFace) carries in its repo card.

## 1. Purpose

The `publish` command uploads the local belief network to a HuggingFace repository under the default org `EEM-Hub`. Part of that upload is a generated model/EEM card (`README.md`) whose metadata includes a license field. This line defines the CLI knob that feeds that field. By defaulting to `"mit"`, it guarantees every publish produces a card with *some* license declared, even when the user doesn't care — a deliberate policy choice: published EEMs are MIT unless stated otherwise.

## 2. Contract

**Preconditions**
- `p` must refer to the `publish` subparser (true between lines 3809–3817).
- This line must execute before `parser.parse_args()` is called (it does — registration is sequential in `main()`).

**Postconditions**
- After parsing, if `args.command == "publish"`, then `args.license` exists and is a `str` — either the user-supplied value or `"mit"`. It is **never** `None` and never absent.

**Invariants**
- The value flows verbatim (no normalization, no case-folding) through `cmd_publish` into `api.publish_hf(license=...)`.
- The argument is scoped to the `publish` subparser only; it is *not* a global flag.

## 3. Parameters

The call itself takes three arguments, with several argparse behaviors left implicit:

| Parameter | Value | Notes |
|---|---|---|
| option string | `"--license"` | No short alias. `dest` derived as `license` (dashes→underscores; single word here). |
| `default` | `"mit"` | Ensures `args.license` is always a populated string. |
| `help` | `"License identifier (default: mit)"` | The default is documented manually in the help text — this codebase does not use `ArgumentDefaultsHelpFormatter`, so argparse would not append it automatically. |

**Implicit argparse settings (the edge cases live here)**
- `action="store"`, exactly one value per flag. Repeating `--license a --license b` → last wins.
- `type` is identity (`str`); no `choices=` restriction — `"mit"`, `"apache-2.0"`, `"MITT"`, or even `--license=` (empty string) are all accepted locally.
- `required=False`; `metavar` auto-generated as `LICENSE` in the usage line.
- `allow_abbrev=True` (argparse default): `--lic` resolves to `--license` since it's the only `--lic*` option on this subparser.

## 4. Return Value

`add_argument` returns an `argparse.Action` object, which is discarded here — the effect is the mutation of `p`. At parse time, the value lands on the `Namespace` at `args.license`. Downstream, `cmd_publish` passes it to `api.publish_hf`, whose result dict must contain `url` and `files_uploaded` keys (printed after upload); a missing key would raise an uncaught `KeyError` in `cmd_publish`.

## 5. Algorithm (data flow)

1. `main()` builds the root parser and `sub = parser.add_subparsers(dest="command")`.
2. Line 3809 creates the `publish` subparser; lines 3810–3817 register its arguments, with line 3814 adding `--license`.
3. `args = parser.parse_args()` — argparse fills `args.license` from the flag or the `"mit"` default.
4. `commands["publish"](args)` dispatches to `cmd_publish`.
5. `cmd_publish` reads it defensively: `license=getattr(args, "license", "mit")` and calls `api.publish_hf(..., license=..., **_backend_kwargs(args))`.
6. `api.publish_hf` (in `reasons/api.py`, not shown here) generates the EEM card with the license stamped into its metadata and uploads network JSON + card to HuggingFace.

Note the **double default**: `"mit"` appears both in the parser (line 3814) and in the `getattr` fallback in `cmd_publish`. They are redundant given the parser always sets it, and they must be kept in sync manually if the policy ever changes.

## 6. Side Effects

- **This line alone**: mutates the `publish` subparser (appends an `Action` to `p._actions`, registers `--license` in the option-string map). No I/O.
- **End-to-end runtime**: network I/O to HuggingFace (repo creation, file upload); the license string is persisted into the published repo's card metadata — an externally visible legal declaration.
- Output: `cmd_publish` prints the repo URL and each uploaded filename to stdout.

## 7. Error Handling

- `--license` with no value → argparse's own error: `argument --license: expected one argument`, exit code 2.
- `cmd_publish` catches **only** `RuntimeError` from `api.publish_hf` (prints to stderr, exits 1). Contrast with `cmd_import_hf`, which also catches `FileExistsError`.
- **No local license validation.** A malformed identifier is passed through silently; if the HuggingFace API rejects it, that presumably surfaces as the `RuntimeError` path. Typos that are syntactically fine (e.g., `"mit-2"`) will just be written into the card.

## 8. Usage Patterns

```bash
# MIT (default)
reasons publish my-eem

# Explicit override
reasons publish my-eem --license apache-2.0

# Bare names expand to EEM-Hub/my-eem; combine with other card metadata
reasons publish my-eem --private --license cc-by-4.0 \
    --domain kubernetes devops \
    --base-network EEM-Hub/base-eem \
    --source-repos github:org/repo
```

Obligations on the caller:
- Global flags (`--db`, `--pg`, `--domain-id`) must precede the subcommand token; `--license` must follow `publish`.
- The user is responsible for passing a valid license identifier — the CLI will not check.
- `export-card` defines a **separate, identical copy** of this argument (also `default="mit"`); the two are not linked and can drift.

## 9. Dependencies

- `argparse` (stdlib) — parser machinery.
- `reasons.cli:_backend_kwargs` — resolves SQLite vs PostgreSQL backend for the call.
- `reasons.cli:_parse_visible_to` — the access-tag filter passed alongside.
- `reasons.api.publish_hf` — the actual consumer; transitively `huggingface_hub`.
- Wiring: `"publish": cmd_publish` in the `commands` dict at the bottom of `main()`.

## Assumptions Not Enforced by the Type System

- The value is assumed to be a license identifier the HuggingFace card system understands (SPDX-style, e.g. `mit`, `apache-2.0`); nothing in this codebase enforces it.
- Defaulting to `"mit"` assumes MIT is the right license for *all* EEMs published without an explicit choice — a licensing policy embedded in a CLI default.
- `getattr(args, "license", "mit")` in `cmd_publish` assumes `"mit"` is still the parser default; nothing couples them.
- `license` shadows CPython's interactive `site` builtin (`builtins.license`, the license text printer) when used as a kwarg name — harmless here, but a naming collision worth knowing about.

---

## Topics to Explore

- [function] `reasons/api.py:publish_hf` — Where the license value is actually consumed: card generation, repo creation, and HuggingFace upload logic.
- [function] `reasons/cli.py:cmd_export_card` — The sibling command that duplicates the `--license`/`--domain`/`--base-network`/`--source-repos` card-metadata arguments for local card generation.
- [general] `spdx-license-identifiers` — What license strings HuggingFace model cards accept and where validation (if any) actually happens.
- [function] `reasons/cli.py:cmd_import_hf` — The inverse `pull` path; useful for understanding the EEM round-trip contract and why it catches `FileExistsError` while `cmd_publish` does not.
- [general] `argparse-subparser-registration` — How `main()` registers ~80 subcommands and dispatches via the `commands` dict, and why every registration runs on every CLI invocation.

## Beliefs

- `publish-license-defaults-to-mit` — Running `reasons publish` without `--license` sets `args.license` to the string `"mit"`, which is forwarded to `api.publish_hf`, so the published EEM card declares MIT by default.
- `publish-license-accepts-unvalidated-strings` — The `--license` flag has no `choices` restriction and no type conversion, so any string (including empty via `--license=`) is accepted locally and passed through verbatim.
- `publish-license-maps-to-args-license` — argparse derives `dest="license"` from `--license`, and `cmd_publish` reads it via `getattr(args, "license", "mit")` before passing it as the `license` keyword to `api.publish_hf`.
- `export-card-duplicates-license-argument` — The `export-card` subparser defines an independent `--license` argument with the same `"mit"` default; changing one default does not change the other.
- `publish-license-is-subcommand-scoped` — Because the argument is registered only on the `publish` subparser, `--license` is rejected by argparse on the root parser and on every other subcommand.
