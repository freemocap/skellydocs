# SkellyDocs — Agent Guidance

Follow the containing workspace's `AGENTS.md` for Git policy, code comments policy, and continuity/skills.

## Ownership

`@freemocap/skellydocs` owns the shared Docusaurus theme package (`src/theme/`, `src/css/`) and scaffolding CLI (`src/bin/`, `templates/`). Consuming documentation sites own their content and thin configuration. `skellydocs-docs/` is the dogfood Docusaurus site (workspace member via `"@freemocap/skellydocs": "file:.."`).

## Critical rules

- **Strict browser / Node boundary:** `src/theme/` is bundled by Docusaurus/webpack for the browser—**never** import `node:path`, `node:fs`, `node:url`, or any Node.js built-in there. Node.js APIs belong exclusively in `src/bin/` (bundled separately by `tsup`).
- **Dual build outputs (`tsup.config.ts`):** Theme components build unbundled (`bundle: false`, peer-dependent on React and Docusaurus); the CLI builds bundled (`bundle: true`). CSS is exported directly from source (`src/css/` via `package.json` `exports`), not `dist/`.
- **Design tokens:** Use `--sk-*` CSS variables from `src/css/custom.css` instead of hardcoded colors/tokens.
- **Docs conventions:** Current template/dogfood docs use `.mdx` with `AiGeneratedBanner` from `@freemocap/skellydocs`. Edit `templates/` rather than hand-editing `skellydocs-docs/`.

## Commands

```bash
npm run build                  # build theme + CLI (required before starting docs site)
npm run dev                    # watch build
npm start -w skellydocs-docs   # start dogfood docs dev server
npm run typecheck
```

Inspect task bodies before running release scripts (`npm run release` bumps, tags, and pushes). See [README.md](README.md).
