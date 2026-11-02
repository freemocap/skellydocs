# SkellyDocs agent guidance

SkellyDocs owns the shared Docusaurus theme, preset and scaffolding CLI. Consuming
sites own their content and thin configuration; keep reusable presentation here.
Browser theme code and the Node CLI are separate build targets.

At milestones, checkpoint the objective, decisions and rationale, exact checkout,
affected consumer/bundle, existing interfaces, validation evidence and next
action with targeted reading paths. After compaction or handoff, read the
checkpoint, [CLAUDE.md](CLAUDE.md) and relevant parts of [README.md](README.md),
then inspect the current implementation/diff and [package.json](package.json).
For browser-theme changes read `src/theme/`; for scaffolding read `src/bin/` and
`templates/`. Preserve the browser/Node boundary and existing `--sk-*` tokens.

Search shared components before duplicating them in a consuming site. Continue
authorized work once purpose, ownership and validation are clear; ask only for
consequential intent unresolved by inspection. Follow workspace policy when
present, preserve user edits and follow the workspace Git authorization and repository-scope policy. Inspect task
bodies: release commands and setup examples do not authorize publishing, Git
mutations or dependency changes. Verify generated outputs are ignored or external.
