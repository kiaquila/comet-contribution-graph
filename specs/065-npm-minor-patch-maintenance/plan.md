# Plan: npm minor and patch maintenance

1. Inspect PR #77 against the current `main` base and confirm the grouped
   dependency-only diff and failing gates.
2. Preserve the proposed direct versions and lockfile-only `globals` update.
3. Confirm the current security-fixed resolutions remain present.
4. Preserve all lint, HTML-validation, and formatting policy.
5. Add the required feature memory and durable dependency-maintenance record.
6. Complete a frozen install and run the full preflight chain.
7. Publish the final head and request one trusted Codex review for that SHA.
8. Confirm every required check, review thread, and mergeability condition,
   observe the two-minute hold, then merge through the permitted method.

## Risks

- A tooling patch may expose a validation or formatting regression even
  without a configuration change; the complete preflight chain is the
  acceptance test.
- The lockfile-only `globals` update could affect prototype linting despite
  staying within the existing manifest range.
- Any later push invalidates current-head review evidence and requires a new
  trusted review request for the new SHA.
