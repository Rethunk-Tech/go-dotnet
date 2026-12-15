# Changelog

Notable changes to `go-dotnet`. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.1] - 2026-12-15

### Fixed

- The lint script removes the downloaded `actionlint` before running it.

## [0.4.0] - 2026-11-16

### Changed

- **Breaking:** `Identity` and `SourceLine` return an error, `ErrTooLarge` or `ErrNotAssembly`, where they returned empty strings, as HUMANS.md already documented.

## [0.3.0] - 2026-11-08

### Added

- `Diagnostics`: MSBuild's canonical diagnostic lines (`file(line,col): error|warning CODE: text [project]`), each once and in order.

## [0.2.2] - 2026-11-07

### Fixed

- The same code as 0.2.1, released again: 0.2.1's tag moved after the Go module proxy had cached it, so `go get` from the proxy and from GitHub disagreed on its checksum. Use 0.2.2.

## [0.2.1] - 2026-11-07

### Fixed

- A crafted method body, signature or attribute blob can no longer allocate memory quadratic in its size: the IL walk bounds its stack and branch joins, signature counts must fit the bytes left, and `serString` copies nothing. Such an image reads as `ErrMalformed`.
- A method body whose declared code size runs past its bytes is skipped instead of reading the next method's IL.

## [0.2.0] - 2026-11-01

### Added

- `Settings`: the BepInEx config entries a plugin binds with a constant section, key and default, read from its IL,
  with the description, range, enum names and any ConfigSync or CSync sync level.
- `Member.Types` and `Member.Returns`: a method's parameter types and return type, or a field's type, as C# writes
  them.

## [0.1.1] - 2026-10-31

### Changed

- Test fixtures build for net10.0, the current LTS, and Go modules are updated. No change to the API.

## [0.1.0] - 2026-10-29

### Added

- Queries over compiled .NET assemblies: `Scan`, `Patches`, `PatchKindByName`, `Writes`, `Members`, `Usages`, `Identity`,
  `SourceLine`, `ScanMelon`, `MelonOrder`.
- `ErrNotAssembly`, `ErrMalformed`, `ErrTooLarge` and the `MaxAssemblyBytes` and `MaxPDBBytes` caps.
- Fuzz targets for the metadata reader, the attribute blobs and the portable PDB reader.

[Unreleased]: https://github.com/Rethunk-Tech/go-dotnet/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/Rethunk-Tech/go-dotnet/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/Rethunk-Tech/go-dotnet/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/Rethunk-Tech/go-dotnet/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/Rethunk-Tech/go-dotnet/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/Rethunk-Tech/go-dotnet/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/Rethunk-Tech/go-dotnet/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/Rethunk-Tech/go-dotnet/releases/tag/v0.1.0
