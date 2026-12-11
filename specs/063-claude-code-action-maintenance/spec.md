# Spec: Claude Code Action maintenance

## Goal

Adopt `anthropics/claude-code-action` 1.0.290 while preserving the
repository's existing Claude workflow permissions, trust boundaries, and
comment-driven behavior.

## Scope

In scope:

- Keep Dependabot's immutable Claude Code Action SHA update in the Claude
  implementation and dormant review workflows.
- Preserve the explicit permission mode, strict tool allow lists, prompts,
  secrets, triggers, permissions, checkout behavior, and same-repository trust
  checks.
- Accept upstream cancellation cleanup, default fork refusal, plain-text
  logging, buffered comment handling, and `GITHUB_OUTPUT` restoration.
- Raise transitive `cross-spawn` from 7.1.0 to 7.1.1 and resolve `minimatch`
  from 11.0.8 to 11.0.10 to remediate the current OSV findings.
- Record maintenance intent and verification evidence.

Out of scope:

- Enabling the non-operational Claude review backend.
- Opting into fork pull requests or changing workflow policy.
- Updating unrelated dependencies or product code.

## Acceptance Criteria

1. Both Claude workflows pin `anthropics/claude-code-action` to
   `4411a9e9b0283becf4b924f7bce360fd7756c78c` for v1.0.290.
2. Both workflows retain `--permission-mode acceptEdits` before their existing
   `--allowedTools` arguments, and no `allow_fork_prs` opt-in is added.
3. Workflow triggers, permissions, checkout behavior, inputs, secrets,
   prompts, and same-repository trust checks remain unchanged.
4. The lockfile resolves `cross-spawn` to 7.1.1 or newer and `minimatch` to
   11.0.10 or newer without suppressing `GHSA-w3gc-668g-rf8f` or
   `GHSA-3924-r96c-gp9w`.
5. No new release-age exception is added for either remediation because both
   fixed versions have cleared the seven-day policy.
6. Repository preflight and all required GitHub checks pass.
7. Final-head Codex review has no unresolved blocking findings.

## Negative Scenarios

1. A mutable action tag or unrelated workflow-policy change must be rejected.
2. Removing the explicit permission mode or weakening tool allow lists must
   be rejected.
3. Enabling fork execution, relaxing validation, or bypassing branch
   protection must not be used to land the update.
4. Suppressing either OSV advisory or weakening the fail-closed scan must be
   rejected.
5. Review evidence from an earlier head must not be treated as current.

## Success Criteria

- `pnpm run preflight` succeeds on the final local head.
- `baseline-checks`, `guard`, `AI Review`, and `osv-scan` are green.
- GitHub reports no unresolved review threads before merge.
