# Plan for ESLint Unicorn v81 maintenance

1. Confirm Dependabot's rebased head contains current `main` and the patched
   HTML parser dependency chain.
2. Review the v81 release changes against the repository's explicit lint
   rule selection.
3. Verify a frozen install, both outcomes of the inline callback lint
   probe, and the full preflight chain.
4. Obtain a current-head Codex review, verify all required GitHub checks
   and threads, and recheck after the two-minute hold before merge.
