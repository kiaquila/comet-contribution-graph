# Plan for December development-tooling maintenance

1. Merge current `main` into PR #82 and verify that the manifest and lockfile
   retain the patched parser chain from PR #81.
2. Install from the frozen lockfile and rebuild the Action. Compare the
   result with the checked-in distribution.
3. Run the complete preflight chain with the existing repository policies.
4. Check the required GitHub jobs and Codex review for the published head,
   then hold for two minutes and recheck before merge.
