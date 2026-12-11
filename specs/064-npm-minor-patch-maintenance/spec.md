# Spec: npm minor and patch maintenance

## Goal

Adopt the grouped `@types/node`, ESLint, and html-validate updates while
preserving the repository's existing lint, type-checking, HTML-validation, and
supply-chain policy.

## Scope

In scope:

- Update `@types/node` from 26.6.6 to 26.6.11.
- Update ESLint from 10.15.0 to 10.16.0.
- Update html-validate from 11.21.1 to 11.24.0.
- Accept the corresponding lockfile-only transitive updates.
- Merge the current base so the preceding workflow maintenance and patched
  `cross-spawn` and `minimatch` resolutions remain present.
- Record feature memory and durable dependency-maintenance evidence.

Out of scope:

- Changing ESLint, TypeScript, html-validate, or formatting configuration.
- Enabling new rules or relaxing existing validation.
- Changing application behavior, Action output, or unrelated dependencies.

## Acceptance Criteria

1. The manifest and lockfile resolve `@types/node` 26.6.11, ESLint 10.16.0,
   and html-validate 11.24.0.
2. The existing ESLint flat config, explicit Unicorn rule, TypeScript config,
   HTML-validation policy, and formatting configuration remain unchanged.
3. The merged lockfile retains `cross-spawn` 7.1.1 and `minimatch` 11.0.10 so
   `GHSA-w3gc-668g-rf8f` and `GHSA-3924-r96c-gp9w` remain remediated.
4. A frozen lockfile install succeeds without further lockfile changes.
5. Prototype linting, HTML validation, strict type checking, formatting, the
   Action distribution check, and the complete preflight chain pass.
6. The final diff contains no validation-policy or product-code changes.
7. `baseline-checks`, `guard`, `AI Review`, and `osv-scan` pass on the final
   head, with no unresolved blocking review findings or threads.

## Negative Scenarios

- Validation configuration is weakened to accommodate a dependency regression.
- A new rule or preset behavior is enabled as part of dependency maintenance.
- The current base's workflow or security maintenance is lost while resolving
  the lockfile conflict.
- A frozen install rewrites the lockfile or resolves unexpected direct versions.
- Review evidence from an earlier head is treated as current.

## Success Criteria

- `pnpm run preflight` succeeds on the final head.
- All four required GitHub checks are green.
- GitHub reports no unresolved review threads before merge.
