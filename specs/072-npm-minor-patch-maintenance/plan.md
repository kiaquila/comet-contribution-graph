# Plan for December development tooling maintenance

1. Confirm PR #84 contains the latest protected base and that its manifest
   and lockfile retain the patched DOM dependency chain.
2. Install from the frozen lockfile and verify the updated development tools
   with the existing lint, validation, and compiler configuration.
3. Run preflight and compare the rebuilt Action with the tracked artifact.
4. Obtain final-head Codex review. Recheck requirements after the
   two-minute hold, then merge through GitHub.
