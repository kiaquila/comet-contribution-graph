# Plan: eslint-plugin-unicorn v80 maintenance

1. Inspect PR #73 against the current `main` base and review the official v80
   release notes and compatibility requirements.
2. Merge the current `main` base so the preceding workflow, dependency, and
   critical security maintenance remain intact.
3. Resolve the lockfile to combine ESLint 10.15.0 with Unicorn 80.0.0 without
   changing the repository's lint configuration.
4. Confirm the explicit `unicorn/no-array-callback-reference` rule remains
   available and no new preset behavior is adopted.
5. Add the required feature memory and durable dependency-maintenance record.
6. Complete a frozen install, run prototype linting, and run the full preflight
   chain.
7. Publish the final head and request one trusted Codex review for that SHA.
8. Confirm every required check, review thread, and mergeability condition,
   observe the two-minute hold, then merge through the repository's permitted
   method.

## Risks

- v80 removes `no-async-promise-finally` from two presets and adds three new
  rules; this repository uses neither the presets nor that rule, and explicit
  prototype linting verifies the configured rule does not regress.
- The plugin raises its Node floor to 22.13; the project already requires
  Node 24+ and satisfies the new floor.
- Any later push invalidates current-head review evidence and requires a new
  trusted review request for the new SHA.
