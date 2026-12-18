# Changelog

## 1.0.7 - 2026-12-18

- Development and build dependencies moved to fixed releases: `cross-spawn` 7.1.2 (CVE-2026-137197, CVE-2026-137198), `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 7).

## 1.0.6 - 2026-11-04

- Correct the current package version and installation examples in the published README.
- Reject stale README version claims in the packed artifact before npm publication.

## 1.0.5 - 2026-11-04

- Refresh published Stackline aliases and the development dependency closure.
- Use patched current Node.js release gates while preserving historical runtime and compiler coverage.
- Check package and documentation versions against the release manifest.

## 1.0.2 - 2026-09-29

- Replace `@jridgewell/trace-mapping` with exact alias `npm:@stackline/trace-mapping@1.0.0`, preserving existing import names.
- Replace `path-browserify` with exact alias `npm:@stackline/path-browserify@1.0.0`, preserving existing import names.
- Preserve the public API and existing runtime/compiler compatibility.

## [1.0.1] - 2026-09-28

- Parse error-stack locations in linear time to bound malformed-frame processing.
- Correct method aliases for equal-length distinct names and repeated qualified suffixes.
- Generate encoded SBOM package URLs and release notes from the current package version.

- Organize package documentation, preserve API and migration examples, and add Stackline community links.
- Improve package discovery keywords with precise domain terms and `stackline`.
- Pin GitHub Actions release tooling and require an explicit missing-version response before publication.


## 1.0.0

- Continue the complete `source-map-support@0.5.21` CommonJS, deep-entry,
  browser, hook, map, VM, and Error-formatting contract.
- Add a compatible ESM host and first-party TypeScript 3.9 declarations.
- Move synchronous mapping to exact-pinned `@jridgewell/trace-mapping`.
- Stop retaining inspected generated files that have no map.
- Isolate malformed map failures and use prototype-safe caches.
- Preserve `Error.cause`, existing nonzero process exit codes, and modern
  top-level stack excerpts.
- Restore Evan Wallace's MIT text and the copied-V8 BSD-3-Clause attribution.
- Add current CI, CodeQL, package/type/browser/runtime/consumer gates, public
  docs, CycloneDX SBOM generation, and hashed artifact tooling.
