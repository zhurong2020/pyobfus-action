# Changelog — pyobfus-action

All notable changes to this action are documented here. Follows
[Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

Versioned independently of the `pyobfus` PyPI package. The action's `v1` is not
tied to a pyobfus major version; pin `pyobfus-version` if you need that.

## [Unreleased]

### Documentation

- Clarify GitHub job-summary disclosure and the dependency-lookup scope of
  `offline`; Pro CI license verification still requires network access.
- Update the `pyobfus-version` pin example to Core 0.17.0 (published 2026-12-11).
- Limit the artifact/output guarantee to findings gates: CLI tool errors
  publish only `exit-code` and `status: error`, without saving the JSON result
  or writing a job summary. Correct the driver comments on structured errors.
- Describe `files-scanned` in both modes and `pyobfus-version` as an exact
  equality pin. Document unpinned pip resolution and reuse of an installed
  version, and recommend pinning for reproducible builds. No behavior changes.

## [1.1.0] - 2026-11-04

### Added

- Add `license-key` for Pro CI builds with Core 0.12.0+: forward a
  non-empty secret through the CLI child environment, preserving an inherited
  `PYOBFUS_LICENSE_KEY` when the input is empty. Keys are not CLI arguments or
  Action outputs.

### Fixed

- Treat structured CLI `status: error` responses as tool failures even when
  their exit code is 1. `fail-on: never` must not hide a denied Pro build.

### Documentation

- Clarify name-verification availability since Core 0.7.1: opt in through
  existing build `extra-args`; `verify-syntax` remains compilation-only.

- README links to pyobfus's table of what each build mode renames. Directory
  builds rename module-level names and, since pyobfus 0.6.0, function-local
  variables (confirmed against pyobfus 0.6.0).
- README notes pyobfus 0.7.0 (2026-10-12): module attribute access is
  renamed in directory builds, the output changes, and the mapping warning.

## [1.0.1] - 2026-09-10

### Fixed

- Shortened the action description to 111 characters. GitHub Marketplace caps
  it at 125 and refuses the listing above that, which surfaced only on the
  publish page — the metadata was otherwise valid. CI now asserts the limit so
  it fails in the repository instead.

  No behaviour change; `action.yml` metadata only. 1.0.0 works, it just cannot
  be listed on Marketplace.

## [1.0.0] - 2026-09-10

### Added

- Initial release. A composite action that runs `pyobfus --check` or an
  obfuscated build in CI.

- **`check` mode** writes SARIF 2.1.0 for GitHub Code Scanning and a JSON
  result, and renders a per-severity findings table in the job summary.

- **`build` mode** produces obfuscated output, with optional `--verify-syntax`
  (in-memory compilation, no import, no execution, no `__pycache__`) and an
  optional local JSON provenance manifest.

- **`fail-on` separates findings from tool errors.** `high` (default) matches
  the CLI, `any` fails on any finding, `never` never fails on findings so a
  later step can upload the SARIF. A pyobfus tool error fails the step under
  every setting — the `|| true` workaround this replaces could not make that
  distinction, and silently turned a bad path into a clean-looking scan.

- For findings, report artifacts and step outputs are written before the
  `fail-on` decision, so an upload step still has a file when that gate trips.
  CLI tool errors publish only `exit-code` and `status: error`, then fail before
  the driver saves the JSON result or writes the job summary.

- Step outputs: `status`, `exit-code`, `sarif-file`, `json-file`,
  `files-scanned`, `findings-total`, per-severity counts, and the `version` of
  pyobfus that actually ran.

- `pyobfus-version` pins the installed version; `install: false` skips
  installation when an earlier step already provided it.

### Notes

- SARIF upload is deliberately left to `github/codeql-action/upload-sarif`.
  Bundling it would force `security-events: write` on consumers who only want
  the JSON.
- CI exercises the action against real fixtures on Ubuntu, macOS and Windows,
  including an assertion that `fail-on: never` still fails on a nonexistent
  path.
