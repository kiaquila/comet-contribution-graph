# Tasks: npm minor and patch maintenance

## Setup

- [x] Confirm PR #77 base, head, branch, and dependency-only diff.
- [x] Inspect the original `guard`, `osv-scan`, and `AI Review` states.

## Implementation

- [x] Preserve the grouped direct dependency updates without policy changes.
- [x] Accept the lockfile-only `globals` update within its existing range.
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

- The original Dependabot head failed `guard` because it lacked durable docs
  and a complete feature-memory triad.

### Decisions

- Keep the update dependency-only and preserve all validation configuration.
- Accept `globals` 17.15.0 as the only lockfile-only direct tooling update.
- Retain all security-fixed resolutions without new cooldown exceptions or OSV
  suppressions.

### Known Issues

- None identified during implementation.
