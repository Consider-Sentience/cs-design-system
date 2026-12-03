# cs-design-system

Shared design tokens for Consider Sentience projects (AVAIL, BEARCLAW, FACTS). The Figma file "CS Solutions Design System" is the source of truth; this repo holds the same values as code.

- `tokens.css` – CSS custom properties. Import once and use `var(--color-rust)`, `var(--spacing-8)`, `var(--radius-md)`.
- `tokens.json` – the same values for tools that read JSON.

Variable names match the Figma variables, with `/` replaced by `-`.

In a Tailwind project, install with `npm install github:Consider-Sentience/cs-design-system` and spread `colors`, `spacing`, `radius` and `fontFamily` from `cs-design-system` into `theme.extend`.

## Components

- `nav-link.css` – the "[ label ]" nav link (Figma: "what we do", default and hover). Import it with `import 'cs-design-system/nav-link.css'` or `@import 'cs-design-system/nav-link.css'`, then use the markup in the file header: a `.cs-nav-link` anchor containing `__dot--left`, `__bracket`, `__label`, `__bracket`, `__dot--right`. It needs Nunito (200, 300), IBM Plex Sans and Source Serif 4 italic 500 to be loaded.

## Typography, assets and Figma specs

- `components.css`: shared components used the same way in AVAIL, BEARCLAW and FACTS: eyebrow, text link, bar chart, stat list, table, call-to-action band. In Figma these are the `shared/*` text styles and the components on the Shared Components page.
- `typography.css`: classes for every Figma text style in three groups matching the Figma style folders: `website` (considersentience.ai, with tablet and mobile sizes), `avail` (AVAIL app) and `bearclaw-facts` (BEARCLAW and FACTS pages, sized from the website hierarchy, with spacing tokens `--space-bearclaw-facts-*`), for example `.cs-text-bearclaw-facts-section`.
- `assets/`: Consider Sentience wordmark, BEARCLAW logo and favicon, AVAIL logo and favicon.
- `figma/`: plain-text component specs and the sync rule. See `figma/README.md`.
- Dark backgrounds (AVAIL): swap cloud and ink. Every other color stays the same.

## BEARCLAW and FACTS text roles

The sizes BEARCLAW and FACTS used through December 1, with Medium instead of SemiBold and the letter-spacing hierarchy. Every size except the page name stays the same on tablet and mobile, so the ratios between them hold; the page name steps down because it would not fit.

| Role | Desktop / tablet / mobile | Use for |
|---|---|---|
| display | 56 / 48 / 40 Medium, ink, uppercase | The page name (BEARCLAW, FACTS) |
| section | 22 Medium, ink | Each main section |
| subsection | 18 Medium, ink | A titled block inside a section (e.g. Policy Categories Tested) |
| card-title | 16 Medium, slate | The title inside a card |
| lead | 17 Regular, slate | The one intro paragraph under the page name |
| body | 15 Regular, slate | Section intros, ordinary paragraphs and card text |
| small | 13 Regular, slate | Short definition text in compact cards, callouts and warnings, notes, footnotes, captions |
| label | 11 Medium, uppercase | Tags, status badges, callout titles (eyebrows and tables use the shared components below) |

Spacing: between sections 64 / 56 / 48, between subsections 32 / 32 / 24, heading to its content 12, stacked items 16 / 16 / 12, card padding 24 / 20 / 16.

AVAIL has its own `avail` styles and does not use this scale. Mobile rule for AVAIL, and the rule to follow everywhere: text at 18px or below keeps its desktop size on phones (labels, descriptions, form text, card text, tables, charts), because phones are read up close and those sizes already read the same. Only larger text steps down, just enough to fit and stay clearly above body: hero headline 40 → 28, wordmark 24 → 20, section titles 28 → 22, CTA title (Medium) 22 → 18, sub-heads 20 → 18, hero paragraph 20 → 17, body 17 → 16.

## Mobile rule

Text at 18px or below keeps its desktop size on phones. Only larger headings and display text step down, just enough to fit, so each still sits clearly above the body text. Buttons and controls can be the exception.

## Shared components (components.css)

Figma: text styles `shared/*` and the Shared Components page (Eyebrow, Link, Bar row, Stat row, Table cell, CTA band). Colors come from the color variables; there are no separate paint styles.

| Component | Spec |
|---|---|
| Eyebrow `.cs-eyebrow` | 11 Medium uppercase, rust. Words only, no numbers. |
| Text link `.cs-link` | 15 Medium rust, underline on hover, optional arrow 6px after. |
| Bar chart `.cs-bar-*` | Label 14 Medium ink, bar 20px tall (16 on mobile) with 4px corners on a light gray track, value 14 Regular slate, note 14 slate at 70%; text keeps these sizes on mobile. Label column 140px (104 on mobile). Bar colors: score charts use green 80% and up, rust 40 to 79%, red below 40%; single-series charts use rust. |
| Stat list `.cs-stat-*` | Number 28 Medium rust (22 on mobile) beside its sentence in 15 Regular slate; stacked on mobile. |
| Table `.cs-table-*` | Header 14 Medium uppercase rust; row name (model, assistant, site, date) 14 Medium ink, the same as bar chart labels; every other cell 14 Regular slate, including scores and confidence intervals. Same sizes on mobile. |
| Call-to-action band `.cs-cta` | Ink panel, title 16 Medium cloud, links as text links. |

Colors: rust is the accent for numbers, links and eyebrows. Dark rust is never used for text; it is only an extra category color in charts and the FACTS letter tiles. Pass and fail colors are only for scores.
