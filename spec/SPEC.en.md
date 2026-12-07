# MDZ Package Format Specification (v0.1)

MDZ is a portable, deterministic document package format for AI agents and tooling. This specification defines the v0.1 package structure, manifest metadata, path rules, link resolution, deterministic packaging, validation, and security requirements. The reference implementation is the Rust `mdz` CLI, but this specification does not depend on any particular implementation.

## 1. Overview

An MDZ package represents one body of content and has two forms:

- **Directory form** (the canonical form): a directory in which the root-level `mdz.json` is the only index and documents and assets are stored as ordinary files.
- **`.mdz` form**: a deterministic ZIP packing of that directory. Unpacking MUST restore a directory equivalent to the directory form.

The directory is the canonical form; `.mdz` is merely its distributable packing. This design supports both "AI edits the directory directly" and "tools validate strictly". v0.1 covers packing, validation, and unpacking; rendering is out of scope for this specification. Body text uses CommonMark only; GFM tables and task lists are optional and do not affect parsing.

## 2. Conformance Terminology

### 2.1 Normative Terms

The terms MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY in this specification are to be interpreted as described in RFC 2119 and RFC 8174.

- **Package**: one body of MDZ content, represented in either directory form or `.mdz` form.
- **Canonical form**: the package directory. `.mdz` is a packing of the canonical form, and unpacking MUST restore an equivalent directory.
- **Entry**: one file entry in the ZIP archive; every file in the package corresponds to one entry.

Non-normative text (such as examples and rationale) does not create additional requirements.

### 2.2 Bilingual Versions

The Chinese and English versions are both normative text. Their section numbers, heading levels, and anchors correspond one-to-one, and both MUST be updated synchronously in the same commit.

If the two versions conflict, the conflict is a specification defect, not grounds for choosing whichever version is convenient; it MUST be resolved by the conformance test vectors and the actual behavior of the reference implementation, and closed by correcting the specification text.

If the project moves toward international adoption before 1.0, the English version may be made the normative text and the Chinese version a reference translation; until then the two versions have equal status.

## 3. Container

### 3.1 Extension and Media Type

- Extension: `.mdz`
- Media type: `application/mdz+zip` (provisional, not registered with IANA; the naming-collision risk is discussed in Section 13)
- A `.mdz` file is a standard ZIP archive (APPNOTE 6.3) with no custom binary header.

### 3.2 ZIP Structure Requirements

The readable tier (Section 10.2) requires only structural validity and safety:

- ZIP entry names are UTF-8; a name that is not valid UTF-8 is rejected.
- The archive is a single-file ZIP: the end-of-central-directory record MUST record disk number `0` and central-directory disk `0`, and the per-disk entry count MUST equal the total entry count.
- ZIP entry names MUST be unique and MUST satisfy the path rules in Section 5.
- The compression method of every entry MUST be 0 (STORED) or 8 (DEFLATE).
- The archive MUST NOT be encrypted.
- Entries MUST NOT be symbolic links or other non-regular files.
- The total declared uncompressed size MUST NOT exceed the implementation limit described in Section 10.3.
- Zip64 structures are rejected in both tiers: v0.1 supports at most 65,534 entries, manifest included, and the 16-bit `0xFFFF` entry-count value is reserved as the zip64 sentinel.
- Directory entries MUST NOT be written into the archive; directories are implied by file paths.
- Unpacking MUST restore a directory equivalent to the directory form.

The following producer rules are canonical-tier only (Section 8.4); a readable archive need not satisfy them:

- general purpose flag bit 11 (`0x0800`) MUST be set and the flags MUST be exactly `0x0800`;
- `mdz.json` MUST be the first entry and MUST be STORED;
- the archive MUST NOT contain archive comments or entry comments;
- extra fields and data descriptors MUST NOT be written;
- timestamps MUST be the ZIP epoch, external attributes MUST be `0o100644 << 16`, and the version needed to extract MUST be 20.

Producers MUST NOT emit zip64 structures when zip64 is not needed and MUST reject inputs that require zip64 (`E503`).

## 4. Manifest mdz.json

### 4.1 Location and Encoding

`mdz.json` is located at the package root and is not listed in `documents` or `assets`. The file MUST be UTF-8 and MUST NOT carry a BOM.

### 4.2 Fields

The fields are defined as follows:

| Field | Required | Description |
|---|---|---|
| `specVersion` | yes | `major.minor` string, such as `"0.1"` |
| `entry` | yes | MUST be one of the `path` values in `documents` |
| `documents` | yes | array, length ≥ 1 |
| `documents[].path` | yes | package-relative path; MUST end with `.md` (case-insensitive) |
| `documents[].id` | no | unique short identifier within the package; defaults to `path` |
| `documents[].title` | no | human-readable title |
| `documents[].summary` | no | one-line summary for agent routing; SHOULD be ≤ 200 characters |
| `documents[].order` | no | integer; default ordering is defined in 8.6 |
| `documents[].sha256` | no | seal, lowercase hexadecimal |
| `assets` | yes | array, may be empty |
| `assets[].path` | yes | package-relative path; MUST NOT end with `.md` |
| `assets[].mediaType` | yes | IANA media type; use `application/octet-stream` when unknown |
| `assets[].sha256` | no | seal, lowercase hexadecimal |
| `presentation` | no | non-normative rendering information: `title` / `description` / `cover` / `language` (BCP 47) |
| unknown top-level fields | — | readers MUST ignore; writers SHOULD preserve |

`documents` and `assets` are both required; `documents` has length ≥ 1, while `assets` may be an empty array. If present, `presentation.cover` MUST be the `path` of some asset. Document identifiers MUST be unique, and uniqueness includes the implicit `id = path` default: an explicit `id` that equals another document's `path` is a duplicate.

Object keys MUST be unique: a duplicate key makes the manifest invalid. v0.1 readers are lenient and keep the last value of a repeated key; a future version may reject duplicates.

### 4.3 Example

```json
{
  "specVersion": "0.1",
  "entry": "doc.md",
  "documents": [
    { "id": "intro", "path": "doc.md", "title": "Introduction", "summary": "Why MDZ exists", "order": 1 }
  ],
  "assets": [
    { "path": "assets/figure.png", "mediaType": "image/png" }
  ],
  "presentation": {
    "title": "MDZ Design Document",
    "description": "Single-document package example",
    "cover": "assets/figure.png",
    "language": "en"
  }
}
```

## 5. Paths and Naming

Package-internal paths and ZIP entry names use relative POSIX paths with `/` as the separator and are compared by UTF-8 byte order.

Paths MUST NOT:

- start with `/`
- contain `.` or `..` segments
- contain empty segments (consecutive `/`)
- contain a backslash `\`
- contain NUL or control characters
- end with `/`
- use a Windows drive prefix (a segment matching `^[A-Za-z]:`), whether in the first segment or a later one

Entry names MUST be in Unicode NFC normalized form.

The package MUST NOT contain two paths that differ only by case (cross-platform safety).

File names in the input directory that are not UTF-8 or not NFC MUST be rejected (`E2xx`) with an actionable message; v0.1 does not rename them automatically.

## 6. Documents, Assets, and Manifest Integrity

- Except for `mdz.json`, every file in the package MUST appear in exactly one of `documents` or `assets`, exactly once.
- Every `path` in the manifest MUST exist in the package.
- The media type of entries in `documents` is fixed as `text/markdown`; a `.md` file appearing in `assets` is an error.
- YAML front matter is allowed; v0.1 does not interpret it.

## 7. Links

- Links and images in body text MUST use standard Markdown relative links and are resolved relative to the location of the containing file.
- v0.1 validates inline links / images and reference-style link definitions.
- Validation strips the fragment and query, then percent-decodes, then resolves.
- A link that points inside the package MUST resolve to an existing entry and MUST NOT escape the package root.
- Links with a scheme (such as `http:` or `mailto:`) are not validated; a root-absolute path starting with `/` is an error.
- Heading anchors are not validated.
- `id` is manifest metadata only and does not participate in link addressing; this specification defines no `mdz://`-style scheme.

## 8. Deterministic Packaging

A producer of `.mdz` MUST generate a structurally deterministic archive according to the following rules.

### 8.1 Entry Order

`mdz.json` MUST be the first entry; the remaining entries MUST be sorted in ascending UTF-8 byte order of their paths.

### 8.2 Timestamps

All entries MUST use a fixed timestamp: the ZIP epoch, that is, DOS date `0x0021` (1980-01-01) and DOS time `0x0000`.

### 8.3 Compression Method

- `mdz.json` MUST be STORED.
- Known already-compressed extensions MUST be STORED: `png` `jpg` `jpeg` `gif` `webp` `avif` `mp3` `mp4` `webm` `ogg` `opus` `flac` `zip` `gz` `xz` `zst` `woff2` `7z`.
- All other files (including `md`, `txt`, `json`, `yaml`, `csv`, `svg`, `html`) MUST be DEFLATE.

### 8.4 Header Fields

- The general purpose flags MUST be `0x0800` (bit 11 set).
- Extra fields MUST NOT be written, and data descriptors MUST NOT be written.
- External attributes MUST be fixed as `0o100644 << 16` (that is, octal `0100644 << 16`).
- The version needed to extract MUST be 20.
- The archive MUST NOT contain comments.
- v0.1 MUST NOT produce zip64; an input that requires zip64 (that is, an input larger than 4 GiB or with more than 65,534 entries, manifest included) MUST be rejected (`E5xx`). The cap is 65,534 rather than 65,535 because `0xFFFF` is the zip64 sentinel that readers reject (`E503`).

### 8.5 Cross-Implementation Boundary

Different DEFLATE implementations produce different bytes. This specification guarantees only the structural determinism described in 8.1–8.4; **byte-level reproducibility is guaranteed by the reference implementation** (same version, same configuration). Content caching and addressing SHOULD use the per-file `sha256`, not a whole-archive byte hash.

### 8.6 Reading Order

`documents` are read in ascending `order` (a missing value is treated as positive infinity), and ties are broken by `path` byte order. `entry` is the starting point for reading and need not be first; ZIP entry order is unrelated to reading order.

### 8.7 Output Location

`mdz pack` writes the archive outside the input directory. An output path equal to or inside the input directory is a usage error (exit code 2), and the input directory is left unchanged.

Without `--output`, the archive is written to the current directory as `<directory-name>.mdz`. When the input is `.` or `..` (or another path without a final name), the archive is written beside the resolved input directory and named after that directory. If no name can be derived, `pack` exits with a usage error.

## 9. Seal (Optional Integrity)

- No seal by default: agents edit the unpacked directory directly, and forcing hashes would only create friction.
- `pack` MUST NOT modify the input directory; the seal is written only to the manifest copy inside the archive.
- A normal `pack` validates any existing `sha256` (stale means failure) and copies `mdz.json` byte for byte, preserving hand-written formatting and unknown fields.
- `pack --seal` skips validation of stale `sha256` values and recomputes them; the manifest inside the archive is re-serialized, and unknown fields are preserved with their original values.
- `mdz check` validates any existing `sha256`; `--require-seal` reports an error when it is missing.
- The whole-archive hash MUST NOT be written into the manifest (it cannot be self-contained); it is carried by the outer layer (file name, URL, release records).

## 10. Validation

### 10.1 Checks

`mdz check` validation has two tiers and stable error codes. Except when the manifest itself cannot be parsed, the validator MUST collect all errors rather than stopping at the first failure; the output order MUST be fixed as: rule tier, path byte order, error code.

The checks are defined in the following order:

1. `mdz.json` exists, is UTF-8, is valid JSON, and passes schema validation.
2. The major of `specVersion` is supported.
3. Path rules (Section 5) and case / NFC uniqueness.
4. Manifest integrity (Section 6).
5. `entry` belongs to `documents`; `id` is unique; `presentation.cover` belongs to `assets`.
6. Package-relative links resolve and do not escape (Section 7).
7. When a seal exists, its hash matches.
8. When checking a `.mdz`, additionally validate the ZIP layer: entry names are unique, no path traversal, compression method is 0 or 8, not encrypted, no zip64 (v0.1).

### 10.2 Two Tiers

- **readable**: every check above in rules 1–8 except the producer rules in Section 8 (8.1–8.4). A package produced by a third-party packer passes as long as it is structurally valid.
- **canonical**: readable plus all producer MUSTs in 8.1–8.4: first entry is a STORED `mdz.json`, fixed timestamps, compression method, no extra field / data descriptor, external attributes, no zip64, no comments.

`mdz check` performs only readable validation by default; `--canonical` adds canonical validation. A package produced by `mdz pack` MUST satisfy both tiers.

### 10.3 Error Codes and Aggregation

Error codes are grouped by prefix:

- `E1xx`: manifest
- `E2xx`: paths
- `E3xx`: manifest integrity (inventory)
- `E4xx`: links
- `E5xx`: ZIP
- `E6xx`: seal

Concrete numbers are finalized by the implementation and written into Section 15, which maps every emitted code to its condition and tier, and MUST remain stable after release.

Validation aggregates every applicable diagnostic. Aggregation is short-circuited only when the manifest itself is missing, unreadable, or unparseable, or when an archive cannot be opened at all. A non-fatal loading problem (a file name that is not UTF-8, a symbolic link, or an unreadable file) does not stop the remaining checks; for example, a directory containing both a symbolic link and a broken link reports both `E205` and `E401` in one run.

The reference reader caps the total declared uncompressed size at 512 MiB (`E509`). This is an implementation limit: other implementations MAY choose a different limit, and an archive rejected by one reader may be accepted by another with a larger limit.

`--json` emits machine-readable diagnostics: `{"ok":bool,"specVersion":"0.1","errors":[{"code","path","message"}],"warnings":[{"code","path","message"}]}`.

### 10.4 Exit Codes

Exit codes of the reference CLI:

- `0`: pass
- `1`: validation failure
- `2`: usage error
- `3`: IO error

`pack` validates first and refuses to pack when validation fails; it MUST NOT modify the input directory. An input that requires zip64 is rejected with `E5xx` (v0.1).

On an IO error (exit code 3, for example an unreadable path), the human-readable message stays on stderr. With `--json`, the standard envelope is still printed to stdout with `ok:false` and empty `errors` and `warnings`.

## 11. Security

Unpacking MUST reject:

- `..` paths
- absolute paths
- drive letters
- backslashes
- symbolic links and non-regular files
- duplicate entry names

Unpacking MUST NOT write outside the target directory. The manifest path rules (Section 5) likewise prevent traversal. These rejection rules and the ZIP-layer checks in 10.1 together form the read boundary.

## 12. Versioning and Evolution

- `specVersion` uses `major.minor`; minor versions are additive only (new optional fields), while major versions may break compatibility.
- A reader that encounters an unknown major MUST reject; a reader that encounters an unknown minor SHOULD accept and ignore unknown fields.
- Unknown top-level fields MUST be ignored; writers SHOULD preserve them.

## 13. Media Type and Extension

- Extension: `.mdz`
- Media type: `application/mdz+zip` (provisional, not registered with IANA)
- Before publication, IANA and common extension tables MUST be checked again to confirm that `.mdz` and `application/mdz+zip` are unclaimed; a naming collision is a risk for this specification.

## 14. Conformance Testing

### 14.1 Conformance Test Vectors

Conformance test vectors are published with the specification repository. They cover valid and invalid packages, the readable and canonical tiers, and the expected error codes. Implementations SHOULD pass all applicable vectors.

The release process MUST include the following checks:

- The reference implementation packs the same input twice in a row and produces byte-identical output.
- The Chinese and English numbered section headings correspond one-to-one (that is, this repository's structural parity check).

v0.1 officially supports Linux; macOS / Windows remain portable but are not part of conformance CI.

### 14.2 Reference Implementation and Spec Location

The reference implementation targets Rust stable, uses no network, and writes no `unsafe` (except inside dependencies). It locates the specification repository through `MDZ_SPEC_DIR` (defaulting to `CARGO_MANIFEST_DIR`); after the specification repository is split out, CI clones `spec` by tag and sets that variable.

## 15. Error Code Appendix

This appendix is normative for the reference implementation. Every code below is stable after release. "Readable" codes are reported by default; "canonical" codes are reported only with `--canonical`.

### 15.1 Manifest (`E1xx`, readable)

| Code | Condition |
|---|---|
| `E100` | `mdz.json` is missing from the directory or archive. |
| `E101` | The manifest is not valid UTF-8 or starts with a UTF-8 BOM. |
| `E102` | The manifest is not syntactically valid JSON. |
| `E103` | The manifest fails JSON Schema validation: a required field is missing, a field has the wrong type, or a `sha256` does not match `^[0-9a-f]{64}$`. Schema validation runs before the typed parse, so a malformed seal read from disk is `E103`. |
| `E104` | The major component of `specVersion` is not supported (v0.1 accepts major `0`). |

### 15.2 Paths (`E2xx`, readable)

| Code | Condition |
|---|---|
| `E200` | A package path is structurally invalid: empty, absolute, ending in `/`, containing a backslash or a control character, containing an empty / `.` / `..` segment, or containing a Windows drive prefix (`^[A-Za-z]:`) in any segment. |
| `E201` | A package path is not NFC normalized. |
| `E202` | Two paths differ only by case. |
| `E203` | A path is an exact duplicate of an earlier path. |
| `E204` | A file name in the input directory is not valid UTF-8. |
| `E205` | An input entry is a symbolic link or another non-regular file. |
| `E206` | A file, directory, or the manifest cannot be read (I/O failure). |

### 15.3 Inventory (`E3xx`, readable)

| Code | Condition |
|---|---|
| `E300` | A file exists in the package but is listed in neither `documents` nor `assets`. |
| `E301` | A listed path does not exist in the package. |
| `E302` | A path is listed more than once across `documents` and `assets`. |
| `E303` | A document path does not end in `.md` (case-insensitive). |
| `E304` | An asset path ends in `.md`. |
| `E305` | `entry` is not one of the document paths. |
| `E306` | Two documents have the same `id`; the implicit `id = path` default participates in uniqueness. |
| `E307` | `presentation.cover` is not an asset path. |

### 15.4 Links (`E4xx`, readable)

| Code | Condition |
|---|---|
| `E400` | A link resolves above the package root. |
| `E401` | A link target is missing, is a directory, or is the package root. |
| `E402` | A link is root-absolute (starts with `/`, including `//host/path`). |

### 15.5 ZIP (`E5xx`)

| Code | Tier | Condition |
|---|---|---|
| `E500` | readable | The archive is unreadable: truncated, bad signature, a field runs past the input, the end-of-central-directory record has a nonzero disk number or `cd_disk`, or the per-disk entry count differs from the total. |
| `E501` | readable | An entry uses a compression method other than 0 (STORED) or 8 (DEFLATE). |
| `E502` | readable | An entry is encrypted. |
| `E503` | readable | A zip64 structure is present, including the `0xFFFF` sentinel in an entry-count field. |
| `E504` | readable | Two entries have the same name. |
| `E505` | readable | An entry name is not valid UTF-8 or violates the path rules in Section 5. |
| `E506` | readable | An entry is a symbolic link or another non-regular file. |
| `E507` | readable | Decompressed size or CRC-32 does not match the central directory. |
| `E508` | readable | Two entries share or overlap one local data range. |
| `E509` | readable | The total declared uncompressed size exceeds the reference implementation limit (512 MiB). |
| `E510` | canonical | `mdz.json` is not the first entry. |
| `E511` | canonical | `mdz.json` is not STORED. This code owns the rule; `E515` excludes `mdz.json` so the violation is reported once. |
| `E512` | canonical | An entry timestamp is not the ZIP epoch. |
| `E513` | canonical | An entry carries an extra field. |
| `E514` | canonical | An entry carries a data descriptor. |
| `E515` | canonical | A non-manifest entry uses a compression method that is not canonical for its path. |
| `E516` | canonical | External attributes are not `0o100644 << 16`. |
| `E517` | canonical | The archive or an entry carries a comment. |
| `E518` | canonical | Entries are not in canonical order. |
| `E519` | canonical | The version needed to extract is not 20. |
| `E520` | canonical | The UTF-8 flag (bit 11) is not set. |
| `E521` | canonical | General-purpose flags are not exactly `0x0800`. |
| `E522` | canonical | A local-file-header field (version, flags, method, DOS time/date, CRC, compressed size, or uncompressed size) differs from the central directory. |

### 15.6 Seal (`E6xx`, readable)

| Code | Condition |
|---|---|
| `E600` | A seal is required (`--require-seal`) but the document or asset has none. |
| `E601` | A seal does not match the file bytes. |
| `E602` | A seal is not 64 lowercase hexadecimal characters on a programmatically constructed package. Schema-first parsing reports a malformed seal as `E103`; `E602` is the validator's defense in depth when parsing is bypassed. |

### 15.7 Notes

- A malformed `sha256` read from a manifest file or archive is `E103` because schema validation runs first. `E602` applies only to a `Package` constructed in memory.
- `E511` owns "`mdz.json` not STORED". The canonical method check (`E515`) skips `mdz.json` to avoid double-reporting the same violation.
- The marker `E1xx`/`E2xx`/... used in this specification denotes a whole tier, not a concrete code.

## License Notice

The specification text is licensed under CC-BY-4.0; the full license is in the root `LICENSE-SPEC`.

JSON Schema and conformance test vectors are licensed under Apache-2.0. Reference implementation code is licensed under MIT OR Apache-2.0.
