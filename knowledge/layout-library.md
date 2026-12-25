# Layout, Grid, and Composition Library

## Canvas and safe area
- Default: 1080 × 1080 px.
- Alternate portrait: 1080 × 1350 px.
- Carousel: 1080 × 1080 px per slide unless brief says otherwise.
- Default outer safe margin: 64 px minimum on a 1080 px canvas; 72–96 px often feels more premium on portrait and sparse layouts.
- Keep logos, critical text, chart labels, and CTA inside the safe area.

## Spacing scale
Use a consistent 8-point base scale: 8, 16, 24, 32, 48, 64, 80 px. This is a practical production system, not a claim that all references used these exact measurements. Use multiples consistently; avoid arbitrary gaps.

## Layout patterns

### A. Modular grid
Use for lists, collections, feature sets, multi-point educational posts.
- Establish a strong title band.
- Use equal card widths and consistent gutters.
- Keep card content parallel in structure.
- Avoid too many cards; prioritize key information.

### B. Split comparison
Use for before/after, myth/reality, old/new, alternatives.
- Create two clearly labeled zones.
- Align corresponding points row-by-row.
- Keep visual weight and text density balanced.
- Use subtle surface or accent differences; do not imply moral judgment through color alone.

### C. Flow diagram
Use for workflows, processes, systems, decision trees.
- Establish an obvious start and end.
- Use directional connectors consistently.
- Align nodes and keep labels concise.
- Avoid crossing connectors where possible.
- Use color to distinguish stages or states, not decoration.

### D. Layered structure
Use for funnels, pyramids, maturity models, nested concepts.
- Define what each layer represents.
- Use consistent spacing and readable labels.
- Make progression direction explicit.
- Ensure layer size/shape has a meaningful relationship to the concept.

### E. Data visualization
Use for statistics, trends, and performance.
- Lead with the key finding, then show the evidence.
- Use truthful scales and clearly labeled axes/units.
- Include source and date/method notes when supplied.
- Do not use 3D charts or decorative chart effects that distort comparison.
- Keep annotations close to the relevant data.

### F. Annotated document
Use for audits, teardown posts, anatomy, UI explanations.
- Show one dominant screenshot/document/diagram.
- Use numbered callouts and short annotations.
- Ensure callout lines point unambiguously to the relevant feature.
- Do not fabricate UI or make a screenshot look like a real product capture if it is illustrative.

## Composition rules
- Use alignment and proximity to show relationships.
- Establish one dominant focal point.
- Keep consistent card radius, border weight, icon style, and shadow treatment.
- Balance text and visuals; do not let decoration consume the information area.
- Use negative space to create calm and hierarchy.
- Use a predictable reading path, usually top-to-bottom and left-to-right.
- For dense content, reduce the amount of content before shrinking type below the feed-legible ranges in `typography.md`.
- On portrait or carousel layouts, keep one dominant idea per slide even if the canvas has room for more.
