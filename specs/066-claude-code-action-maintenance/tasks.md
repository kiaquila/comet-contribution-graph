# Tasks: Claude Code Action maintenance

## Setup

- [x] Confirm PR #78 base, head, branch, and workflow-only diff.
- [x] Confirm the official v1.0.296 annotated tag resolves to Dependabot's
      proposed commit.
- [x] Review the official v1.0.290 to v1.0.296 commit and release delta.

## Implementation

- [x] Merge the current base after PR #77.
- [x] Preserve both immutable action reference updates.
- [x] Retain the explicit permission mode, strict tool allow lists, and fork
      opt-in disabled.
- [x] Preserve workflow triggers, permissions, checkout behavior, inputs,
      secrets, prompts, and same-repository trust checks.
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

### Decisions

- Accept upstream's patch-level security and lifecycle hardening while
  preserving all repository-owned workflow policy.
- Keep fork execution disabled and make no workflow-policy changes.
- Preserve the dormant Claude review workflow without enabling its backend.
- Merge current `main` so PR #77's dependency maintenance remains present.

### Known Issues

- Claude review remains non-operational by repository policy; this update does
  not enable or validate that backend.
