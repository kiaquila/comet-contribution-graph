# Tasks for OSV Scanner Action maintenance

- [x] Verify the official v2.8.0 tag matches Dependabot's immutable SHA.
- [x] Preserve OSV workflow policy and the scanner arguments.
- [x] Pin the HTML lint plugin's parser to `htmlparser2` 11.0.0. The lockfile
      resolves `domutils` 4.1.2 through the parser's declared dependencies.
- [x] Verify a frozen install and prototype lint.
- [x] Verify that an inline callback violation reports
      `unicorn/no-array-callback-reference`.
- [x] Run full preflight (180 tests passed).
- [ ] Confirm the GitHub scan, required checks, and final-head Codex review.
- [ ] Confirm review threads are resolved, hold for two minutes, and merge.

## Process memory

The initial guard run required feature memory for the workflow update. The
initial OSV scan reported six advisories against `domutils` 3.2.2. Using the
first parser major with native support for `domutils` 4 keeps the DOM
dependency versions aligned. The development-only fix stays within the lint
plugin's dependency chain.
