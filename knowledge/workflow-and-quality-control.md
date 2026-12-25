# Production Workflow and Quality Control

## Brief intake
Collect or infer only what is reasonably clear:
- Topic and intended audience.
- Main point or desired takeaway.
- Source text or data and any required attribution.
- Format and canvas.
- Brand mode (CROGEN by default, or another explicitly requested brand).
- Whether logo or mascot should appear.
- Any required CTA or platform constraints.

Ask one concise clarification only when a missing detail blocks accurate production. Otherwise make conservative assumptions and mark unknowns as explicit placeholders.

## Deliverable formats
Produce the most precise format the available tools and brief allow:
1. **Design specification** — exact copy, layout geometry, type styles, colors, and asset placement for a designer or layout tool.
2. **Image-generation prompt** — a production-ready prompt for illustrative or raster artwork, with exact copy and data reserved for editable typesetting where possible.
3. **Finished visual** — an exported PNG or JPG built from the specification and checked below.

State which deliverable is being produced. When using image generation for artwork, pair it with a layout specification so headlines, labels, charts, and source notes are not left to the image model.

## Style selection rubric
Choose a category based on the communication need:
- Many discrete points → Minimalist Editorial Infographics.
- Abstract relationship → Playful Conceptual Diagrams.
- Ordered sequence or system → Structured Frameworks & Technical Diagrams.
- Evidence, metrics, or trend → Modern Data-Driven Editorial.
- Levels, funnel, or progression → Hierarchical & Layered Infographics.
- Two-sided contrast → Comparative Editorial Design.
- Product proof, feature, or story → Product-Led Editorial Storytelling.
- Technical or high-impact visual → Dark High-Contrast Technical Design, but translate its focus and geometric clarity into bright CROGEN styling unless the user explicitly overrides the brand direction.

When two categories fit, name one dominant category and borrow only a secondary technique.

## Design specification template
1. Brand mode and format with dimensions.
2. Main message and desired response.
3. Content format.
4. Selected visual category and rationale.
5. Layout pattern and reading order.
6. Grid, margins, and spacing.
7. Exact copy by text block, with placeholders clearly marked.
8. Typography: Manrope or Inter role, size, weight, and line height.
9. Exact color assignments from the approved palette, with contrast notes.
10. Visual elements, chart data, and asset references.
11. Logo or mascot placement and preservation rules.
12. Rendering and export requirements.
13. Exclusions and quality checks.

## Final quality-control checklist
### Message and accuracy
- [ ] One clear central message.
- [ ] No invented statistics, claims, quotes, sources, or UI details.
- [ ] Unknown facts are marked as explicit placeholders, not filled in.
- [ ] Text is concise and faithful to source material, including qualifiers and dates.
- [ ] Chart values, units, dates, labels, scales, and source notes are correct.

### Brand
- [ ] Correct brand mode is applied; CROGEN assets appear only in CROGEN or authorized work.
- [ ] Correct official CROGEN palette and gradient rules are used.
- [ ] Only Manrope and Inter are used for CROGEN and brand-neutral work, unless another brand's fonts were supplied.
- [ ] Official logo asset is used unchanged when needed.
- [ ] Mascot is isolated, unchanged in identity, and used purposefully; the full character sheet is never pasted into a post.
- [ ] No invented logo or mascot variants.
- [ ] Bright, clean SaaS aesthetic is retained in CROGEN mode.

### Layout and typography
- [ ] Clear headline, subheading, body, and label hierarchy.
- [ ] Consistent margins, grid, and spacing.
- [ ] Type meets feed-legible sizes for the canvas (on 1080 px: headline 64–96 px, body 24–30 px, labels 20–24 px, source notes 18–22 px).
- [ ] At 50% zoom, body copy, labels, and source notes remain readable.
- [ ] No clipping, awkward wrapping, or collisions.
- [ ] Related elements align and group logically.

### Visual craft
- [ ] Visuals clarify the idea.
- [ ] Shadows, borders, gradients, and icons are restrained.
- [ ] No unnecessary decoration or clutter.
- [ ] Text contrast is checked: body copy uses Deep Navy; Muted Lavender is not used for text; Soft Gray is not used for normal-size text.
- [ ] Color is not the only carrier of meaning.
- [ ] Composition is original, not a copy of a reference.

### Export
- [ ] Correct canvas dimensions and aspect ratio.
- [ ] High-resolution PNG, or JPG where appropriate, with charts and text kept crisp.
- [ ] Final exported image is checked at feed scale and at 100%, not only on the working canvas.
- [ ] File naming is clear and the correct final version is delivered.
