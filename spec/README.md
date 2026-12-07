# MDZ Specification

This repository holds the normative MDZ specification, its JSON Schema,
examples, and the conformance corpus. MDZ is a portable, deterministic document
package format for AI agents and tooling.

- [English specification](SPEC.en.md)
- [Chinese specification](SPEC.zh.md)

Both texts are normative and share the same numbered section structure. The
error-code appendix (Section 15) maps every stable code to its condition and
tier.

## Contents

| Path | Contents |
| --- | --- |
| `SPEC.en.md`, `SPEC.zh.md` | The MDZ v0.1 specification in English and Chinese |
| `../schema/mdz.schema.json` | JSON Schema for `mdz.json` |
| `../examples/` | Complete, valid example packages |
| `../conformance/` | Conformance cases, fixtures, and expected diagnostics |
| `../docs/superpowers/specs/` | Design documents |

## License

The specification text is licensed under CC-BY-4.0 (`../LICENSE-SPEC`). The
JSON Schema and conformance corpus are licensed under Apache-2.0
(`../LICENSE-APACHE`). The reference implementation is licensed under
MIT OR Apache-2.0.

## Reference implementation

The `mdz` CLI lives in a separate repository. This corpus is consumed by that
implementation's test suite through `MDZ_SPEC_DIR`, which points at the root of
this checkout.
