# Spec for OSV Scanner Action maintenance

## Goal

Adopt the OSV Scanner Action v2.8.0 and fix the vulnerable development
dependency reported by the required lockfile scan.

## Scope

- Update the scanner's immutable action pin.
- Scope the parser override to `eslint-plugin-html@8.2.1` and resolve a
  supported `domutils` 4.x release through that parser.
- Preserve the workflow triggers, permissions, scan arguments, and failure
  behavior, along with the existing lint rules and release-age policy.

## Acceptance criteria

- The action pin matches the official v2.8.0 release.
- The lockfile resolves `domutils` 4.1.2 in the lint dependency chain and
  contains no `domutils` 3.2.2 entry.
- A frozen install and preflight pass. ESLint still reports violations in
  inline prototype scripts.
- All required GitHub checks pass and final-head Codex review threads are
  resolved before merge.

## Negative scenarios

- An advisory suppression or scan configured to succeed on findings would
  fail the scan behavior requirement.
- A clean lint run alone would miss a broken HTML parser integration that
  silently skips inline scripts. An inline rule violation must still fail.
