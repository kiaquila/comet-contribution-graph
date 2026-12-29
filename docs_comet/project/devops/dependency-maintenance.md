# Dependency maintenance

> Audience: maintainers and agents. This document records the durable process
> for dependency-only pull requests.

Dependency upgrades can change build, runtime, or supply-chain behavior even
when the source diff is limited to version references. Keep each update scoped
to its proposed dependency, add complete feature memory, run preflight, and
request a human-authored current-head AI review before merge.

## Recorded updates

- `actions/checkout` v6 → v7: verified across all repository workflows by the
  required GitHub checks and a final-head Codex review.
- `actions/github-script` v8 → v9: verified in the Claude workflow files by
  the same required checks and final-head review process.
- `pnpm/action-setup` v4.3.0 → v6.0.10: verified in CI and PR Guard by the
  same required checks and final-head review process.
- `actions/setup-node` v4 → v7: verified in CI and PR Guard by the same
  required checks and final-head review process.
- `@vercel/ncc` v0.38.4 → v0.44.1 and Prettier v3.8.2 → v3.9.6: verified as
  a grouped development-dependency update, including the Action distribution
  check after rebuilding generated output.
- ESLint v9 → v10: requires the full lint and preflight chain before merge to
  validate compatibility with the repository's lint configuration.
- html-validate v10 → v11: requires the HTML validation and full preflight
  chain with the repository's Node runtime before merge.
- `@actions/exec` v1 → v3: requires Action-entrypoint tests and the bundled
  distribution check before merge.
- TypeScript v5 → v7: requires type checking, Action build, and the complete
  preflight chain before merge. The Action build compiles TypeScript first and
  bundles its emitted JavaScript because NCC v0.44.1 does not load TypeScript
  v7 directly.
- `anthropics/claude-code-action` v1 repin and
  `google/osv-scanner-action` v2.3.8 → v2.5.0: verified as a grouped GitHub
  Actions update by the required checks and a final-head Codex review; both
  actions stay pinned to commit SHAs.
- `globals` v16 → v17: requires prototype linting to confirm the global
  environment names used by the flat ESLint configuration still resolve.
- `@types/node` v24 → v26: requires strict type checking of the renderer, data
  layer, and Action entrypoint before merge.
- `@actions/core` v1 → v3: requires the Action-entrypoint tests and the bundled
  distribution check before merge. The v3 chain pulls `@actions/http-client` v4,
  whose type declarations no longer carry a `/// <reference types="node" />`
  directive, so `tsconfig.json` now names `node` in `types` instead of relying
  on that transitive reference to load the Node global declarations.
- `eslint-plugin-unicorn` v57 → v73: requires the prototype lint run to confirm
  the `unicorn/no-array-callback-reference` rule the flat configuration enables
  still exists in the new rule set.
- Grouped development-dependency maintenance (`@types/node` 26.1.2 → 26.2.0,
  `@vercel/ncc` 0.44.1 → 0.45.0, ESLint 10.8.0 → 10.8.1, `globals` 17.9.0 →
  17.11.0, html-validate 11.6.2 → 11.8.0): requires HTML validation, prototype
  linting, type checking, and the Action distribution check after rebuilding
  the bundle with the new NCC release.
- ESLint 10.8.1 → 10.9.0 and html-validate 11.8.0 → 11.10.0: require the
  complete preflight chain, with particular attention to prototype JavaScript
  linting and HTML validation; no configuration relaxation is in scope.
- `anthropics/claude-code-action` 1.0.190 → 1.0.202 and
  `google/osv-scanner-action` 2.5.0 → 2.5.1: retain immutable SHA pins,
  preserve workflow permissions and trigger policy, and verify the full
  preflight chain before the final-head Codex review.
- `anthropics/claude-code-action` 1.0.202 → 1.0.211: keep the Claude agent
  and dormant Claude review workflows on the same immutable release commit,
  preserve their permissions, triggers, inputs, and prompts, and verify the
  full preflight chain before the final-head Codex review.
- Grouped development-tooling maintenance (`@types/node` 26.2.0 → 26.4.0,
  ESLint 10.9.0 → 10.9.1, `eslint-plugin-html` 8.1.4 → 8.2.0, and
  html-validate 11.10.0 → 11.11.0): requires strict type checking,
  prototype JavaScript linting, HTML validation, the Action distribution
  check, and the complete preflight chain without relaxing configuration.
- `pnpm/action-setup` 6.0.10 → 6.1.0 and
  `anthropics/claude-code-action` 1.0.211 → 1.0.217: retain immutable commit
  pins, preserve all workflow triggers, permissions, inputs, and prompts, and
  verify the complete preflight chain before the final-head Codex review.
- Grouped development-tooling maintenance (`@types/node` 26.4.0 → 26.4.1,
  ESLint 10.9.1 → 10.10.0, `globals` 17.11.0 → 17.12.0, and html-validate
  11.11.0 → 11.14.0): requires a frozen lockfile install, strict type checking,
  prototype linting, HTML validation, Action distribution verification, and
  the complete preflight chain without relaxing configuration.
- `eslint-plugin-unicorn` v73 → v74: preserve the existing flat-config rule set
  and verify prototype linting plus the complete preflight chain on ESLint
  10.10.0; resolve its lockfile update without reverting the grouped tooling
  versions already merged through PR #44.
- `anthropics/claude-code-action` 1.0.217 → 1.0.224 and
  `google/osv-scanner-action/osv-scanner-action` 2.5.1 → 2.6.0: retain
  immutable commit pins, preserve the Claude workflow contract, and verify
  both the complete preflight chain and the fail-closed OSV scan before the
  final-head Codex review.
- `@types/node` 26.4.1 → 26.5.1 and html-validate 11.14.0 → 11.15.0:
  require a frozen lockfile install, strict type checking, prototype linting,
  HTML validation, Action distribution verification, and the complete
  preflight chain without relaxing configuration.
- `anthropics/claude-code-action` 1.0.224 → 1.0.231: keep the Claude agent and
  dormant Claude review workflows pinned to the same immutable release commit,
  preserve their triggers, permissions, inputs, and prompts, and verify the
  complete preflight chain before the final-head Codex review. The same
  maintenance branch raises the existing `undici` override from 6.28.0 to
  6.28.1 and rebuilds the Action distribution to remediate
  `GHSA-3wwx-pv8p-q78v` without suppressing the OSV gate.
- `@types/node` 26.5.1 → 26.6.2 and html-validate 11.15.0 → 11.16.0: require a
  frozen lockfile install, strict type checking, prototype linting, HTML
  validation, and the complete preflight chain. ESLint 10.11.0 is deferred: it
  crashes with `eslint-plugin-html` 8.2.0, while upstream's 8.2.1 fix for issue
  #342 is still below the repository's seven-day `minimumReleaseAge` threshold.
- `anthropics/claude-code-action` 1.0.231 → 1.0.236: keep the Claude agent and
  dormant Claude review workflows pinned to the same immutable release commit,
  preserve their triggers, permissions, inputs, and prompts, and verify the
  complete preflight chain before the final-head Codex review. The same
  maintenance branch raises transitive `source-map-js` from 1.2.1 to 1.2.2 to
  remediate `GHSA-68fv-2mgg-jv7q` without suppressing the OSV gate. The global
  seven-day release cooldown remains intact; only `source-map-js@1.2.2` is
  exempted so the security fix can install immediately.
- ESLint 10.10.0 → 10.11.0, html-validate 11.16.0 → 11.16.1, and Prettier
  3.9.6 → 3.9.9: require a frozen lockfile install and the complete preflight
  chain without relaxing validation. The lockfile must pair ESLint 10.11.0
  with `eslint-plugin-html` 8.2.1, the now-eligible upstream fix for the
  processor incompatibility recorded in the preceding maintenance update, and
  retain the `source-map-js` advisory remediation already present on main.
- `eslint-plugin-unicorn` v74 → v76: preserve the existing flat-config rule set,
  run against ESLint 10.11.0, retain the patched `source-map-js` 1.2.2
  resolution, and verify prototype linting plus the complete preflight chain.
  New v75 rules and v76 option defaults are not enabled as part of dependency
  maintenance.
- `anthropics/claude-code-action` 1.0.236 → 1.0.242: keep the Claude agent
  and dormant Claude review workflows pinned to the same immutable release
  commit, preserve their triggers, permissions, inputs, secrets, and prompts,
  and verify the complete preflight chain before the final-head Codex review.
- `anthropics/claude-code-action` 1.0.242 → 1.0.248 and
  `google/osv-scanner-action/osv-scanner-action` 2.6.0 → 2.7.0: retain
  immutable commit pins, preserve workflow triggers, permissions, inputs,
  secrets, and prompts, and verify both the complete preflight chain and the
  fail-closed OSV scan before the final-head Codex review.
- Grouped development-tooling maintenance (`@types/node` 26.6.2 → 26.6.5,
  ESLint 10.11.0 → 10.12.0, `globals` 17.12.0 → 17.13.0, html-validate
  11.16.1 → 11.16.2, and Prettier 3.9.9 → 3.9.10): requires a frozen
  lockfile install, strict type checking, prototype linting, HTML validation,
  Action distribution verification, and the complete preflight chain without
  relaxing configuration.
- `eslint-plugin-unicorn` v76 → v77: preserve the existing flat-config rule
  set, resolve its peer snapshot against ESLint 10.12.0, accept only the
  corresponding transitive lockfile updates, and verify prototype linting plus
  the complete preflight chain without relaxing configuration.
- `anthropics/claude-code-action` 1.0.248 → 1.0.254: keep the Claude agent and
  dormant Claude review workflows pinned to the same immutable release commit,
  preserve their triggers, permissions, inputs, secrets, and prompts, and
  verify the complete preflight chain before final-head Codex review. The same
  maintenance branch raises the existing transitive floors to `fast-uri` 3.1.9
  and `undici` 6.29.1 to clear their OSV advisories without suppressing or
  weakening the fail-closed scan.
- ESLint 10.12.0 → 10.13.0 and html-validate 11.16.2 → 11.17.0: retain the
  existing lint and HTML-validation configuration, preserve the patched
  `fast-uri` 3.1.9 and `undici` 6.29.1 resolutions from the current base, and
  verify prototype linting, HTML validation, the Action distribution, and the
  complete preflight chain without relaxing validation.
- `anthropics/claude-code-action` 1.0.254 → 1.0.263: keep the Claude agent and
  dormant Claude review workflows pinned to the same immutable release commit,
  preserve their triggers, permissions, inputs, secrets, and prompts, and
  verify the complete preflight chain before final-head Codex review. The same
  maintenance branch raises transitive `minimatch` to 11.0.1 to remediate
  `GHSA-g3hv-75wg-m249` without weakening the fail-closed OSV scan; the global
  seven-day release cooldown remains intact, with only the fixed version
  exempted for immediate installation.
- `eslint-plugin-unicorn` v77 → v78: preserve the existing flat-config rule set
  on ESLint 10.13.0, retain the patched `minimatch` 11.0.1 resolution, accept
  the plugin's optional TypeScript 7 peer snapshot and corresponding transitive
  parser dependencies, and verify prototype linting plus the complete preflight
  chain without relaxing configuration. New v78 rules are not enabled as part
  of dependency maintenance.
- `anthropics/claude-code-action` 1.0.263 → 1.0.266: keep the Claude agent and
  dormant Claude review workflows pinned to the same immutable release commit,
  preserve their triggers, permissions, inputs, secrets, and prompts, and
  verify the complete preflight chain before final-head Codex review.
- Grouped development-tooling maintenance (`@types/node` 26.6.5 → 26.6.6,
  ESLint 10.13.0 → 10.14.0, `globals` 17.13.0 → 17.14.0, and html-validate
  11.17.0 → 11.18.0): preserve the existing flat-config and validation policy,
  retain the patched `fast-uri` 3.1.9 and `undici` 6.29.1 resolutions, accept
  the lockfile's `minimatch` 11.0.3 update, and verify a frozen install plus the
  complete preflight chain before final-head Codex review.
- `eslint-plugin-unicorn` v78 → v79: preserve the existing flat ESM config and
  explicit `unicorn/no-array-callback-reference` rule on ESLint 10.14.0, retain
  the current security-fixed resolutions, and verify prototype linting plus the
  complete preflight chain. Do not enable `unicorn/no-top-level-side-effects`
  or otherwise adopt its v79 behavior change during dependency maintenance.
- `pnpm/action-setup` 6.1.0 → 6.1.1 and
  `anthropics/claude-code-action` 1.0.266 → 1.0.269: retain immutable commit
  pins, preserve workflow triggers, permissions, inputs, secrets, and prompts,
  and verify the complete preflight chain before final-head Codex review.
- html-validate 11.18.0 → 11.21.0: preserve the existing validation rules and
  presets, accept the package's `semver` 7.8.6 lockfile deduplication, and
  verify HTML validation plus the complete preflight chain without relaxing
  configuration.
- `anthropics/claude-code-action` 1.0.269 → 1.0.276 and
  `google/osv-scanner-action/osv-scanner-action` 2.7.0 → 2.7.1: retain
  immutable commit pins and preserve workflow triggers, permissions, inputs,
  secrets, and prompts. Because Claude Code Action 1.0.273 changes the default
  session mode, set `--permission-mode acceptEdits` explicitly in both
  comment-driven Claude workflows so their existing `--allowedTools` lists
  remain strict; verify the complete preflight chain and fail-closed OSV scan
  before final-head Codex review.
- Grouped development-tooling maintenance (ESLint 10.14.0 → 10.15.0,
  html-validate 11.21.0 → 11.21.1, and Prettier 3.9.10 → 3.10.1):
  preserve the existing flat ESLint config, HTML-validation policy, and
  formatting configuration; accept the packages' corresponding transitive
  lockfile updates, including `minimatch` 11.0.8; and verify a frozen install,
  prototype linting, HTML validation, formatting, Action distribution, and the
  complete preflight chain without relaxing configuration.
- `anthropics/claude-code-action` 1.0.276 → 1.0.286: keep the Claude agent
  and dormant Claude review workflows pinned to the same immutable release
  commit; retain their explicit `--permission-mode acceptEdits` compatibility
  flags and strict tool allow lists; accept v1.0.277's use of base-branch
  instructions as a pull-request security boundary; do not opt into fork
  execution; and verify the complete preflight chain before final-head Codex
  review. The same maintenance branch raises transitive `cross-spawn` from
  7.0.6 to the first patched release, 7.1.0, to remediate critical advisory
  `GHSA-ghv9-86vm-4v8m` without suppressing the fail-closed OSV scan. The
  global seven-day release cooldown remains intact; only
  `cross-spawn@7.1.0` is exempted for immediate installation.
- `eslint-plugin-unicorn` v79 → v80: preserve the explicit
  `unicorn/no-array-callback-reference` rule on ESLint 10.15.0, retain the
  current security-fixed resolutions including `cross-spawn` 7.1.0, and
  verify prototype linting plus the complete preflight chain. Do not enable
  the three new v80 rules or opt into `unicorn/no-async-promise-finally` after
  its removal from the recommended and unopinionated presets.
- `anthropics/claude-code-action` 1.0.286 → 1.0.290: keep the Claude agent
  and dormant Claude review workflows pinned to the same immutable release
  commit; retain their explicit `--permission-mode acceptEdits` compatibility
  flags, strict tool allow lists, and fork opt-in disabled. Accept upstream's
  cancellation cleanup, default fork refusal, plain-text logging, buffered
  comment handling, and `GITHUB_OUTPUT` restoration without changing local
  workflow policy. Raise transitive `cross-spawn` to 7.1.1 and resolve
  `minimatch` to 11.0.10 to remediate `GHSA-w3gc-668g-rf8f` and
  `GHSA-3924-r96c-gp9w`; both fixed releases have cleared the seven-day
  release-age floor, so no new cooldown exception or OSV suppression is used.
- Grouped development-tooling maintenance (`@types/node` 26.6.6 → 26.6.11,
  ESLint 10.15.0 → 10.16.0, and html-validate 11.21.1 → 11.24.0): preserve the
  existing flat ESLint config, explicit Unicorn rule, TypeScript and
  HTML-validation policy, and formatting configuration; retain the patched
  `cross-spawn` 7.1.1 and `minimatch` 11.0.10 resolutions from the current
  base; and verify a frozen install plus the complete preflight chain without
  relaxing validation.
- Grouped development-tooling maintenance (html-validate 11.24.0 → 11.25.0
  and Prettier 3.10.1 → 3.10.2): preserve the existing ESLint,
  HTML-validation, and formatting configuration; accept the lockfile-only
  `globals` 17.14.0 → 17.15.0 update; retain all current security-fixed
  resolutions; and verify a frozen install plus the complete preflight chain
  without relaxing validation.
- `anthropics/claude-code-action` 1.0.290 → 1.0.296: keep the Claude agent
  and dormant Claude review workflows pinned to the same immutable release
  commit; retain their explicit `--permission-mode acceptEdits` compatibility
  flags, strict tool allow lists, and fork opt-in disabled. Accept upstream's
  Claude Code and Agent SDK patch updates, advisory dependency maintenance,
  base-branch `.gitattributes` restoration hardening, and Mix home directory
  file-tool restrictions without changing local workflow policy; verify the
  complete preflight chain before final-head Codex review.
- `anthropics/claude-code-action` 1.0.296 → 1.0.298: keep the Claude agent
  and dormant Claude review workflows pinned to the same immutable release
  commit; retain their explicit `--permission-mode acceptEdits` compatibility
  flags, strict tool allow lists, and fork opt-in disabled. Accept upstream's
  approvals policy, safer base-branch configuration restore, stricter `gh`
  flag validation, rendered GitHub text handling, and bundled Claude Code
  patch update without changing local workflow policy; verify the complete
  preflight chain before final-head Codex review.
- Grouped development-tooling maintenance (`@types/node` 26.6.11 → 26.6.12,
  `@vercel/ncc` 0.45.0 → 0.45.1, ESLint 10.16.0 → 10.17.0, html-validate
  11.25.0 → 11.29.0, and Prettier 3.10.2 → 3.10.3): preserve the existing
  type, flat ESLint, HTML-validation, and formatting policy; rebuild and
  verify the checked-in Action distribution with NCC 0.45.1; retain the
  repository's security-fixed resolutions; and verify a frozen install plus
  the complete preflight chain without relaxing validation.
- `google/osv-scanner-action/osv-scanner-action` v2.7.1 → v2.8.0: preserve the
  immutable pin and fail-closed scan. Address the six `domutils` advisories
  from the initial scan by scoping `htmlparser2` 11.0.0 to
  `eslint-plugin-html` 8.2.1, which resolves `domutils` 4.1.2 and compatible
  DOM dependencies. Verify the frozen install, prototype lint, and required
  GitHub checks. Reassess the temporary parser override at the next
  `eslint-plugin-html` upgrade.
- `eslint-plugin-unicorn` 80.0.0 → 81.0.2: keep the explicit flat-config rules
  and verify that prototype lint accepts inline callback wrappers and reports
  direct array callback references under `unicorn/no-array-callback-reference`.
  Verify the frozen install and full preflight chain with ESLint 10.17.0.
- globals 17.15.0 → 17.15.1, html-validate 11.29.0 → 11.30.0, and TypeScript
  7.0.2 → 7.1.2: verify the frozen install, prototype lint, HTML validation,
  type checking, and an exact match between the rebuilt Action and the tracked
  bundle. Keep the patched DOM dependency chain in the lockfile.
