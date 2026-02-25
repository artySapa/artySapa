# Agents

## Repository Overview

This is a **GitHub Profile README** repository (`artySapa/artySapa`). It contains a single `README.md` that renders as the owner's GitHub profile page. There is no application code, backend, or build system.

## Cursor Cloud specific instructions

### Dev tools

- **Lint**: `npm run lint` (uses `markdownlint-cli2` to check all `*.md` files)
- **Preview**: `grip README.md 0.0.0.0:6419` renders a GitHub-styled preview at `http://localhost:6419/` (requires `pip install grip`; grip is added to PATH via `~/.local/bin`)
- **Export**: `grip README.md --export README.html` creates a static HTML preview

### Gotchas

- `grip` installs to `~/.local/bin` which may not be on PATH by default. The update script handles this, but if running manually: `export PATH="$HOME/.local/bin:$PATH"`.
- `markdownlint-cli2` reports 3 pre-existing lint errors in `README.md` (no first-line heading, bare URL, long line). These are cosmetic and intentional for the profile format.
- `node_modules/` and `README.html` are in `.gitignore` — do not commit them.
