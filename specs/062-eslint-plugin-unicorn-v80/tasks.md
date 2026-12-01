# Tasks: eslint-plugin-unicorn v80 maintenance

## Setup

- [x] Confirm PR #73 base, head, branch, and dependency-only diff.
- [x] Review the official v80 release notes and compatibility requirements.
- [x] Merge the current `main` base after PR #72.

## Implementation

- [x] Preserve the direct Unicorn v80 update without lint-policy changes.
- [x] Resolve the lockfile for ESLint 10.15.0 and Unicorn 80.0.0.
- [x] Retain the merged workflow, dependency, and `cross-spawn` security
      maintenance.
- [x] Add complete feature memory for the dependency-only update.
- [x] Update the durable dependency-maintenance ledger.

## Verification

- [x] Complete a frozen lockfile install.
- [x] Confirm `unicorn/no-array-callback-reference` remains available.
- [x] Run prototype linting and `pnpm run preflight` on the final local
      implementation (180 tests passed).
- [ ] Publish the final head and request current-head Codex review once.
- [ ] Confirm the required GitHub checks and review threads are clear.
- [ ] Observe the two-minute merge-ready hold and confirm the PR is merged.

## Process Memory

### Dead Ends

- The original Dependabot head failed `guard` because it lacked durable docs
  and a complete feature-memory triad.

### Decisions

- Keep the update dependency-only and preserve all lint configuration.
- Accept v80's transitive dependency removals and compatible patch updates as
  lockfile effects of the plugin upgrade.
- Do not enable the three new v80 rules or opt into
  `unicorn/no-async-promise-finally`.

### Known Issues

- None identified during implementation.
