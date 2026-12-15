# Plan: Claude Code Action maintenance

1. Inspect PR #78 against current `main` and confirm the official v1.0.296
   annotated tag resolves to Dependabot's pinned commit.
2. Review the upstream v1.0.290 to v1.0.296 commit and release delta while
   preserving the repository trust boundary and workflow inputs.
3. Merge current `main` so the preceding dependency maintenance remains
   present.
4. Keep the two immutable workflow reference updates without opting into fork
   execution or otherwise changing workflow policy.
5. Add complete feature memory and update durable dependency maintenance.
6. Complete a frozen install and run the full preflight chain.
7. Publish the final head and request one trusted Codex review for that SHA.
8. Confirm every required check, review thread, and mergeability condition,
   observe the two-minute hold, then merge through the permitted method.

## Risks

- Upstream changes restoration behavior around `.gitattributes`; changing
  repository workflow inputs alongside that hardening would make the
  maintenance diff harder to audit.
- The action adds file-tool restrictions for Mix directories; relaxing the
  repository's existing tool allow lists would expand the local trust boundary
  and is out of scope.
- Any later push invalidates current-head review evidence and requires a new
  trusted review request for the new SHA.
