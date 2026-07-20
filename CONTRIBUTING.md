# Contributing to Stratus

Thank you for helping make Stratus calmer, clearer, and more reliable. Bug reports, compatibility findings, accessibility improvements, and focused pull requests are welcome.

## Before opening an issue

Please check the following first:

1. Update Obsidian to a version supported by `minAppVersion` in `manifest.json`.
2. Update Stratus to the latest release.
3. Temporarily disable CSS snippets and community plugins.
4. Reproduce the issue in a fresh vault when practical.
5. Check existing issues for the same behavior.

Include the Obsidian version, Stratus version, operating system, affected view (Reading view, Live Preview, or Source mode), reproduction steps, and screenshots when visual context matters. Never attach private vault content; use a small synthetic note instead.

## Local development

1. Fork the repository and clone your fork.
2. Create a test vault or use a vault that contains no sensitive content.
3. Create `.obsidian/themes/Stratus/` inside that vault.
4. Copy or symlink this repository's `theme.css` and `manifest.json` into that folder.
5. Select Stratus under **Settings → Appearance → Themes**.
6. Open `tests/Theme showcase.md` and compare Reading view, Live Preview, and Source mode.

After changing CSS, reload Obsidian or switch briefly to another theme and back. Use the developer tools to inspect Obsidian's current variables and DOM only when a variable cannot express the design.

Run the zero-dependency repository checks before submitting a change:

```sh
npm test
```

## CSS principles

- Prefer Obsidian CSS variables over element-specific selectors.
- Put shared typography and sizing variables under `body`; put mode-specific colors under `.theme-dark` and `.theme-light`.
- Keep selectors short and low-specificity.
- Avoid `!important`; it prevents users from overriding Stratus with snippets.
- Do not load fonts, images, stylesheets, or any other assets from the network.
- Preserve Obsidian's native layout, semantics, and keyboard behavior.
- Make targeted selectors degrade gracefully when Obsidian changes its DOM.
- Avoid expensive selectors such as `:has()` unless there is no viable alternative.
- Respect `prefers-reduced-motion` for nonessential transitions and animation.
- Keep third-party plugin styling out of core CSS unless support is intentional and tested.
- Style Settings metadata belongs in the `/* @settings */` block near the top of `theme.css`; keep the panel small and optional.

## Visual QA checklist

Test with the showcase fixture and a representative real-world note. Check every changed surface in both its normal and interactive states.

### Editor and Markdown

- [ ] Reading view, Live Preview, and Source mode are visually consistent
- [ ] Headings 1–6 remain distinct at narrow and wide widths
- [ ] Bold, italic, highlight, strikethrough, links, tags, and inline code are legible
- [ ] Ordered, unordered, nested, and task lists align correctly
- [ ] Blockquotes and folded/unfolded callouts retain their meaning
- [ ] Tables scroll rather than clipping content in narrow panes
- [ ] Code blocks, line wrapping, selection, and syntax colors remain readable
- [ ] Properties render in both document and sidebar contexts
- [ ] Images, note embeds, and broken embeds have clear boundaries
- [ ] Math, footnotes, Mermaid, HTML details, and long unbroken text do not overflow

### Application surfaces

- [ ] Tabs, title bars, ribbons, sidebars, and status bar remain usable
- [ ] File explorer, search, bookmarks, backlinks, outgoing links, outline, and tags are coherent
- [ ] Settings, modals, command palette, context menus, suggestions, and notices are readable
- [ ] Buttons, text inputs, dropdowns, toggles, sliders, and disabled states are distinguishable
- [ ] Tooltips and hover previews have adequate contrast and do not blend into the page
- [ ] Graph, Canvas, and Bases preserve their core interactions and labels

### Layout, input, and accessibility

- [ ] Desktop behavior is checked on macOS, Windows, and Linux when available
- [ ] Mobile behavior is checked on iOS and Android when available
- [ ] Narrow panes, split panes, pop-out windows, and 200% zoom remain usable
- [ ] Mouse hover, keyboard focus, active, selected, and disabled states are distinct
- [ ] Focus rings are visible throughout keyboard-only navigation
- [ ] Text and meaningful UI colors meet reasonable contrast targets
- [ ] Reduced-motion mode removes nonessential motion
- [ ] No requests are made for remote theme assets
- [ ] The developer console has no theme-related errors

## Pull requests

Keep pull requests focused. Explain the visual or maintenance problem, the chosen approach, the surfaces tested, and any remaining tradeoffs. Include before-and-after screenshots for visible changes when possible.

By contributing, you agree that your contribution is licensed under the repository's GNU General Public License version 3 and that you have the right to submit it. Do not copy CSS or assets from another project unless its license is compatible and the required attribution is included.

## Release checklist for maintainers

Obsidian's Community Themes flow reads the manifest from the repository's default branch and downloads release assets from the GitHub release whose tag exactly matches the manifest version.

1. Complete the visual QA checklist above.
2. Update `version` in `manifest.json` using `x.y.z` Semantic Versioning.
3. Update `CHANGELOG.md` and the version metadata in `theme.css`.
4. Run `npm test` and confirm the validation workflow passes.
5. Commit the release changes to the default branch.
6. Create and push a tag that exactly matches the manifest, for example `1.0.1`—do not prefix it with `v`.
7. Let the release workflow create the GitHub release and attach `manifest.json` and `theme.css`.
8. Verify both release assets can be downloaded and match the tagged source.

For the first Community Themes submission, also add a store screenshot (recommended size: 512 × 288 pixels), link the GitHub account at [community.obsidian.md](https://community.obsidian.md/), choose **Themes → New theme**, submit the repository URL, and address the automated review feedback. Do not use the legacy pull-request submission flow.
