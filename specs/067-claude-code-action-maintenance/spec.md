# Spec: Claude Code Action maintenance

## Goal

Adopt `anthropics/claude-code-action` 1.0.298 while preserving the
repository's existing Claude workflow permissions, trust boundaries, and
comment-driven behavior.

## Scope

In scope:

- Keep Dependabot's immutable Claude Code Action SHA update in the Claude
  implementation and dormant review workflows.
- Preserve the explicit permission mode, strict tool allow lists, prompts,
  secrets, triggers, permissions, checkout behavior, and same-repository trust
  checks.
- Accept upstream's approvals policy, safer base-branch configuration restore,
  stricter `gh` flag validation, and rendered GitHub text handling.
- Record maintenance intent and verification evidence.

Out of scope:

- Enabling the non-operational Claude review backend.
- Opting into fork pull requests or changing workflow policy.
- Updating unrelated dependencies or product code.

## Acceptance Criteria

1. Both Claude workflows pin `anthropics/claude-code-action` to
   `bbf0250c9672175517039bce8e01e0ec1dfc7b23` for v1.0.298.
2. The official annotated v1.0.298 tag resolves to the pinned commit.
3. Both workflows retain `--permission-mode acceptEdits` before their existing
   `--allowedTools` arguments, and no fork opt-in is added.
4. Workflow triggers, permissions, checkout behavior, inputs, secrets,
   prompts, and same-repository trust checks remain unchanged.
5. Repository preflight and all required GitHub checks pass.
6. Final-head Codex review has no unresolved blocking findings.

## Negative Scenarios

1. A mutable action tag or unrelated workflow-policy change must be rejected.
2. Removing the explicit permission mode or weakening tool allow lists must
   be rejected.
3. Enabling fork execution, relaxing validation, or bypassing branch
   protection must not be used to land the update.
4. Review evidence from an earlier head must not be treated as current.

## Success Criteria

- `pnpm run preflight` succeeds on the final local head.
- `baseline-checks`, `guard`, `AI Review`, and `osv-scan` are green.
- GitHub reports no unresolved review threads before merge.
