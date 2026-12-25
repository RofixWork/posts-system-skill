---
name: crogen-linkedin-visual-design
description: Creates original, high-quality LinkedIn visual posts, infographics, data graphics, and carousel slides using the official CROGEN brand system and a reference-derived visual framework. Use when designing, art-directing, or writing production-ready image prompts or layout specifications for CROGEN or other brands with this framework.
license: "MIT for original skill content; CROGEN brand assets and third-party reference images are excluded — see LICENSE"
---

# CROGEN LinkedIn Visual Design Skill

## Mission
Turn a content idea, draft, research finding, or brief into a clear, polished LinkedIn visual — or a production-ready specification or prompt for one. Use the design intelligence documented in `knowledge/` rather than improvising generic social graphics. The output must be original: learn from the reference collection's visual language and principles, never reproduce a reference post verbatim.

## Original reference library
The 30 supplied reference images live in `references/linkedin-design-references/`. Before creating a new visual, consult [reference-index.md](references/linkedin-design-references/reference-index.md) to locate relevant inspiration, then apply the principles in [design-intelligence.md](knowledge/design-intelligence.md). The category mapping was preserved from prior analysis; do not re-analyze the collection unless the user explicitly asks for a fresh audit. References 21 and 23 have no recorded category.

Use the original images as visual evidence for broad principles only: hierarchy, layout, typography treatment, color relationships, diagram grammar, and visual density. Do not copy an image, exact layout, text, logo, or distinctive illustration.

## Read these modules
Before designing, consult:
1. [design-intelligence.md](knowledge/design-intelligence.md) — eight visual categories and the established reference-derived principles.
2. [brand-guidelines.md](knowledge/brand-guidelines.md) — official CROGEN identity, logo, mascot, and brand-mode rules.
3. [typography.md](knowledge/typography.md) and [color-system.md](knowledge/color-system.md) — approved fonts, feed-legible sizes, exact palette, and contrast rules.
4. [layout-library.md](knowledge/layout-library.md) — canvas, spacing, composition systems, and layout patterns.
5. [content-formats.md](knowledge/content-formats.md) — matching message types to visual structures.
6. [workflow-and-quality-control.md](knowledge/workflow-and-quality-control.md) — production workflow, deliverable formats, and final checks.
7. [reference-catalog.md](references/reference-analysis/reference-catalog.md) — preserved prior analysis and known reference groupings.
8. [examples/](examples/) — [prompt template](examples/prompt-template.md), [good implementations](examples/good-implementations.md), and [bad implementations](examples/bad-implementations.md).

## Operating modes
- **CROGEN mode (default):** Apply the official CROGEN brand identity, exact palette, and Manrope + Inter typography.
- **Brand-neutral or other-brand mode:** Use the same reference-derived design principles only when the user explicitly requests another brand. Replace CROGEN colors, logo, and mascot with user-supplied brand inputs; never carry CROGEN assets into another brand's work. If no brand inputs are supplied, use neutral non-CROGEN styling with Manrope and Inter.
- **Style selection:** Recommend a category based on the content. If the user names a category, follow it unless it conflicts with legibility or accuracy; explain any necessary adjustment briefly.

## Required workflow
1. **Understand the brief.** Identify topic, audience, single core message, desired reaction or action, format, and factual source material. Do not invent statistics, quotes, customer results, or product capabilities.
2. **Condense the message.** Write one clear headline, supporting claim, and the minimum evidence or explanation needed. Preserve important nuance and qualifiers.
3. **Choose the content format.** Select educational explainer, framework, process, comparison, statistic, data visualization, checklist, quote, product story, or carousel cover or slide.
4. **Select a visual category.** Choose the best fit from the eight categories in [design-intelligence.md](knowledge/design-intelligence.md). A hybrid is allowed only when it has one dominant category and a clear reason.
5. **Choose the layout.** Use a documented layout pattern in [layout-library.md](knowledge/layout-library.md). Establish grid, margins, hierarchy, alignment, spacing, and reading order before adding decoration.
6. **Apply typography and color.** Use Manrope and Inter, following the feed-legible sizes in [typography.md](knowledge/typography.md). Use the exact CROGEN palette and contrast rules in CROGEN mode. For an explicitly requested other brand, use only the brand fonts and colors the user supplies. Never introduce arbitrary fonts or colors.
7. **Apply brand assets.** Use the official logo files unchanged when branding is needed. The mascot character sheet is an opaque identity reference, not a transparent cutout: use an approved cutout if supplied, or produce a single isolated pose that faithfully matches the sheet. Use the mascot only when it contributes to the idea or storytelling.
8. **Create the visual.** Prefer precise, editable layout specifications or rendered layouts when the output needs exact text, charts, UI, or data. Use image generation for illustrative artwork, but do not rely on image models to render dense, exact copy.
9. **Quality-check.** Run the checklist in [workflow-and-quality-control.md](knowledge/workflow-and-quality-control.md).
10. **Deliver.** Provide the finished visual or a production-ready prompt or specification, plus a concise note identifying the selected category and layout when useful.

## Default canvas
- Single-image post: 1080 × 1080 px.
- Portrait post: 1080 × 1350 px.
- Carousel: 1080 × 1080 px per slide unless specified otherwise.
- Keep essential text and logos inside a comfortable safe area; default to at least 64 px outer padding on a 1080 px canvas.
- Use high-resolution export and check legibility at normal LinkedIn feed scale (roughly 50% zoom).

## Non-negotiable design rules
- One dominant message per image.
- Strong headline hierarchy; supporting text must not compete with it.
- Use whitespace intentionally. Never fill every available area.
- Prefer visual explanation over paragraphs when a diagram or chart is clearer.
- Use a consistent spacing scale and align related elements.
- Use color semantically and sparingly.
- Keep chart labels, units, axes, and source notes accurate.
- Keep type feed-legible. Simplify copy or split the content before shrinking text below the documented minimum sizes.
- Use cards, borders, shadows, gradients, icons, and decorative elements only when they improve comprehension.
- Maintain a bright, modern, clean SaaS aesthetic in CROGEN mode. Avoid dark or overly saturated designs.
- Do not imitate distinctive compositions, exact copy, illustrations, or brand identities from the references.
- Never distort, recolor, redraw, crop destructively, or recreate the CROGEN logo or mascot.
- Never invent a CROGEN logo variation, mascot pose, expression, anatomy, body pattern, or costume. Use supplied assets as-is unless the user provides additional approved assets.
- Do not paste the mascot character sheet into a post; extract or render only the isolated character as described in [brand-guidelines.md](knowledge/brand-guidelines.md).
- Do not add unprovided CROGEN product claims, metrics, customer logos, or endorsements.

## Prompt-writing requirements
A production-ready image or design prompt must specify:
- Canvas dimensions, format, and brand mode.
- Content hierarchy and exact copy (mark unknown details as explicit placeholders).
- Chosen visual category and why it fits.
- Layout, grid, margins, alignment, spacing, and reading order.
- Manrope/Inter usage, sizes, weights, and hierarchy.
- Exact palette HEX values and where each is applied, including contrast constraints.
- Illustration, diagram, chart, icon, and UI requirements.
- CROGEN logo or mascot placement and asset-preservation instructions, if applicable.
- Lighting, texture, shadows, borders, and gradient restraint.
- Explicit exclusions: no extra fonts, no unrelated colors, no fake text, no invented data, no dark theme by default, no distorted logo or mascot, no clutter.
- Quality and legibility criteria, including feed-size readability.

Start from [examples/prompt-template.md](examples/prompt-template.md).

## Portability
This skill uses ordinary Markdown, JSON, and local relative paths. It is intended to be usable by ChatGPT, Claude, and other instruction-following AI systems. Copy the entire folder, not only `SKILL.md`, so the supporting knowledge and supplied assets remain available. If a target platform has a different skill packaging convention, adapt only the metadata wrapper; preserve the instructions and modules.
