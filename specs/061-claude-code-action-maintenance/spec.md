# Spec: Claude Code Action maintenance

## Goal

Adopt `anthropics/claude-code-action` 1.0.286 while preserving the
repository's existing Claude workflow permissions, trust boundaries, and
comment-driven behavior.

## Scope

In scope:

- Keep Dependabot's immutable Claude Code Action SHA update in the Claude
  implementation and dormant review workflows.
- Preserve the explicit permission mode and strict tool allow lists introduced
  during the 1.0.276 maintenance update.
- Record the upstream 1.0.277 base-branch instruction change and confirm that
  it does not require a repository workflow change.
- Raise transitive `cross-spawn` from 7.0.6 to 7.1.0 to remediate the critical
  `GHSA-ghv9-86vm-4v8m` advisory reported by the fail-closed OSV gate.
- Record the maintenance intent and verification evidence.

Out of scope:

- Enabling the non-operational Claude review backend.
- Allowing fork pull requests or changing workflow triggers, permissions,
  inputs, secrets, prompts, or checkout behavior.
- Updating unrelated dependencies or product code.

## Acceptance Criteria

1. Both Claude workflows pin `anthropics/claude-code-action` to
   `acfe7992852970efb4fee683d63d628e3e52df67` for v1.0.286.
2. Both comment-driven Claude workflows retain `--permission-mode acceptEdits`
   before their existing `--allowedTools` arguments.
3. The workflows preserve their existing triggers, permissions, checkout
   behavior, inputs, secrets, prompts, and same-repository trust checks.
4. The v1.0.277 behavior that uses base-branch instructions for pull requests
   is accepted as an upstream security boundary; no fork opt-in is added.
5. The pnpm override resolves ESLint's transitive `cross-spawn` dependency to
   the first patched release, 7.1.0, without suppressing the OSV finding.
6. Repository preflight and all required GitHub checks pass.
7. Final-head Codex review has no unresolved blocking findings.

## Negative Scenarios

1. A mutable action tag or unrelated workflow-policy change must be rejected.
2. Removing the explicit permission mode or weakening the existing tool allow
   lists must be rejected.
3. Enabling fork execution, relaxing validation, or bypassing branch
   protection must not be used to land the update.
4. Suppressing the critical `cross-spawn` advisory or weakening the OSV gate
   must be rejected.
5. Review evidence from an earlier head must not be treated as current.

## Success Criteria

- `pnpm run preflight` succeeds on the final local head.
- `baseline-checks`, `guard`, `AI Review`, and `osv-scan` are green.
- GitHub reports no unresolved review threads before merge.
