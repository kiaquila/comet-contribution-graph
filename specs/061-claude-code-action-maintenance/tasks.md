# Tasks: Claude Code Action maintenance

## Setup

- [x] Confirm PR #72 base, head, branch, and dependency-only diff.
- [x] Confirm the official v1.0.286 tag resolves to Dependabot's proposed SHA.
- [x] Review upstream release notes from v1.0.277 through v1.0.286.

## Implementation

- [x] Preserve the two immutable action reference updates.
- [x] Retain the explicit permission mode and strict tool allow lists.
- [x] Preserve workflow triggers, permissions, checkout behavior, inputs,
      secrets, prompts, and same-repository trust checks.
- [x] Add complete feature memory for the maintenance update.
- [x] Update the durable dependency-maintenance record.

## Verification

- [x] Run `pnpm run preflight` on the final local implementation (180 tests
      passed).
- [ ] Publish the final head and request current-head Codex review once.
- [ ] Confirm the required GitHub checks and review threads are clear.
- [ ] Observe the two-minute merge-ready hold and confirm the PR is merged.

## Process Memory

### Dead Ends

- The original Dependabot head failed `guard` because the control-plane change
  lacked a complete feature-memory triad.

### Decisions

- Accept v1.0.277's base-branch instruction behavior as a security hardening
  boundary for pull requests.
- Keep the new fork opt-in disabled and make no workflow-policy changes.
- Preserve the dormant Claude review workflow without enabling its backend.

### Known Issues

- Claude review remains non-operational by repository policy; this update does
  not enable or validate that backend.
