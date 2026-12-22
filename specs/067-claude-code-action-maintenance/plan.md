# Plan: Claude Code Action maintenance

1. Inspect PR #79 against current `main` and confirm the official v1.0.298
   annotated tag resolves to Dependabot's pinned commit.
2. Review the upstream v1.0.296 to v1.0.298 commit and release delta while
   preserving the repository trust boundary and workflow inputs.
3. Keep the two immutable workflow reference updates without opting into fork
   execution or otherwise changing workflow policy.
4. Add complete feature memory and update durable dependency maintenance.
5. Complete a frozen install and run the full preflight chain.
6. Publish the final head and request one trusted Codex review for that SHA.
7. Confirm every required check, review thread, and mergeability condition,
   observe the two-minute hold, then merge through the permitted method.

## Risks

- Upstream changes how issue, pull-request, comment, and review text reaches
  prompts; changing local prompts or permissions in the same maintenance PR
  would make that trust-boundary update harder to audit.
- Upstream restores protected configuration from the base branch more
  selectively; weakening local tool allow lists would expand the workflow
  trust boundary and is out of scope.
- Any later push invalidates current-head review evidence and requires a new
  trusted review request for the new SHA.
