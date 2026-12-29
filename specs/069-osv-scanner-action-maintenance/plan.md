# Plan for OSV Scanner Action maintenance

1. Confirm the official v2.8.0 tag matches Dependabot's action SHA and review
   the workflow diff and scan findings.
2. Give the HTML lint plugin a parser that supports the patched DOM packages
   together. Keep the override scoped to the affected plugin version so a
   future upstream plugin update can restore its own parser selection.
3. Regenerate the lockfile under the existing release-age policy. Check
   a frozen install, the lint success path, an inline lint violation, and
   the full preflight chain.
4. On GitHub, require the scan to pass, collect current-head Codex review,
   and recheck all merge gates after the two-minute hold.
