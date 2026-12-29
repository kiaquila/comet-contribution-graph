# Spec for December development tooling maintenance

## Goal

Adopt globals 17.15.1, html-validate 11.30.0, and TypeScript 7.1.2 through
the grouped Dependabot update.

## Scope

- Update the three development dependencies and their lockfile resolutions.
- Preserve the existing lint, HTML validation, compiler, and release-age
  settings.
- Retain the patched DOM dependency chain and ESLint Unicorn 81.0.2 from
  the current base.

## Acceptance criteria

- A frozen install selects the requested versions.
- Prototype JavaScript lint, HTML validation, type checking, and the full
  preflight chain pass.
- The rebuilt GitHub Action matches the checked-in distribution.
- GitHub checks are green and current-head Codex review threads are resolved
  before merge.

## Negative scenarios

- A compiler update that changes the Action bundle fails the distribution
  comparison until the checked-in bundle matches.
- Reintroducing the vulnerable DOM resolver fails the dependency scan.
