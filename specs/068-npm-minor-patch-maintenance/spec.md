# Spec: npm minor and patch maintenance

## Goal

Adopt the grouped Node types, Action bundler, ESLint, HTML validator, and
Prettier updates while preserving the repository's existing type, lint,
validation, formatting, bundle, and supply-chain policy.

## Scope

In scope:

- Update `@types/node` from 26.6.11 to 26.6.12.
- Update `@vercel/ncc` from 0.45.0 to 0.45.1 and rebuild the checked-in Action
  distribution.
- Update ESLint from 10.16.0 to 10.17.0.
- Update html-validate from 11.25.0 to 11.29.0.
- Update Prettier from 3.10.2 to 3.10.3.
- Accept the corresponding transitive lockfile updates while retaining the
  repository's security-fixed resolutions.
- Merge the current base so the preceding Claude Code Action maintenance
  remains present.
- Record feature memory and durable dependency-maintenance evidence.

Out of scope:

- Changing TypeScript, ESLint, html-validate, or formatting configuration.
- Enabling new rules or relaxing existing validation.
- Changing application behavior or unrelated dependencies.

## Acceptance Criteria

1. The manifest and lockfile resolve `@types/node` 26.6.12, `@vercel/ncc`
   0.45.1, ESLint 10.17.0, html-validate 11.29.0, and Prettier 3.10.3.
2. Existing TypeScript, ESLint, HTML-validation, and formatting configuration
   remains unchanged.
3. The Action distribution is rebuilt with NCC 0.45.1 and exactly matches a
   clean `pnpm run build:action` result.
4. The lockfile retains the current security-fixed dependency resolutions.
5. A frozen lockfile install succeeds without further lockfile changes.
6. Type checking, prototype linting, HTML validation, formatting, Action
   distribution verification, and the complete preflight chain pass.
7. The merged branch retains the Claude Code Action maintenance from PR #79.
8. The final diff contains no validation-policy or product-code changes.
9. `baseline-checks`, `guard`, `AI Review`, and `osv-scan` pass on the final
   head, with no unresolved blocking review findings or threads.

## Negative Scenarios

- Validation, lint, type, or formatting configuration is weakened to
  accommodate a dependency regression.
- A new rule or preset behavior is enabled as part of dependency maintenance.
- The NCC update lands without its generated Action artifact.
- A frozen install rewrites the lockfile or resolves unexpected direct
  versions.
- A security-fixed resolution from the current base is lost.
- Review evidence from an earlier head is treated as current.

## Success Criteria

- `pnpm run preflight` succeeds on the final head.
- All four required GitHub checks are green.
- GitHub reports no unresolved review threads before merge.
