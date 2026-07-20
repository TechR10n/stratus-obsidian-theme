# Changelog

All notable changes to Stratus are documented in this file. The project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned

- Broader device and third-party plugin compatibility based on community reports

## [1.2.0] - 2026-07-20

### Added

- Reading width presets in Style Settings: Comfortable, Wide, Full
- Quieter properties by default, with optional emphasize / hide toggles
- Stronger Search, Backlinks, Outgoing Links, and Outline pane contrast
- Image cssclasses `img-small` and `img-center`
- Callout cssclasses `callout-muted` and `callout-borderless`
- Style Settings toggles to hide properties (Reading view) or the inline title
- Progressive Dataview table/list and Tasks marker polish (optional plugins only)
- Denser Canvas node chrome and Bases table/toolbar spacing

### Notes

- Community-plugin styles are progressive and never required for theme review or daily use
- Focus-mode hide toggles remain opt-in (default off)

## [1.1.0] - 2026-07-20

### Added

- Wider default readable line width (`1000px`) with per-note `wide` and `max` cssclasses
- Optional Style Settings panel for line width, text size, density, accent, active line, and focus chrome
- Note cssclasses: `cards`, `table-100`, and `img-grid`
- Active editor line highlight (can be disabled in Style Settings) and colored task status markers (`/`, `-`, `>`, `!`, `x`)
- Folder tree guides, docs-like `kbd` styling, and print/PDF-friendly export styles
- Orange accent option inspired by [Cloudflare Docs](https://developers.cloudflare.com/) (blue accent retained as a Style Settings choice)

### Changed

- Default interactive accent shifted to Cloudflare orange; sky blue kept for links and informational surfaces
- Slightly larger default editor text (`15px`) and stronger inline titles
- Code blocks use flatter, documentation-style borders instead of soft drop shadows

## [1.0.1] - 2026-07-20

### Changed

- Adopted the GPL-3.0-only software license to keep distributed modifications open
- Moved Kumo's upstream MIT notice into a dedicated third-party notices file
- Replaced directly styled text-decoration features with Obsidian's supported link and checklist variables
- Refreshed the store screenshot to present the dark and light appearances together

## [1.0.0] - 2026-07-20

### Added

- Initial dark-first, content-first appearance inspired by Kumo
- Carefully matched light appearance for system-theme switching
- Reading view, Live Preview, and Source mode styling
- Typography, links, lists, tasks, tables, blockquotes, callouts, properties, tags, embeds, and code styling
- Cohesive tabs, sidebars, navigation, search, settings, menus, dialogs, forms, tooltips, and status bar
- Progressive styling for Graph, Canvas, and Bases
- Keyboard focus and reduced-motion considerations
- Manual installation, contribution, testing, and release documentation
- Automated repository validation and tagged GitHub release workflow
