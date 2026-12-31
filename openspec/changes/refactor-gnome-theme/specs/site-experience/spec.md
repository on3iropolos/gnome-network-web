# Spec Delta

## Purpose

Defines the public experience of gnome.network as a consulting front page, resume, and blog, including its theme behavior and content routes.

## ADDED Requirements

### Requirement: Consulting homepage presents the offer
The home page SHALL show the site owner's role, a headline, a short value statement, a primary email call to action, three engagement summaries, recent writing, and a contact prompt.

#### Scenario: Visitor lands on the home page
- **WHEN** a visitor requests `/`
- **THEN** the page shows the role "Forward Architect", the three engagement cards (Cloud architecture, Agentic development, DevOps and platform), up to three recent posts, and the contact prompt.

#### Scenario: Visitor starts a conversation from the hero
- **WHEN** a visitor activates the "Start a conversation" link
- **THEN** it opens a `mailto` draft to the configured email address with an engagement inquiry subject.

### Requirement: Engagement pages describe each offer
The site SHALL provide an engagements index at `/engagements/` listing each engagement with its pixel icon, summary, good-fit line, and a link to a detail page whose content explains what the engagement looks like.

#### Scenario: Visitor browses engagements
- **WHEN** a visitor requests `/engagements/`
- **THEN** all three engagement pages are listed in configured order with icon, summary, and good-fit text.

#### Scenario: Visitor opens an engagement detail
- **WHEN** a visitor follows an engagement link
- **THEN** the detail page shows the engagement title, what it looks like, and the grounding experience.

### Requirement: Contact call to action is direct email
The site SHALL display the configured email address as a link to start an inquiry, with a short prompt telling visitors what to include (goal, timeline, and what they have tried).

#### Scenario: Visitor finds contact details
- **WHEN** a visitor views the home page, engagements index, or footer
- **THEN** the configured email address is visible as a `mailto` link and the contact prompt is shown alongside the main call to action.

### Requirement: Content pages remain available
The site SHALL render Resume at `/resume/` with the PDF download, Writing at `/posts/` and post URLs at `/posts/:year/:slug/`, and About at `/about/` with the existing personal interests content.

#### Scenario: Visitor opens existing pages
- **WHEN** a visitor requests `/resume/`, `/posts/`, `/posts/2026/hugo-decided/`, or `/about/`
- **THEN** each page returns successfully with its title, content, and prose styling.

### Requirement: Theme switching and accessible motion
The site SHALL support light, dark, and auto color themes with a visible toggle that persists the visitor's choice, and SHALL stop the pixel-art hero animation when reduced motion is requested.

#### Scenario: Visitor changes theme
- **WHEN** a visitor presses the theme toggle
- **THEN** the theme cycles through auto, light, and dark and the resolved theme is applied without a page flash.

#### Scenario: Visitor prefers reduced motion
- **WHEN** the browser reports `prefers-reduced-motion: reduce`
- **THEN** the gnome sprite animation and hover transforms do not animate.
