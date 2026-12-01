# Plan: Claude Code Action maintenance

1. Inspect PR #72 against the current `main` base and confirm the official
   v1.0.286 tag resolves to Dependabot's pinned commit.
2. Review upstream release notes from v1.0.277 through v1.0.286, including the
   base-branch instruction and fork-handling changes.
3. Keep the two immutable workflow reference updates without changing the
   repository's existing workflow policy or compatibility flags.
4. Resolve the fail-closed OSV finding by pinning transitive `cross-spawn` to
   the first patched release and documenting the security exception to the
   seven-day release-age policy.
5. Add the required feature memory and durable dependency-maintenance record.
6. Run the full local preflight chain.
7. Publish the final head and request one trusted Codex review for that SHA.
8. Confirm every required check, review thread, and mergeability condition,
   observe the two-minute hold, then merge through the repository's permitted
   method.

## Risks

- v1.0.277 changes which instruction files are trusted for pull requests;
  accepting the update without reviewing that boundary could alter agent
  behavior unexpectedly.
- Later patch releases add fork-related controls; opting in would expand the
  current trust boundary and is explicitly out of scope.
- The patched `cross-spawn` release is newer than the normal seven-day
  release-age floor; the exception must stay exact and advisory-specific.
- Any later push invalidates current-head review evidence and requires a new
  trusted review request for the new SHA.
