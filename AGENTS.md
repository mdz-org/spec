# AGENTS.md

Working guide for contributors and coding agents on the MDZ specification.

## What this repository is

This repository is normative. It holds the MDZ 0.1 specification, the JSON
Schema for the manifest, the conformance corpus, complete example packages,
and the design document. The reference implementation lives in
[`mdz-org/rust`](https://github.com/mdz-org/rust) and follows this repository;
when the two disagree, this text is what changes first.

Normative keywords MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are interpreted
as described in RFC 2119 and RFC 8174.

## Layout

| Path | Contents |
| --- | --- |
| `spec/SPEC.en.md`, `spec/SPEC.zh.md` | The normative specification, in English and Chinese |
| `schema/mdz.schema.json` | JSON Schema (draft 2020-12) for `mdz.json` |
| `conformance/cases/` | Conformance vectors: `input/` or `input.mdz` plus `expected.json` |
| `conformance/fixtures/` | Raw ZIP fixtures used by cases and by the reference tests |
| `examples/hello`, `examples/handbook` | Complete, valid packages |
| `docs/superpowers/specs/` | The design document behind the format |

## Rules for changes

1. **Both language versions are normative.** Every normative change updates
   `SPEC.en.md` and `SPEC.zh.md` together. Numbered headings must stay in
   one-to-one correspondence; the reference implementation's `spec_parity`
   test enforces this.
2. **Behavior changes come with a conformance vector.** Add or update a case
   under `conformance/cases/` so implementations can verify the change.
3. **Manifest shape changes also touch the schema.** `schema/mdz.schema.json`
   is the machine-readable contract for `mdz.json`.
4. **New diagnostics enter the appendix.** Error codes are catalogued in
   §15 of both texts, with their tier and meaning. Codes are stable: do not
   reuse or renumber an existing one.
5. **Versioning.** `specVersion` is `major.minor`. Minor versions are additive
   only (new optional fields); a reader MUST reject an unknown major and
   SHOULD accept an unknown minor. Version 0.1 is the only published version.

## Conformance vectors

A case is a directory named for its outcome:

- `ok-<slug>` — a valid package;
- `e<code>-<slug>` — a package rejected with that code;
- `canonical-<slug>` — a case that must be checked in canonical mode.

Each case contains either an `input/` directory (a package tree) or an
`input.mdz` archive, plus `expected.json`:

```json
{ "ok": false, "codes": ["E401"], "canonical": false }
```

- `ok` — whether validation must succeed.
- `codes` — every listed code must appear in the report (extra diagnostics are
  allowed; the report is aggregated).
- `canonical` — validate with canonical-layout checks enabled.

To add a case: create the directory and input, write `expected.json`, then
build the reference CLI and confirm the outcome:

```sh
git clone https://github.com/mdz-org/rust ../rust
cargo build --manifest-path ../rust/Cargo.toml
../rust/target/debug/mdz check conformance/cases/<case>/input
../rust/target/debug/mdz check conformance/cases/<case>/input.mdz --canonical
```

Use the form that matches the case's input: a directory or an `input.mdz`
archive. Then run the corpus from the reference implementation with this
checkout as the spec directory:

```sh
cd ../rust && MDZ_SPEC_DIR=<this checkout> cargo test --test conformance
```

## Examples

`examples/hello` and `examples/handbook` must remain valid. After editing one,
pack and re-check it with the reference CLI:

```sh
mdz pack examples/hello -o /tmp/hello.mdz
mdz check examples/hello
mdz check /tmp/hello.mdz --canonical
```

## Commits and pull requests

- Conventional prefixes, as in the history: `feat:`, `fix:`, `docs:`,
  `chore:`, `test:`.
- One concern per commit or pull request; explain normative changes and cite
  the affected section numbers.
- Keep prose in the specification terse and testable. Every rule should be
  checkable by a conformance vector or the reference implementation.

## License

The specification text is CC-BY-4.0 (`LICENSE-SPEC`). The JSON Schema and the
conformance corpus are Apache-2.0 (`LICENSE-APACHE`; see the per-directory
`LICENSE` notes). By contributing you agree to license your work under the
terms that apply to the files you change.
