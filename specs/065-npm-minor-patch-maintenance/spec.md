# Spec: npm minor and patch maintenance

## Goal

Adopt the grouped html-validate and Prettier updates while preserving the
repository's existing lint, HTML-validation, formatting, and supply-chain
policy.

## Scope

In scope:

- Update html-validate from 11.24.0 to 11.25.0.
- Update Prettier from 3.10.1 to 3.10.2.
- Accept the lockfile-only `globals` update from 17.14.0 to 17.15.0.
- Retain the current security-fixed dependency resolutions.
- Record feature memory and durable dependency-maintenance evidence.

Out of scope:

- Changing ESLint, html-validate, or formatting configuration.
- Enabling new rules or relaxing existing validation.
- Changing application behavior, Action output, or unrelated dependencies.

## Acceptance Criteria

1. The manifest and lockfile resolve html-validate 11.25.0 and Prettier 3.10.2.
2. The lockfile resolves `globals` 17.15.0 without changing its existing
   manifest range.
3. Existing ESLint, HTML-validation, and formatting configuration remains
   unchanged.
4. The lockfile retains the current security-fixed dependency resolutions.
5. A frozen lockfile install succeeds without further lockfile changes.
6. Prototype linting, HTML validation, formatting, the Action distribution
   check, and the complete preflight chain pass.
7. The final diff contains no validation-policy or product-code changes.
8. `baseline-checks`, `guard`, `AI Review`, and `osv-scan` pass on the final
   head, with no unresolved blocking review findings or threads.

## Negative Scenarios

- Validation or formatting configuration is weakened to accommodate a
  dependency regression.
- A new rule or preset behavior is enabled as part of dependency maintenance.
- A frozen install rewrites the lockfile or resolves unexpected direct
  versions.
- A security-fixed resolution from the current base is lost.
- Review evidence from an earlier head is treated as current.

## Success Criteria

- `pnpm run preflight` succeeds on the final head.
- All four required GitHub checks are green.
- GitHub reports no unresolved review threads before merge.
