# MDZ specification

MDZ is a portable, deterministic document package format for AI agents and
tooling: a directory of Markdown documents and assets with a single `mdz.json`
manifest at its root, packable into a `.mdz` archive — a deterministic ZIP
file.

This repository holds the normative specification and the assets that define
conformance:

- `spec/SPEC.en.md`, `spec/SPEC.zh.md` — the normative specification in
  English and Chinese.
- `schema/mdz.schema.json` — the JSON Schema for `mdz.json` (draft 2020-12).
- `conformance/cases/` — the conformance corpus. Each case has an `input/`
  directory or an `input.mdz` archive plus the expected diagnostics in
  `expected.json`.
- `examples/` — complete example packages.
- `docs/superpowers/specs/` — the design document behind the format.

The reference implementation lives in
[mdz-org/rust](https://github.com/mdz-org/rust).

## Status

Version 0.1.0. Only major version 0 is defined; readers reject other majors.

## License

The specification text is licensed under CC-BY-4.0 (see `LICENSE-SPEC`).
The JSON Schema and the conformance corpus are licensed under Apache-2.0
(see `LICENSE-APACHE`).
