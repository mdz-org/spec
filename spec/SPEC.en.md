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

- ZIP entry names use UTF-8; general purpose flag bit 11 (`0x0800`) MUST be set.
- `mdz.json` MUST be the first ZIP entry and MUST be stored with STORED (no compression), so that it can be identified and extracted cheaply.
- The archive MUST NOT be encrypted, MUST NOT be split across volumes, and MUST NOT contain archive comments or entry comments.
- When zip64 is not needed, zip64 structures MUST NOT be emitted.
- Directory entries MUST NOT be written into the archive; directories are implied by file paths.
- Unpacking MUST restore a directory equivalent to the directory form.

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

`documents` and `assets` are both required; `documents` has length ≥ 1, while `assets` may be an empty array. If present, `presentation.cover` MUST be the `path` of some asset.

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
- v0.1 MUST NOT produce zip64; an input that requires zip64 (that is, an input larger than 4 GiB or with more than 65535 entries) MUST be rejected (`E5xx`).

### 8.5 Cross-Implementation Boundary

Different DEFLATE implementations produce different bytes. This specification guarantees only the structural determinism described in 8.1–8.4; **byte-level reproducibility is guaranteed by the reference implementation** (same version, same configuration). Content caching and addressing should use the per-file `sha256`, not a whole-archive byte hash.

### 8.6 Reading Order

`documents` are read in ascending `order` (a missing value is treated as positive infinity), and ties are broken by `path` byte order. `entry` is the starting point for reading and need not be first; ZIP entry order is unrelated to reading order.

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

Concrete numbers are finalized by the implementation and written into the specification, and MUST remain stable after release. `--json` emits machine-readable diagnostics: `{"ok":bool,"specVersion":"0.1","errors":[{"code","path","message"}]}`.

### 10.4 Exit Codes

Exit codes of the reference CLI:

- `0`: pass
- `1`: validation failure
- `2`: usage error
- `3`: IO error

`pack` validates first and refuses to pack when validation fails; it MUST NOT modify the input directory. An input that requires zip64 is rejected with `E5xx` (v0.1).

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
- The Chinese and English section numbers and anchors correspond one-to-one (that is, this repository's structural alignment check).

v0.1 officially supports Linux; macOS / Windows remain portable but are not part of conformance CI.

### 14.2 Reference Implementation and Spec Location

The reference implementation targets Rust stable, uses no network, and writes no `unsafe` (except inside dependencies). It locates the specification repository through `MDZ_SPEC_DIR` (defaulting to `CARGO_MANIFEST_DIR`); after the specification repository is split out, CI clones `spec` by tag and sets that variable.

## License Notice

The specification text is licensed under CC-BY-4.0; the full license is in the root `LICENSE-SPEC`.

JSON Schema and conformance test vectors are licensed under Apache-2.0. Reference implementation code is licensed under MIT OR Apache-2.0.
