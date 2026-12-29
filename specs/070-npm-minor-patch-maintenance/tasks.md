# Tasks for December development-tooling maintenance

- [x] Synchronize with `main` and preserve the patched parser chain and OSV
      Scanner Action v2.8.0.
- [x] Install from the frozen lockfile and confirm the requested versions.
- [x] Rebuild the Action with TypeScript 7.1.2 and compare the distribution.
- [x] Run full preflight (180 tests passed).
- [ ] Confirm required GitHub checks and current-head Codex review.
- [ ] Resolve any review threads, hold the ready head, and verify the merge.

## Process memory

The original head reported the same vulnerable DOM dependency fixed in PR
#81. Merging current `main` carried that fix forward. The compiler upgrade
produced the same checked-in Action bundle, so no generated files needed
updating.
