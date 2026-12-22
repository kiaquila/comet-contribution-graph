# Plan: npm minor and patch maintenance

1. Inspect PR #80 against the current `main` base and confirm the grouped
   dependency-only diff and failing gates.
2. Merge current `main` so the preceding Claude Code Action maintenance stays
   present.
3. Preserve the five proposed direct versions and accept only their
   corresponding transitive lockfile updates.
4. Rebuild the checked-in Action distribution with NCC 0.45.1.
5. Confirm the current security-fixed resolutions remain present.
6. Preserve all type, lint, HTML-validation, and formatting policy.
7. Add the required feature memory and durable dependency-maintenance record.
8. Complete a frozen install and run the full preflight chain.
9. Publish the final head and request one trusted Codex review for that SHA.
10. Confirm every required check, review thread, and mergeability condition,
    observe the two-minute hold, then merge through the permitted method.

## Risks

- NCC 0.45.1 changes the generated bundle even without source changes; the
  checked-in artifact must be rebuilt and verified rather than ignored.
- Tooling updates may expose lint, type, validation, or formatting regressions
  without a configuration change; the complete preflight chain is the
  acceptance test.
- Any later push invalidates current-head review evidence and requires a new
  trusted review request for the new SHA.
