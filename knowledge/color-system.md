# Official CROGEN Color System

## Approved palette
| Role | Name | HEX | Typical use |
|---|---|---|---|
| Main background | Soft Lavender | `#F1ECFE` | Default canvas and background |
| Secondary background | Light Purple | `#EBE1FF` | Secondary panels, section bands, diagram groupings |
| Primary accent | Electric Purple | `#7B3AED` | Keywords, active steps, key metrics, links, primary emphasis |
| Secondary accent | Muted Lavender | `#9F89C9` | Dividers, secondary strokes, diagram lines, supporting shapes |
| Cards | Off-White | `#FDFAFF` | Card and callout surfaces |
| Headings and primary text | Deep Navy | `#18152D` | Headlines, body copy, labels, primary chart text |
| Secondary text | Soft Gray | `#858092` | Large (24 px+) non-essential secondary text only; fails AA at normal sizes |

## Approved gradient
Use a subtle purple gradient only as decorative depth on shapes, highlights, or accents:
- Start: `#7B3AED`
- End: `#A855F7`

`#A855F7` is a gradient stop, not a general solid fill. Keep gradients limited and subtle, and never place text directly on a gradient.

## Application rules
- Soft Lavender is the default canvas and background.
- Light Purple is for secondary panels, section bands, or diagram groupings.
- Off-White is the default card surface.
- Deep Navy is the default headline and body text color.
- Electric Purple highlights key words, active steps, key metrics, links, and primary emphasis. Avoid using it for long paragraphs.
- Muted Lavender is for secondary strokes, dividers, less prominent diagram elements, and supporting accents. Never use it for text.
- Soft Gray does not meet WCAG AA for normal text on the light surfaces in this palette. Use Deep Navy for readable secondary copy, labels, and source notes; reserve Soft Gray for large (24 px+) non-essential text.
- Use soft natural shadows and minimal lavender borders.
- Avoid dark backgrounds, neon overload, arbitrary extra colors, and excessive saturated purple.
- Use color together with labels, symbols, shape, or position so meaning never depends on color alone.

## Contrast reference
Ratios use the WCAG 2.x relative-luminance formula. WCAG AA requires 4.5:1 for normal text and 3:1 for large text (24 px regular or about 19 px bold). Recheck contrast whenever colors are tinted, faded, or placed over an image or gradient.

| Foreground on background | Contrast ratio | Guidance |
|---|---|---|
| Deep Navy on Soft Lavender | 15.35:1 | Passes AAA. Default for headlines and body. |
| Deep Navy on Off-White | 17.14:1 | Passes AAA. Default on cards. |
| Deep Navy on Light Purple | 14.14:1 | Passes AAA. |
| Electric Purple on Soft Lavender | 4.95:1 | Passes AA for normal text. Use for emphasis, not long paragraphs. |
| Electric Purple on Off-White | 5.53:1 | Passes AA for normal text. |
| Off-White on Electric Purple | 5.53:1 | Passes AA for normal text. Use for labels on solid purple buttons or badges. |
| Soft Gray on Soft Lavender | 3.30:1 | Large (24 px+) non-essential text only; fails AA for normal text. |
| Soft Gray on Off-White | 3.69:1 | Large (24 px+) non-essential text only; fails AA for normal text. |
| Soft Gray on Light Purple | 3.04:1 | Large (24 px+) non-essential text only; fails AA for normal text. |
| Muted Lavender on Soft Lavender | 2.63:1 | Decorative shapes and strokes only; never text. |
| Muted Lavender on Off-White | 2.94:1 | Decorative shapes and strokes only; never text. |
| Deep Navy on Electric Purple | 3.10:1 | Fails AA for normal text; do not use this pairing for text. |
| Off-White on gradient end `#A855F7` | 3.82:1 | Fails AA for normal text; keep text on solid surfaces instead. |

For charts, use clear labels and a legend, and distinguish series with line style, marker, or position as well as color.
