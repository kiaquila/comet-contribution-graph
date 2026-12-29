# Tasks for ESLint Unicorn v81 maintenance

- [x] Confirm the Dependabot head includes current `main` and its DOM
      dependency fix.
- [x] Review the v81 changes against the configured Unicorn rule.
- [x] Complete a frozen install and verify the rule's positive and negative
      inline script cases.
- [x] Run full preflight (180 tests passed).
- [ ] Confirm required checks and final-head Codex review.
- [ ] Resolve any review threads, hold for two minutes, and verify the merge.

## Process memory

Dependabot rebased the branch onto the OSV Scanner Action update and
recomputed the lockfile. The updated plugin still reports direct array
callback references in inline scripts with the current ESLint configuration.
