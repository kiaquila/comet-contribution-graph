# Tasks: Claude Code Action maintenance

## Setup

- [x] Confirm PR #74 base, head, branch, and dependency-only diff.
- [x] Confirm the official v1.0.290 annotated tag resolves to Dependabot's
      proposed commit.
- [x] Review official release notes for v1.0.287 through v1.0.290.

## Implementation

- [x] Preserve both immutable action reference updates.
- [x] Retain the explicit permission mode, strict tool allow lists, and fork
      opt-in disabled.
- [x] Preserve workflow triggers, permissions, checkout behavior, inputs,
      secrets, prompts, and same-repository trust checks.
- [x] Raise transitive `cross-spawn` to 7.1.1 and resolve `minimatch` to
      11.0.10 without adding a release-age exception.
- [x] Add complete feature memory and update durable maintenance evidence.

## Verification

- [x] Complete a frozen lockfile install.
- [x] Run `pnpm run preflight` on the final local implementation (180 tests
      passed).
- [ ] Publish the final head and request current-head Codex review once.
- [ ] Confirm required GitHub checks and review threads are clear.
- [ ] Observe the two-minute merge-ready hold and confirm the PR is merged.

## Process Memory

### Dead Ends

- The original Dependabot head failed `guard` because the control-plane change
  lacked a complete feature-memory triad.
- The original head's fail-closed OSV scan reported high-severity
  `GHSA-w3gc-668g-rf8f` in `cross-spawn` 7.1.0 and low-severity
  `GHSA-3924-r96c-gp9w` in `minimatch` 11.0.8.

### Decisions

- Accept upstream's security and lifecycle hardening while preserving all
  repository-owned workflow policy.
- Keep fork execution disabled and make no workflow-policy changes.
- Use fixed versions that already satisfy the release-age policy rather than
  adding exceptions or weakening OSV.
- Preserve the dormant Claude review workflow without enabling its backend.

### Known Issues

- Claude review remains non-operational by repository policy; this update does
  not enable or validate that backend.
