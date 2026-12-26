# Profile design

## 1. Theme

The header shows the four kinds of work in this account as four signal lanes, each drawn in its own shape:

| Lane | Shape | Why this shape |
|---|---|---|
| Local retrieval | a straight line through three nodes | documents pass through embedding and a local index to the source lines |
| Infrastructure | a square wave | plan and apply steps that bring declared and real resources back into line |
| Physics in C | a damped oscillation | the simulators are checked against theory, for example a phugoid period |
| Games | a run of jumps | a stand-in for a character moving through a level |

## 2. Palette

One palette is shared by the header, the dividers, the link badges, the work icons and the language and activity images.
Neutrals follow GitHub's own page colours, so the images sit on the page without a visible box.

| Role | Light | Dark |
|---|---|---|
| Background | `#ffffff` | `#0d1117` |
| Line | `#d0d7de` | `#30363d` |
| Text | `#1f2328` | `#e6edf3` |
| Muted text | `#59636e` | `#9198a1` |
| Retrieval | `#0f766e` | `#2dd4bf` |
| Infrastructure | `#1d4ed8` | `#60a5fa` |
| Physics | `#b45309` | `#fbbf24` |
| Games | `#be123c` | `#fb7185` |

The header has a light and a dark file switched by `<picture>` and `prefers-color-scheme`.
Badges, icons and the divider are a single file each: they use the deeper accents with white marks, which read on both page colours.

## 3. Parts

| File | Use |
|---|---|
| `profile-assets/brand/hero-light.svg`, `hero-dark.svg` | header |
| `profile-assets/brand/divider.svg` | divider between groups of sections |
| `profile-assets/brand/badge-*.svg` | link badges under the header |
| `profile-assets/brand/icon-*.svg` | icons on the selected work cards |
| `profile-assets/brand/scene-index-*.svg`, `scene-orbit-*.svg`, `scene-island-*.svg` | three pseudo-3D scenes under the header, light and dark |
| `profile-assets/cards/*-light.svg`, `*-dark.svg` | generated images: headings, cards for the areas of work, the models, retrieval notes and steps, work in progress, experience rows, captions, and chips for skills |

The files under `brand/` are hand-written, fixed SVG files; the cards are generated (section 6). All of them use system fonts only, no external references and no scripts.
They are served from this repository by relative path, and the README adds `?v=` with the first 10 hex digits of the file's SHA-256 so that a changed image gets a new URL and the image cache cannot show the old one.

## 4. Motion and accessibility

- Motion is CSS only (a pulse travelling along each lane, a marker on the divider) and stops under `prefers-reduced-motion: reduce`. The still frame keeps each pulse at a visible point.
- Every SVG has `role="img"` with a `<title>` and `<desc>`. The header and badges have a text `alt`; the divider and the card icons are decorative and have an empty `alt`, with the meaning carried by the text next to them.
- At narrow widths (a phone) the header hides its small Japanese lane labels by a media query inside the SVG, so the remaining text stays large enough to read.
- Numbers shown on the cards come from the simulators' own checks against theory. No count is shown on its own.

## 5. Pseudo-3D scenes

Three scenes add depth under the flat header. Each one belongs to one lane and uses that lane's accent:

| Scene | Lane | How depth is drawn |
|---|---|---|
| Index | Local retrieval | isometric towers with a light top, a mid left face and a dark right face, soft blurred shadows on a grid floor, and one lit tower whose beam rises to a floating document card |
| Orbit | Physics in C | a sphere shaded by an off-centre radial gradient with a rim light and a highlight, a perspective grid that converges toward a horizon, and a moon whose orbit is split by clip paths so it passes behind the planet and then in front of it |
| Island | Games | isometric voxels painted back to front, grass on the top layer and earth below, water with shimmering ripples, a tree, a flag and a small hopping character |

The light and dark files are switched by `<picture>` like the header. Motion is CSS only (the beam, the moon, the ripples, the flag and the hop) and stops under `prefers-reduced-motion: reduce`; the still frame keeps the moon and the beam in view.
The scenes were captured in light and dark, with and without reduced motion, before they were added.

## 6. Cards instead of tables

The README used to show the areas of work and the models as plain text tables. They are now small SVG cards, so that they share the palette and the shapes of the header.

| Card | Width | Content | Link |
|---|---|---|---|
| Area of work | 272 | title, Japanese title, the tools as outlined chips | none |
| Model | 408 | repository name, field, one sentence with the value measured against theory | the repository |
| Caption | 250 / 408 | name, label and one sentence for a simulator clip or a product screenshot | the repository or the service |

- **One card, one image.** A link inside an SVG shown by `<img>` cannot be clicked, so each card is its own image wrapped in a link. The cards are inline images of a fixed width: three areas or two models fit a row on a desktop, and they fall into one column on a phone without shrinking the text.
- **Clips and screenshots.** An SVG shown by `<img>` cannot load another image, so the simulator clips and the product screenshots stay ordinary images. The clips sit in a three-column table whose caption cards form their own row, so the captions line up although the clips differ in height; clip and card are 250 px wide so that three columns fit the 846 px page. The product captions flow outside the screenshot table, because an image inside a table cell shrinks with the cell on a phone.
- **Shape.** A rounded card in GitHub's subtle background with a one-pixel border, a bar in the accent colour on the left that fades downward, a faint glow of the same colour in the top right corner, and a small line icon on a tinted square.
- **Colour.** Science is amber, mathematics blue, engineering teal. The six areas use the four lane colours plus two more that appear only on cards: violet (`#6d28d9` light, `#a78bfa` dark) and green (`#15803d`, `#4ade80`).
- **Numbers.** In the measured sentence the numbers are set in semibold and the accent colour, so the evidence is what the eye lands on. The sentences and the numbers come from the same data as before; nothing is shown as a bare count.
- **Text fit.** An SVG cannot load fonts and the viewer's system font decides the widths, so line breaks are placed from a deliberately wide estimate of each character. A number is never split from its operator (`5.6 × 10⁻⁸`, `T_c = 2.2692`), and a last line of two or three characters is avoided. Cards of one kind share one height.
- **Accessibility.** Text inside an image is not read aloud, so every card's `alt` carries its full content, and each SVG has `role="img"` with a `<title>` and `<desc>`. Cards have no motion.
- **Generated.** The cards are written by the same generator as the README, from the same values, into `profile-assets/cards/` in light and dark; a card whose repository is renamed or removed is deleted. They were captured in light and dark at a desktop width (846 px) and a phone width (358 px) before they were added, and a test checks that every line stays inside its card.

## 7. Headings, steps and the experience section as images

Headings and the remaining text blocks are drawn too, so that no part of the page falls back to plain Markdown styling.

| Part | Width | Content | Link |
|---|---|---|---|
| Section heading | 408 | icon on a tinted square, English title, Japanese title, a line fading to the right | none (an anchor sits beside it) |
| Sub-heading | 300 | colour dot, English and Japanese title | none |
| Note | 272 | one fact about local retrieval (evaluation, operation, privacy) | none |
| Step | 134 | number, English and Japanese label, an arrow to the next step | none |
| Experience | 408 | period, kind, industry, four marks (efficiency, automation, ML, AI use) | none |
| Chip | by text | one skill or document title | its `SKILL.md` or document |

- **Headings stay headings.** Each heading image sits inside `<h1>`, `<h2>` or `<h3>` and its `alt` is the heading text, so the outline is still there for a screen reader. GitHub cannot build an anchor from an image, so each section heading carries its own `<a name>`.
- **A heading is narrower than the page.** At 408 px it keeps its text size on a phone instead of shrinking with the page width.
- **Marks instead of a table.** An experience row was seven table columns; a card shows the same row with a filled mark for "yes" and a hollow one for "no", and one legend card explains the marks in both languages.
- **Chips keep the links.** Every skill title is its own small image wrapped in a link, so the list still leads to each `SKILL.md`.
- **Same data, same checks.** The values are the ones the text version showed. A test measures every line of every image against its width.

## 8. How the theme was chosen

Three headers were drawn and captured in light and dark at a desktop width (790 px content) and a phone width (358 px content):

| Option | Idea | Result |
|---|---|---|
| A. Orbits | four bodies on orbits around a centre | Attractive, but the meaning of each orbit lives only in a legend, and the legend labels collided at the chosen size. |
| B. Wave packet | a wave packet crossing a barrier above four stations | The station labels overlapped the wave and each other; the link from the picture to the work was weak. |
| C. Signal lanes | one lane per kind of work, each with its own signal shape | Chosen. Each shape says something true about the work, the labels sit next to their lane, and it stays readable at phone width. |

