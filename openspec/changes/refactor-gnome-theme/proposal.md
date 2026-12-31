# Proposal

## Why

The site is mostly a terminal costume over `hugo-theme-tty`, with site layouts patching around the theme and a homepage that describes hobbies but never makes an offer. Refactor it into a clear consulting front page, resume, and blog with an editorial identity of its own.

## What Changes

- **BREAKING**: Replace the `themes/tty` submodule with a new `themes/gnome` submodule pointing at `github.com/on3iropolos/hugo-theme-gnome`.
- Add a field-manual design with man-page structure, monospace typography, warm ink palette, light/dark/auto themes, and original 16-bit pixel gnome sprites.
- Add a consulting homepage with a hero, three engagements (Cloud architecture, Agentic development, DevOps and platform), recent writing, and a direct-email call to action.
- Add a single Engagements page at `/engagements/` with all engagement content inline and anchored from the home page cards.
- Merge the existing About content into the Resume page, keep the Resume PDF download, and keep Writing at `/posts/` with cleaned post content.
- Remove site-level layout overrides and the terminal ASCII art file.
- Update `config.yaml`, `README.md`, and `AGENTS.md` for the new theme and site structure.
- Initialize OpenSpec in this repository and capture this change.

## Capabilities

### New Capabilities

- `site-experience`: The public site behavior — consulting homepage, engagement pages, contact call to action, content pages, theme switching, and accessible motion.

## Impact

- Repository: `gnome-network-web`
- Affected files: `config.yaml`, `content/`, `themes/`, `.gitmodules`, `README.md`, `AGENTS.md`
- New repository: `github.com/on3iropolos/hugo-theme-gnome`
- Hosting, CI workflow, Hugo Standard edition, and Docker setup remain unchanged.
- No existing URLs are removed: `/resume/`, `/posts/...`, `/resume.pdf`, and `/` continue to resolve. `/engagements/` is added. The navigation is reduced to engagements, resume, and writing.
