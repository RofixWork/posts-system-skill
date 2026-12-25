# Reusable Generation Prompt Template

Create an original LinkedIn [single-image post / infographic / carousel slide] at [1080 × 1080 / 1080 × 1350]. Replace every bracket; mark unknown facts as `[PLACEHOLDER: ...]` rather than inventing them.

## Communication
- Brand mode: [CROGEN (default) / Brand-neutral / Other brand: name]
- Audience: [audience]
- Topic: [topic]
- Core message: [one sentence]
- Exact headline: [headline]
- Supporting copy: [copy]
- Required facts, data, and source: [provided facts only]
- CTA: [optional]

## Art direction
- Deliverable: [design specification / image-generation prompt / finished visual]
- Dominant category: [one of the eight documented categories]
- Reason for selection: [content-to-style rationale]
- Layout: [one documented layout pattern]
- Reading order: [describe the path from first to last element]
- Grid and margins: [specify; 64 px minimum safe margin on a 1080 px canvas]
- Density: [low / medium / high, with rationale]
- Focal point: [the one element the eye should hit first]

## Brand system
If Brand mode is CROGEN, use exactly:
- Background: Soft Lavender `#F1ECFE`
- Secondary background: Light Purple `#EBE1FF`
- Primary accent: Electric Purple `#7B3AED`
- Secondary accent: Muted Lavender `#9F89C9` (strokes and shapes only, never text)
- Cards: Off-White `#FDFAFF`
- Main text: Deep Navy `#18152D`
- Secondary text: Soft Gray `#858092` (large 24 px+ non-essential text only; use Deep Navy for readable copy and source notes)
- Gradient: subtle decorative use of `#7B3AED` → `#A855F7` only; no text on gradients
- Typography: Manrope for headlines, headings, and CTA; Inter for body, labels, and data. No other fonts.
- Logo: use the supplied official CROGEN logo unchanged if branding is required.
- Mascot: use only if it supports the story. Use an approved isolated cutout or a faithful single-character render; never paste the character sheet.

If another brand was requested, replace this block with the supplied brand tokens and assets. Do not use the CROGEN logo, mascot, or palette; keep Manrope and Inter unless brand fonts were supplied.

## Type scale
- Main headline: [64–96 px, Manrope 700–800]
- Subheading: [32–44 px, Manrope 600–700]
- Card heading: [26–34 px, Manrope 600–700]
- Body copy: [24–30 px, Inter 400–500]
- Labels and annotations: [20–24 px, Inter 500–600]
- Footnotes and sources: [18–22 px, Inter 400–500]
- CTA: [26–32 px, Manrope 700]

## Production detail
Specify every text block, position, alignment, card, diagram, connector, chart, icon, shadow, border, and visual asset. Use exact text and exact supplied values. Keep text editable where possible. If generating raster artwork, avoid asking the image model to render dense small text; reserve clear text areas for later typesetting.

## Exclusions
No invented statistics, claims, quotes, or UI. No extra fonts or arbitrary colors. No Muted Lavender text and no Soft Gray normal-size copy. No dark theme by default. No logo recreation. No mascot redesign, body pattern, or pasted character sheet. No clutter, illegible microcopy, distorted chart scale, or copied reference composition.

## Quality bar
Professional, bright, modern SaaS editorial design; clear hierarchy; generous whitespace; accurate information; WCAG AA text contrast; legible at LinkedIn feed size and at 50% zoom; original composition.
