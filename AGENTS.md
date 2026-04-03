# AGENTS.md

## Cursor Cloud specific instructions

This is a **pure Markdown content repository** ("代码随想录" / leetcode-master). There is no application source code, no backend, no database.

### Repository structure

- `README.md` — Main table of contents / study guide ordering
- `problems/` — ~210 algorithm tutorial articles as `.md` files
- `pics/` — Images referenced by articles

### Development commands

| Task | Command |
|------|---------|
| Lint all Markdown | `npm run lint` |
| Auto-fix lint issues | `npm run lint:fix` |
| Preview site locally | `docsify serve . --port 3000` |

### Notes

- The lint config (`.markdownlint-cli2.jsonc`) disables rules that conflict with the Chinese documentation style: MD013 (line length), MD033 (inline HTML), MD041 (first-line heading), MD024 (duplicate headings), MD036 (emphasis as heading), MD045 (image alt text), MD010/MD009 (tabs/spaces).
- The existing content has ~4700 lint warnings; these are pre-existing and not regressions.
- `docsify serve` renders the repository as a documentation site using `index.html` at the root. It requires the CDN links in `index.html` to load — ensure network access is available.
- There are no automated tests in this repo. The only automated check is `npm run lint`.
