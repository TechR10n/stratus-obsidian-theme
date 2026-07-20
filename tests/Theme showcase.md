---
aliases:
  - Stratus visual test
  - Theme fixture
tags:
  - theme-test
  - stratus/showcase
cssclasses:
  - stratus-showcase
  - wide
status: in-progress
published: false
rating: 4.5
created: 2026-07-20
review-at: 2026-07-20T14:30:00
project: "[[Stratus]]"
contributors:
  - Ada Lovelace
  - Grace Hopper
nested:
  owner: Design systems
  priority: high
---

# Stratus theme showcase

> [!abstract]
> A synthetic note for checking Stratus in Reading view, Live Preview, and Source mode. Nothing here is private or authoritative.

Use this file at narrow and wide widths, with readable line length on and off. Check hover, selection, keyboard focus, editing punctuation, folded content, and horizontal overflow.

This fixture uses the `wide` cssclass. Also try `max`, `cards`, `table-100`, `img-grid`, `img-small`, `img-center`, `callout-muted`, and `callout-borderless` on copies of the note.

## Typography

### Heading level three

#### Heading level four

##### Heading level five

###### Heading level six

This is a normal paragraph with enough text to wrap across several lines in a narrow pane. Good typography should remain calm when a sentence contains punctuation—em dashes, “curly quotes,” parentheses (like these), a semicolon; and a colon: all at once.

This line tests **bold text**, *italic text*, ***bold italic text***, ==highlighted text==, ~~strikethrough~~, `inline code`, <u>underlined HTML</u>, H~2~O, and x^2^. It also includes <kbd>Cmd</kbd> + <kbd>P</kbd> and an <abbr title="abbreviation">abbr.</abbr>

Escaped Markdown should show literal characters: \*asterisks\*, \# hash, \[brackets\], and \`backticks\`. Typography samples: 0123456789, £€¥¢, → ← ↔, ©®™, …, æ, ø, å, é, Ω, 中文, 日本語, العربية.

<small>Small supporting text should remain readable and not disappear into the background.</small>

## Links, tags, and references

- [External link](https://example.com) and <https://example.com/autolink>
- [[A note that may not exist]]
- [[A note that may not exist|Internal link with alias]]
- [[A note that may not exist#Heading|Heading link]]
- #theme-test and #nested/tag
- A block reference target follows. ^showcase-block
- A footnote reference appears here.[^short] This one has a longer label.[^long-note]

[^short]: A concise footnote with `code` and a [link](https://example.com).
[^long-note]: A longer footnote.

    Its second paragraph checks indentation, spacing, and the return link.

## Lists and tasks

- Unordered item
- Item with a wrapped second line that should align with the text rather than the bullet when the pane becomes narrow enough to force wrapping.
  - Nested item
    - Third-level item
- Final item

1. Ordered item
2. Another ordered item
   1. Nested ordered item
   2. Second nested item
3. Final ordered item

- [ ] Open task
- [x] Completed task
- [-] Cancelled task
- [>] Forwarded task
- [/] In-progress task
- [!] Important task
  - [ ] Nested open task with a long label that wraps onto another line in a narrow pane

Term
: A definition-style line using Markdown syntax supported by some renderers; Source mode should still remain legible.

## Blockquotes and callouts

> A blockquote should be visually clear without overwhelming the prose.
>
> > A nested blockquote checks indentation and border contrast.

> [!note]
> A standard note callout with a title, icon, body text, and an [inline link](https://example.com).

> [!info] Custom information title
> Callout titles should remain distinct from their content.

> [!tip]+ Expanded foldable callout
> This callout starts expanded.
>
> - It contains a list.
> - It contains `inline code`.

> [!warning]- Folded warning
> This hidden content tests the collapsed state and fold indicator.

> [!success] Success
> Positive state colors should remain legible, not fluorescent.

> [!question] Question
> Does every semantic accent retain sufficient contrast?

> [!failure] Failure
> Failure, danger, and bug states should be distinguishable.

> [!danger] Danger
> This is a high-priority state.

> [!bug] Bug
> Icons and titles should align consistently.

> [!example] Example
> Multiple callouts in sequence reveal vertical rhythm.

> [!quote] Quotation
> “Simplicity is the soul of efficiency.” — Austin Freeman

## Tables

| Alignment | Sample | Numeric | State |
| :--- | :---: | ---: | --- |
| Left | Center | 1,024 | **Active** |
| A wrapping cell with substantially more content | `code` | 0.125 | ==Review== |
| [Link](https://example.com) | ~~Old~~ | −42 | #theme-test |

| Very wide column A | Very wide column B | Very wide column C | Very wide column D | Very wide column E |
| --- | --- | --- | --- | --- |
| Wide tables should scroll in narrow panes | Alpha | Bravo | Charlie | Delta |

## Code

Inline code should work inside prose: `const cloud = "stratus";`. A long token should not break the surrounding layout: `thisIsAnIntentionallyLongIdentifierForOverflowTestingWithoutNaturalBreakpoints`.

```typescript
type ThemeMode = "dark" | "light";

interface Palette {
  background: string;
  foreground: string;
  accent: string;
}

const stratus: Readonly<Palette> = {
  background: "#030303",
  foreground: "#f5f5f5",
  accent: "#51a2ff",
};

export function contrastLabel(score: number, mode: ThemeMode = "dark"): string {
  const passes = score >= 4.5;
  console.info({ mode, passes });
  return passes ? `Pass: ${score.toFixed(2)}` : `Review: ${score.toFixed(2)}`;
}
```

```css
.theme-dark {
  --background-primary: #030303;
  --text-normal: #f5f5f5;
}

.sample:hover,
.sample:focus-visible {
  color: var(--text-accent);
}
```

```json
{
  "name": "Stratus",
  "version": "1.0.1",
  "enabled": true,
  "values": [1, 2, null]
}
```

```text
A deliberately long preformatted line follows to test horizontal overflow: ──────────────────────────────────────────────────────────────────────────────────────────────────────────────── end
```

## Math and diagrams

Inline math keeps its baseline: $e^{i\pi}+1=0$.

$$
\operatorname{contrast}(L_1,L_2)=\frac{L_1+0.05}{L_2+0.05}, \qquad L_1 \ge L_2
$$

```mermaid
flowchart LR
    Source[Markdown source] --> Preview[Live Preview]
    Source --> Reading[Reading view]
    Preview --> QA{Visual parity?}
    Reading --> QA
    QA -->|Yes| Release[Release]
    QA -->|No| Refine[Refine CSS]
    Refine --> Preview
```

## Media and embeds

Local SVG with alt text and a constrained width:

![A local visual test card](assets/showcase-grid.svg)

Obsidian embeds below intentionally target missing files so the unavailable and broken-reference states can also be checked:

![[A note that may not exist]]

![[Missing image.png|480]]

![[Missing document.pdf#page=1]]

## HTML and disclosure

<details>
<summary>Expand native HTML details</summary>

The revealed region contains **Markdown-like text**, though exact parsing depends on the active mode. The summary needs a clear hover and focus state.

</details>

<div class="stratus-fixture-box" role="note">
  Plain embedded HTML checks inherited foreground, background, spacing, and border behavior.
</div>

## Separators, comments, and edge cases

Content above the thematic break.

---

Content below the thematic break.

%% This Obsidian comment is visible while editing and hidden in Reading view. %%

An inline %%hidden comment%% separates visible words.

Long URL: https://example.com/a/very/long/path/without/convenient/visual/breaks/abcdefghijklmnopqrstuvwxyz0123456789

Long word: pneumonoultramicroscopicsilicovolcanoconiosisABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789

> [!todo] Final interaction pass
> Place the cursor throughout this section, select text, open link menus, tab through controls, and check both active and inactive panes.
