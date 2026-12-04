---
model: "openai:rits/deepseek-ai/DeepSeek-V4.1-Flash-1017"
date: 2026-12-04
---

# Topic: Read `Documentation/gitformat-index.adoc` in the Git repo to see how the 32-bit mode is actually stored in `.git/index`, and why the mode is limited to 16 bits even though it is written as 32.

## Explanation

The observations do **not** contain the requested Git documentation. Specifically:

- `Documentation/gitformat-index.adoc` returned `File not found`.
- The `Documentation` directory itself was not found.
- Searches for `gitformat-index`, `32-bit mode`, `16 bits`, `st_mode`, and `mode is limited` returned zero matches.
- The workspace root contains only `reasons/`, `reasons_lib/`, `tests/`, and top-level project files such as `README.md`, `pyproject.toml`, and `CHANGELOG.md`. It does not look like a Git source checkout.

Because of that, I cannot cite specific Git source files, functions, or line numbers from the observations. The exact wording and line numbers in `Documentation/gitformat-index.adoc` cannot be verified from this workspace.

From general Git index-format knowledge, the relevant mechanism is:

- Each index cache entry has a fixed **4-byte mode field**.
- All multi-byte index fields are stored in network byte order, so the mode is written as a 32-bit big-endian integer.
- Git only uses the **low 16 bits** of that 32-bit field. The high 16 bits must be zero.
- Example: a regular file mode `100644` octal is `0x000081A4`, so the 4 bytes are:

  ```text
  00 00 81 A4
  ```

  The high two bytes are zero; the meaningful mode is in the low two bytes.

- A symlink mode `120000` octal is `0xA000`, stored as:

  ```text
  00 00 A0 00
  ```

- A gitlink/submodule mode `160000` octal is `0xE000`, stored as:

  ```text
  00 00 E0 00
  ```

The reason the semantic mode fits in 16 bits is that Git uses POSIX-like mode bits:

- file type mask: `S_IFMT`, typically `0170000` octal = `0xF000`
- permission bits: `0777`
- canonical Git modes such as `100644`, `100755`, `120000`, `160000`, and `040000`

These all fit within 16 bits. The 32-bit field is therefore a **storage-width choice**, not a claim that Git supports a full 32-bit mode namespace. The doc phrase “32-bit mode” describes the on-disk field width; “limited to 16 bits” describes the valid mode bits.

To verify the exact Git documentation language, the missing files are:

- `Documentation/gitformat-index.adoc`
- Git’s index parsing code, such as `read-cache.c`
- Git’s mode normalization helpers, such as `ce_mode_from_stat` / `create_ce_mode`

## Topics to Explore

- [file] `Documentation/gitformat-index.adoc` — Contains the authoritative cache-entry layout and the exact wording about the 32-bit mode field and its low 16 bits.
- [function] `read-cache.c:create_from_disk` — Parses the on-disk index cache entry, including the stored mode field.
- [function] `read-cache.c:ce_mode_from_stat` — Normalizes `st_mode` into Git’s canonical index mode representation.
- [general] `git-index-byte-order` — Explains how the index’s 32-bit fields, including mode, are serialized in network byte order.
- [general] `git-sparse-index-directory-mode` — Explores why sparse index entries can use the directory mode `040000` while still fitting in 16 bits.

## Beliefs

- `documentation-directory-is-absent` — The observed workspace has no `Documentation` directory, so `Documentation/gitformat-index.adoc` cannot be read from it.
- `gitformat-index-adoc-is-missing` — The path `Documentation/gitformat-index.adoc` returned a file-not-found error.
- `mode-storage-doc-terms-are-not-present` — No workspace matches exist for `32-bit mode`, `16 bits`, `st_mode`, or `mode is limited`.
- `workspace-is-not-git-source-tree` — The root listing contains `reasons/`, `reasons_lib/`, `tests/`, and project files rather than Git’s source/documentation layout.
- `git-index-mode-field-has-16-valid-bits` — In Git’s index format, the 32-bit mode field uses only the low 16 bits and requires the high 16 bits to be zero.
