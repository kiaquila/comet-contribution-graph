# Spec for ESLint Unicorn v81 maintenance

## Goal

Adopt eslint-plugin-unicorn 81.0.2 for the prototype JavaScript lint check.

## Scope

- Keep Dependabot's plugin update and its transitive lockfile resolutions.
- Preserve the flat ESLint configuration and its explicitly enabled rules.
- Preserve the OSV Scanner Action pin and patched HTML parser chain from
  PR #81.

## Acceptance criteria

- A frozen install resolves eslint-plugin-unicorn 81.0.2 with ESLint
  10.17.0.
- Prototype lint and the full preflight chain pass.
- The existing Unicorn rule still reports a direct array callback reference
  in an inline script and accepts its wrapper form.
- Required GitHub checks and final-head Codex review pass before merge.

## Negative scenarios

- A removed rule or broken HTML extraction fails the inline lint probe.
- Any lint configuration change that enables additional Unicorn rules or
  suppresses the existing rule is outside the update scope.
