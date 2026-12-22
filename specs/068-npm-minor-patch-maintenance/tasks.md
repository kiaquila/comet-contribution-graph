# Tasks: npm minor and patch maintenance

## Setup

- [x] Confirm PR #80 base, head, branch, and dependency-only diff.
- [x] Inspect the original `baseline-checks`, `guard`, `osv-scan`, and
      `AI Review` states.
- [x] Review current upstream documentation and release behavior for the
      updated lint, formatting, validation, and bundling tools.

## Implementation

- [x] Merge current `main` and retain PR #79's Claude Code Action maintenance.
- [x] Preserve the grouped direct dependency updates without policy changes.
- [x] Accept only the corresponding transitive lockfile updates.
- [x] Rebuild the checked-in Action distribution with NCC 0.45.1.
- [x] Retain the current security-fixed dependency resolutions.
- [x] Add complete feature memory for the dependency-only update.
- [x] Update the durable dependency-maintenance ledger.

## Verification

- [x] Complete a frozen lockfile install.
- [x] Run `pnpm run preflight` on the final local implementation (180 tests
      passed).
- [ ] Publish the final head and request current-head Codex review once.
- [ ] Confirm the required GitHub checks and review threads are clear.
- [ ] Observe the two-minute merge-ready hold and confirm the PR is merged.

## Process Memory

### Dead Ends

- The original Dependabot head failed `baseline-checks` because NCC 0.45.1
  changed the generated Action bundle while `dist-action/index.js` remained
  built by NCC 0.45.0.
- The original Dependabot head failed `guard` because it lacked durable docs
  and a complete feature-memory triad.

### Decisions

- Keep the update dependency-only and preserve all validation configuration.
- Rebuild the checked-in Action artifact with the proposed NCC version instead
  of weakening or bypassing distribution verification.
- Accept the lockfile's matching parser, validator, cache, and glob dependency
  updates while retaining all repository-owned security overrides.

### Known Issues

- None identified during implementation.
