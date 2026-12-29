# Spec for December development-tooling maintenance

## Goal

Adopt html-validate 11.30.0 and TypeScript 7.1.2 through the grouped
Dependabot update.

## Scope

- Update the two development dependencies and their lockfile entries.
- Preserve the existing HTML, lint, compiler, and release-age settings.
- Keep the patched DOM dependency chain and the OSV Scanner Action pin from
  PR #81.

## Acceptance criteria

- A frozen install resolves html-validate 11.30.0 and TypeScript 7.1.2.
- HTML validation, strict type checking, Action build and distribution
  verification, and the full preflight chain pass.
- The rebuilt Action bundle matches the checked-in distribution.
- All required GitHub checks pass and final-head Codex review threads are
  resolved before merge.

## Negative scenarios

- Reverting the patched DOM dependency or the scanner pin would regress
  the supply-chain fix.
- A compiler update that changes the bundled output without a matching
  distribution update fails the existing CI distribution comparison.
