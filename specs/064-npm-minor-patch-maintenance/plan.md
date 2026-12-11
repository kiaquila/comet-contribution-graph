# Plan: npm minor and patch maintenance

1. Inspect PR #75 against the current `main` base and confirm the grouped
   dependency-only diff and failing gates.
2. Merge current `main` so the preceding workflow and supply-chain fixes remain
   present.
3. Resolve the lockfile conflict by keeping the updated direct dependencies
   together with the patched `cross-spawn` and `minimatch` floors.
4. Preserve all lint, type-checking, HTML-validation, and formatting policy.
5. Add the required feature memory and durable dependency-maintenance record.
6. Complete a frozen install and run the full preflight chain.
7. Publish the final head and request one trusted Codex review for that SHA.
8. Confirm every required check, review thread, and mergeability condition,
   observe the two-minute hold, then merge through the permitted method.

## Risks

- The branch and current base both change lockfile entries, so conflict
  resolution must retain the dependency upgrades and the security fixes.
- A tooling update may expose a validation regression even without a config
  change; the complete preflight chain is the acceptance test.
- Any later push invalidates current-head review evidence and requires a new
  trusted review request for the new SHA.
