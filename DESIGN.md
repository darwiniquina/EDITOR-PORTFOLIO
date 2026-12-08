# Design: edits portfolio

Shares the color system of the main portfolio's "The Ledger Poster" (`C:\Personal\portfolio\DESIGN.md`): ledger green and snowy white, no violet. Tokens live in `src/styles/global.css` (`@theme`). Change them there and in the main site together.

## Colors

| Token | Dark | Light | Use |
|---|---|---|---|
| `bg` | `#08130f` | `#fdfdff` | Page ground |
| `fg` | `#fdfdff` | `#0b1713` | Text, heavy rules |
| `muted` | `#a9c4b8` | `#4a5f57` | Secondary text |
| `surface` | `#0f1f19` | `#eaf3ee` | Cards, dialog |
| `accent` | `#5fd3a6` | `#0b6b49` | Links, client names (text-sized, 4.5:1 or better) |
| `field` | `#0f7a55` | same | Hero tint, highlights, filter pill, primary buttons |
| `field-deep` | `#0a5a3f` | same | Hero base, button hover |
| `lip` | `#5fd3a6` | same | Selection handles |

## Rules

- The hero keeps the full-bleed reel under a green tint and fine grain (`.grain`). Only the hero tint, highlights and primary buttons use the big green.
- On the hero the action is snow with ink type and flips to ink on hover. Elsewhere it is a green fill.
- Controls use `rounded-lg` (0.5rem). Header links are plain text with a soft fill on hover, no outlines.
- Inter stays the type. JetBrains Mono only for small labels such as project numbers.
- No glow, gradient text, or neon green.

## Typography

- **Family:** Inter (self-hosted variable, 400 to 700) for everything. JetBrains Mono only for small labels such as project numbers and counts.
- **Hero headline:** `clamp(2rem, 6vw, 6rem)`, bold, line height 0.95, tracking tight, balanced, max 22ch.
- **Section headings:** bold, `text-3xl` up to `md:text-5xl`, sentence case, balanced.
- **Filter options:** bold, `text-xl` up to `md:text-3xl`, with a small mono count.
- **Body and meta:** 16px, line height 1.5, `muted` for secondary text, measure under 65ch.
- **Header:** bold, `text-sm` up to `md:text-lg`, sentence case.

## Components

- **Header:** sticky, 4rem tall, see-through over the hero and solid once the page moves. Monogram, name, then plain text links (Work, About, Contact, Resume) and the theme toggle. Links and toggle are `rounded-lg` with a `fg/10` fill on hover and a 2px accent focus outline. Hides on scroll down.
- **Hero:** full-bleed reel with a `field-deep` tint, bottom fade and grain. Centered headline with two `field` highlight blocks (the second carries the selection handles and cursor). One button below.
- **Primary button on the hero:** snow fill, ink type, `rounded-lg`; hover flips to ink fill with snow type.
- **Primary button elsewhere:** `field` fill, snow type, `rounded-lg`; hover goes to `field-deep`.
- **Filters:** large type options between two 2px `fg` rules. A `field` block with handles slides under the active option.
- **Work cards:** 9:16 cover with a muted looping preview, a play button on hover, number in mono, title, client in `accent`.
- **Contact footer:** 2px `fg` rules, a `field` highlight on "video", the primary button and ruled contact links.
- **Ruler scrollbar:** desktop only, ticks in `fg` (dark) or `field` (light), with a green thumb.
- **Video dialog:** native `dialog`, 9:16 player, details panel in `surface`.
