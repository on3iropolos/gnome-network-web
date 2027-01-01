# Design

## Visual Direction

The theme is a space gnome network interface: a fixed pixel-art space backdrop with a centered, readable content column, using the Tokyo Night palette for dark mode and Tokyo Night Day for light mode.

- **Backdrop:** A fixed nebula frame (`space-nebula.svg` / `space-nebula-day.svg`) wraps swirling teal, purple, magenta, and amber ribbons around a quiet center with dithered shading and stars. A bottom-aligned mission scene (`space-bottom.svg` / `space-bottom-day.svg`) anchors the viewport with a lunar mound, mission console and space gnome operator in the center, and network constellations of ringed planets, satellites, towers, glowing nodes, and cables on both sides. A feathered translucent column veil keeps long-form content readable without hard panels.
- **Layout:** Single centered content column (`44rem` max width). Headers are centered; prose and lists are left-aligned inside the column. No card grids, rails, borders, or boxed panels; sections flow openly with generous whitespace.
- **Typography:** All-OpenMono system: self-hosted OpenMono Kinky for body and UI, OpenMono Condensed for headings/buttons/brand, and Open Mono for code. Fonts are SIL Open Font License with metric-matched local fallbacks. Text uses natural sentence case and never uppercase transforms.
- **Palette:** Tokyo Night and Tokyo Night Day with blue, cyan, purple, pink, amber, and green accents; hard pixel edges and ordered dithering across all imagery.
- **Imagery:** Original 16-bit pixel art throughout: space nebula backdrop, bottom mission console/gnome/network scene, 32x32 detailed engagement sprites, space gnome mark/favicon/footer/404 sprites, and an animated under-construction banner (static under reduced motion).
- **Interaction:** Prose links use a Blood-inspired stamp background; contact switches between `email` and `agent` tabs with a copyable prompt; small movement on hover only, disabled under reduced motion.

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
