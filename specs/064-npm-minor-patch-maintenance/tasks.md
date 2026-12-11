# Tasks: npm minor and patch maintenance

## Setup

- [x] Confirm PR #75 base, head, branch, and dependency-only diff.
- [x] Inspect the original `guard`, `osv-scan`, and `AI Review` failures.
- [x] Merge current `main` after PR #74.

## Implementation

- [x] Preserve the grouped direct dependency updates without policy changes.
- [x] Resolve the lockfile with the current base's security-fixed resolutions.
- [x] Retain the merged workflow and dependency maintenance from PR #74.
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
- The original head inherited vulnerable `cross-spawn` 7.1.0 and `minimatch`
  11.0.9; merging current `main` supplied the already-reviewed fixed versions.
- Merging current `main` produced a lockfile conflict at the `minimatch`
  resolution; keeping 11.0.10 preserved the security fix while the grouped
  direct dependency updates remained intact.

### Decisions

- Keep the update dependency-only and preserve all validation configuration.
- Accept only the transitive lockfile changes produced by the three direct
  tooling updates.
- Reuse the current base's eligible patched security floors without adding a
  cooldown exception or weakening OSV scanning.

### Known Issues

- None identified during implementation.
