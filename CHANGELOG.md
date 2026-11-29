# Changelog

Notable changes to `hpt-parser`, the library and the command line. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html). Times are from a 2019 laptop
(Intel i7-9750H).

## [Unreleased]

## [0.1.5] - 2026-11-29

### Changed

- The release binaries are built with zip 9.8.2, parquet 60.2.0, toml 1.2.3 and bytes
  1.12.2. For `.zip` input this brings zip's stricter checks of the end of central
  directory record and its fixed header length checks. The Parquet files are the same
  bytes apart from the parquet version in the footer.

## [0.1.4] - 2026-10-25

### Changed

- Faster, with the same Parquet bytes: the records are made on a thread of their own, the
  column values are made and encoded on two to six threads, a column that reads only the
  charge is made once for all its payers, and JSON is read by a reader of its own. Against
  0.1.3: a 1 GB tall CSV 4.3 -> 2.7 seconds, the 2.5 GB wide CSV 4.4 -> 2.3, a 1.2 GB CSV
  with 1000 columns 9.6 -> 3.3, a 229 MB JSON 1.4 -> 0.7; with the `examples/payer-names`
  config the tall CSV 3.5 -> 2.7 and the JSON 1.3 -> 0.7. CPU time is up to 36% higher on
  CSV files.
- The release binaries are built with thin LTO and one codegen unit: 22 MB instead of 27.
- A JSON charge item's records stay in one plugin call: a call ends before an item that
  does not fit in 512, and an item with more records than that is a call of its own.
- JSON syntax errors say what was expected and what was found, at the start of the token:
  `line 1, column 6: expected ':', found '1'` for `{"a" 1}` (was `Unexpected NUMBER (1) in
  state COLON`).

### Fixed

- A JSON file with a syntax error gives every record before the error: the ones read in
  the same 64 KiB as the error were lost.

## [0.1.3] - 2026-10-23

### Fixed

- Wide files that name a payer without a plan, `standard_charge | Aetna | negotiated_dollar`
  or `estimated_amount | Aetna`, lost those values without a word. They are read as a
  payer/plan block with no plan (`plan` is null). In one sampled file this was 14 of 25
  payers, in another 16 of 18. In a tall file such columns are still not read.
- A tall file with a template column left in, such as `estimated_amount | [payer_name] |
  [plan_name]`, looked both tall and wide and failed. A `[payer_name]` or `[plan_name]`
  placeholder is no payer now, so the file reads as tall.

Files without these shapes give the same records and the same Parquet bytes as 0.1.2.

## [0.1.2] - 2026-10-23

### Changed

- About 30% faster with plugins: the filters, the plugin calls and the rows of a batch run
  on a thread of their own while the next batch is read, as without plugins, with the same
  Parquet bytes as before. A 1 GB tall CSV with the `examples/rates` config 7.7 -> 5.2
  seconds, the 2.5 GB wide CSV 5.8 -> 4.0, a 229 MB JSON 2.1 -> 1.5.

### Fixed

- With plugins, a batch now ends where the file's metadata changes, so each record has the
  metadata it was read with, and a parse error still has the records before it written.

## [0.1.1] - 2026-10-23

### Added

- The command reads a `.gz`, or a `.zip` with one `.csv` or `.json` in it, unpacked on the
  fly (a Mac's `__MACOSX/` entries are left out). The default output name drops `.gz` or
  `.zip`.
- `cargo binstall hpt-parser` fetches the release binary.

### Changed

- About twice as fast without plugins: records are read, made into rows and encoded on
  three threads, with the same Parquet bytes as before. A 1 GB tall CSV 8.2 -> 4.3
  seconds, the 2.5 GB wide CSV 7.4 -> 4.4, a 1.2 GB CSV with 1000 columns 16.8 -> 9.7, a
  229 MB JSON 2.8 -> 1.3.
- The binary has a default feature of its own, `cli` (with `flate2` and `zip`), so
  `parquet` alone no longer pulls them in or builds it.
- An input that is neither `.csv` nor `.json` now exits with 1 (the input failed), not 2.

## [0.1.0] - 2026-10-22

The first release.

### Added

- `Parser` reads CSV files (tall and wide) and JSON files of data dictionary versions
  2.0.0 to 3.0.0 as a stream of flat records, one per charge item and payer/plan, with the
  file's header apart as `Metadata`. A value that does not parse stays as its text; only a
  file that cannot be read at all is an error.
- Aliases read non-standard CSV column and JSON key names.
- `parquet::write` writes the records to Parquet through a TOML config: the columns, their
  names, order and types (`string`, `json`, `f64`, `i64`, `bool`, `date`, `list`), and
  transforms (money, case, CMS value domains, code grouping, ids). Codecs, row groups,
  chunk files, and the metadata as JSON in every footer under `hpt.metadata`.
- WASM plugins (Extism) named in the config: value transforms, computed columns, record
  filters and metadata fields, without network or file access.
- The `hpt-parser` command: Parquet next to the input or at `-o`, `--config`, `--format`,
  `--compression`, `--chunk-size`, `--row-group-size`, `--metadata json|table`,
  `--print-config`, and `--notify-socket` events (`chunk_ready`, `done`, `error`) for
  pipelines.
- Release binaries for macOS, Linux and Windows.

[Unreleased]: https://github.com/digitalashes/hpt-parser-rs/compare/v0.1.5...HEAD
[0.1.5]: https://github.com/digitalashes/hpt-parser-rs/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/digitalashes/hpt-parser-rs/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/digitalashes/hpt-parser-rs/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/digitalashes/hpt-parser-rs/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/digitalashes/hpt-parser-rs/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/digitalashes/hpt-parser-rs/releases/tag/v0.1.0
