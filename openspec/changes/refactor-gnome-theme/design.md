# Design

## Visual Direction

The theme is an editorial technical field manual. It borrows structure from OpenSpec's man-page layout, typography and restraint from OpenCode, and warm ink texture from Blood.

- **Structure**: open editorial flow with generous whitespace and alternating section alignment instead of card grids, rails, borders, or boxed panels. The home page uses a full-bleed pixel-art landscape behind the hero and open engagement, writing, and contact sections; subpages use the same landscape as a full-bleed header with negative space for the title. Small pixel sprites sit beside headings, and the footer ends with a pixel horizon strip. Prose links use a Blood-inspired stamp background, and contact switches between `email` and `agent` tabs with a copyable prompt.
- **Typography**: an all-OpenMono system: self-hosted OpenMono Kinky for body copy and UI labels, OpenMono Condensed for headlines, buttons, and brand text, and Open Mono for code. Fonts are SIL Open Font License with metric-matched local fallbacks. Headings and controls use natural sentence case; all-caps is not used for hierarchy.
- **Palette**: Tokyo Night for dark mode and Tokyo Night Day for light mode, with blue and purple accents, plus green and amber highlights. Light, dark, and auto modes via CSS custom properties.
- **Texture**: subtle dithered grain overlay, dithered ground strip under the hero sprite, hard edges, and 3px offset hover shadows.
- **Pixel art**: high-fidelity 16-bit cyberpunk/nature imagery in the Tokyo Night palette. A 320x200 full-bleed background landscape leaves open sky and calm water negative space on the left while cliffs, waterfalls, pines, and foreground details frame the right and bottom; an animated 48x48 gnome sprite stands in the hero. 32x32 detailed engagement icons, a 128x16 footer horizon strip, footer mark, and 404 scene complete the set. Animation is a three-frame lantern flicker in a CSS `steps()` sprite sheet. An animated pixel-art under-construction GIF sits at the top of every page, with a static frame when reduced motion is requested.

## Theme Repository

Create `github.com/on3iropolos/hugo-theme-gnome` as a standalone theme repository with plain CSS, one small theme-toggle script, original SVG pixel sprites, and standard Hugo templates. The site consumes it as a git submodule at `themes/gnome` with an HTTPS URL so CI can fetch it.

Theme layouts read site content and params rather than hardcoding personal copy: menu links, email, social links, role, and engagement icons all come from site configuration or content front matter.

## Information Architecture

- `/` — hero with gnome figure, three engagement cards linking to anchors, recent writing, and contact prompt.
- `/engagements/` — one page with all three engagement sections inline (anchored as `#cloud-architecture`, `#agentic-development`, `#devops-platform`) and the contact prompt.
- `/resume/` — existing resume content, PDF download, and the personal interests section merged from the former home page content.
- `/posts/` — paginated writing list; posts remain at `/posts/:year/:slug/`.
- Navigation has three items: engagements, resume, and writing. Engagement child content files are headless page sources (`build.render: never`) so no extra HTML pages are generated.

## Content Rules

- No invented clients, outcomes, or pricing.
- Proof points come from existing resume experience, kept generic enough not to identify an employer.
- Email is the resume address already published on the site.

## Validation and Risks

- Build with Hugo Standard 0.160.1, matching CI, and verify generated HTML for home, engagements, resume, writing, about, and 404.
- Check theme toggle behavior, active navigation, responsive layout, and reduced-motion handling in CSS/JS.
- Main risk is pixel-art crispness at fractional scales; avoided by integer sprite scaling and `image-rendering: pixelated`.
- Existing URLs are preserved; the only breaking change is replacing the theme submodule.
