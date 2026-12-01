# Spec: eslint-plugin-unicorn v80 maintenance

## Goal

Adopt `eslint-plugin-unicorn` v80 while preserving the repository's existing
lint rules and validation behavior on ESLint 10.15.0.

## Scope

In scope:

- Update `eslint-plugin-unicorn` from v79 to v80.
- Resolve the plugin peer snapshot against ESLint 10.15.0 and the repository's
  existing optional TypeScript 7 dependency.
- Accept the corresponding transitive lockfile updates and removals.
- Merge the current base so the preceding workflow and critical
  `cross-spawn` security maintenance remains present.
- Record feature memory and durable dependency-maintenance evidence.

Out of scope:

- Enabling the three new v80 rules or changing existing lint configuration.
- Opting into `unicorn/no-async-promise-finally` after its removal from the
  recommended and unopinionated presets.
- Changing application behavior, generated Action output, or unrelated direct
  dependencies.

## Acceptance Criteria

1. The manifest and lockfile resolve `eslint-plugin-unicorn` 80.0.0 with
   ESLint 10.15.0 and TypeScript 7.0.2.
2. The existing `unicorn/no-array-callback-reference` rule remains available
   and passes against the current prototype sources.
3. The project continues to satisfy v80's ESLint 10.4+, flat-config, ESM, and
   Node 22.13+ requirements.
4. No new v80 rule or preset behavior is enabled implicitly because the
   repository uses one explicit Unicorn rule rather than a preset.
5. The merged lockfile retains the exact patched `cross-spawn` 7.1.0
   resolution and the repository's other security overrides.
6. A frozen lockfile install succeeds without further lockfile changes.
7. Prototype linting and the complete `pnpm run preflight` chain pass.
8. The final diff contains no lint-policy or product-code changes.
9. `baseline-checks`, `guard`, `AI Review`, and `osv-scan` pass on the final
   head, with no unresolved blocking review findings or threads.

## Negative Scenarios

- Lint configuration is weakened to accommodate a dependency regression.
- A new v80 rule or changed preset membership is adopted implicitly.
- The current base's workflow, dependency, or security maintenance is lost
  while resolving the branch update.
- A frozen install rewrites the lockfile or resolves unexpected direct
  versions.
- Review evidence from an earlier head is treated as current.

## Success Criteria

- `pnpm run preflight` succeeds on the final head.
- All four required GitHub checks are green.
- GitHub reports no unresolved review threads before merge.
