<p align="center">
  <img src="references/brand-assets/crogen-full-logo.png" alt="CROGEN" width="360">
</p>

<h1 align="center">CROGEN LinkedIn Visual Design Skill</h1>

<p align="center">
  A portable agent skill for creating original, on-brand LinkedIn posts, infographics, data graphics, and carousel slides.
</p>

Turn a brief, draft, or research finding into a production-ready LinkedIn visual, or a precise design specification or image-generation prompt for one. The skill combines an official CROGEN brand system with a documented visual framework derived from 30 LinkedIn reference posts.

## What's inside

- **8 visual categories** for matching a message to a visual approach.
- **6 layout systems** covering modular grids, comparisons, flows, layered structures, data visualization, and annotated documents.
- **Official CROGEN brand system**: exact palette, Manrope and Inter type hierarchy, logo rules, and mascot identity guidance.
- **30 reference images** with a preserved category mapping for inspiration.
- **Production workflow**: brief intake, art direction, prompt template, and a final quality-control checklist.
- **Portable format**: plain Markdown and local assets, usable by any Agent Skills-compatible tool or instruction-following AI.

## Quick start

1. Place this folder in your agent's skills directory using the name `crogen-linkedin-visual-design`:
   - **Claude Code, personal:** `~/.claude/skills/crogen-linkedin-visual-design/`
   - **Claude Code, project:** `.claude/skills/crogen-linkedin-visual-design/`
   - **Other tools:** load the folder with your agent's local skill loader, or give the agent the folder and ask it to follow [`SKILL.md`](SKILL.md).
2. Keep the whole folder together. `SKILL.md` depends on the relative paths in `knowledge/`, `examples/`, and `references/`.
3. Ask for a visual, for example:
   - "Design a 1080×1080 LinkedIn post about why visitors leave a pricing page."
   - "Turn this research finding into a data-led LinkedIn visual with a chart and source note."
   - "Write a production-ready image prompt and layout spec for a carousel cover about [topic]."

The agent reads `SKILL.md`, consults the relevant modules and references, then returns a finished visual, a design specification, or an image-generation prompt with the selected category and layout.

## Repository structure

```text
.
├── SKILL.md                          # Entry point: workflow, rules, and deliverables
├── README.md
├── LICENSE
├── knowledge/
│   ├── design-intelligence.md        # 8 visual categories and 10 core principles
│   ├── brand-guidelines.md           # Logo, logomark, mascot, and brand modes
│   ├── color-system.md               # Palette, gradient, and contrast rules
│   ├── typography.md                 # Manrope and Inter roles and sizes
│   ├── layout-library.md             # Canvas, spacing, and 6 layout systems
│   ├── content-formats.md            # Message type to layout and category
│   ├── workflow-and-quality-control.md
│   └── asset-manifest.json           # Machine-readable tokens and asset paths
├── examples/
│   ├── prompt-template.md            # Copy-paste prompt and spec structure
│   ├── good-implementations.md       # Schematic examples of strong choices
│   └── bad-implementations.md        # Common failure modes and fixes
└── references/
    ├── brand-assets/
    │   ├── crogen-full-logo.png
    │   ├── crogen-logomark.webp
    │   ├── crogen-mascot-character-sheet.webp
    │   └── asset-metadata.json
    ├── linkedin-design-references/
    │   ├── reference-01.* … reference-30.*   # PNG, JPEG, and one animated GIF
    │   └── reference-index.md
    └── reference-analysis/
        ├── reference-catalog.md
        ├── reference-index.csv
        └── package-audit.json
```

## Design system at a glance

| Token | Value |
|---|---|
| Default canvas | 1080 × 1080 px; portrait 1080 × 1350 px; carousel 1080 × 1080 px per slide |
| Safe margin | 64 px minimum on a 1080 px canvas |
| Display and heading font | Manrope (600–800) |
| Body and utility font | Inter (400–600) |
| Default background | Soft Lavender `#F1ECFE` |
| Secondary background | Light Purple `#EBE1FF` |
| Card surface | Off-White `#FDFAFF` |
| Primary text | Deep Navy `#18152D` |
| Primary accent | Electric Purple `#7B3AED` |
| Secondary accent | Muted Lavender `#9F89C9` (shapes and strokes, not text) |
| Secondary text | Soft Gray `#858092` (large 24 px+ non-essential text only) |
| Approved gradient | `#7B3AED` → `#A855F7` (subtle decorative use only) |

See [`knowledge/color-system.md`](knowledge/color-system.md) and [`knowledge/typography.md`](knowledge/typography.md) for contrast ratios, feed-legible size ranges, and application rules.

## Workflow

1. **Understand the brief** — topic, audience, core message, format, source material, and CTA.
2. **Condense the message** — one headline, one supporting claim, and only the evidence needed.
3. **Select a category and layout** — choose one dominant category from the eight documented types and a matching layout system.
4. **Design or specify** — apply the brand system, typography scale, spacing, and asset rules.
5. **Quality-check and deliver** — verify accuracy, contrast, legibility, brand use, and originality before export.

## Operating modes

- **CROGEN mode (default):** official palette, Manrope and Inter, and unchanged CROGEN assets.
- **Brand-neutral or other-brand mode:** only when the user explicitly requests another brand. Uses the same design principles and layouts with the user's brand inputs, never CROGEN's logo or mascot.
- **Category selection:** the agent recommends a category from the content and follows a user-named category unless it conflicts with legibility or accuracy.

## Reference library

The 30 inspiration images in [`references/linkedin-design-references/`](references/linkedin-design-references/reference-index.md) are grouped into eight visual categories in [`knowledge/design-intelligence.md`](knowledge/design-intelligence.md). Category assignments are preserved from an earlier analysis; references 21 and 23 had no recorded category and remain unrecorded. No fresh visual audit is claimed.

Use the references for principles such as hierarchy, grouping, sequence, and annotation. Do not copy an image, layout, headline, logo, or illustration.

## License and third-party assets

The original skill instructions, templates, and documentation are released under the [MIT License](LICENSE). Brand assets in `references/brand-assets/` remain the property of CROGEN and are provided for authorized CROGEN work.

> [!IMPORTANT]
> The images in `references/linkedin-design-references/` are third-party reference material and are **not** covered by the MIT License. They contain other creators' branding, watermarks, and content. Confirm that you have permission to redistribute them before making this repository public; otherwise keep the repository private or remove that folder.

## Maintaining this skill

- Keep `SKILL.md` concise; put detailed guidance in `knowledge/`.
- If brand assets change, update `references/brand-assets/asset-metadata.json` and `knowledge/asset-manifest.json`.
- If references are added or replaced, update `references/linkedin-design-references/reference-index.md`, `references/reference-analysis/reference-index.csv`, `references/reference-analysis/package-audit.json`, and the category mapping together.
- Keep image files unchanged when updating indexes; do not replace originals with compressed or edited copies.
- Before publishing, check relative links, JSON validity, and reference counts.
