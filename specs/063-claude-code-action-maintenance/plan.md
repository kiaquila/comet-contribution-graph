# Plan: Claude Code Action maintenance

1. Inspect PR #74 against current `main` and confirm the official v1.0.290
   annotated tag resolves to Dependabot's pinned commit.
2. Review upstream releases v1.0.287 through v1.0.290 and preserve the current
   repository trust boundary and workflow inputs.
3. Keep the two immutable workflow reference updates without opting into fork
   execution or otherwise changing workflow policy.
4. Resolve the fail-closed OSV findings with the first fixed `cross-spawn`
   release and an eligible fixed `minimatch` release, without new cooldown
   exceptions.
5. Add complete feature memory and update durable dependency maintenance.
6. Run a frozen install and the complete local preflight chain.
7. Publish the final head and request one trusted Codex review for that SHA.
8. Confirm every required check, review thread, and mergeability condition,
   observe the two-minute hold, then merge through the permitted method.

## Risks

- v1.0.288 changes fork handling; opting in would expand the current trust
  boundary and is explicitly out of scope.
- The action now restores `GITHUB_OUTPUT`; changing repository workflow inputs
  alongside that upstream hardening would make the maintenance diff harder to
  audit.
- The lockfile must not select the too-recent `minimatch` 11.0.11 release while
  the seven-day release-age policy is active.
- Any later push invalidates current-head review evidence and requires a new
  trusted review request for the new SHA.
