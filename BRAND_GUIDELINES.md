# Mufi-lang brand guidelines

Version 1.0.0 · CC BY-SA 4.0

## Identity

The lowercase Greek mu (μ) sits in a rounded square. The wordmark is `mufi/lang`, with the slash and language suffix in muted ink. Preserve this spelling and arrangement. The full logo has a transparent background.

## Palette

| Role | Light appearance | Dark appearance |
|---|---|---|
| Accent | #216C59 | #83D9B6 |
| Symbol foreground | #FFFFFF | #1B2327 |
| Wordmark | #20272C | #E7EFED |
| Suffix | #647079 | #A0B0B5 |
| Page background | #F7F8FA | #141A1D |
| Surface | #FFFFFF | #1B2327 |

## Geometry and typography

The master uses a 42 × 42 unit icon, corner radius 10, nominal 32-unit serif mu and 22-unit bold sans-serif wordmark. Wordmark origin is x=53 with a baseline at y=29 and letter spacing of −1 unit. The outlined mu is optically centered by its bounds. The original portal specified Georgia and system-ui; those are not portable, so this fixed edition uses Noto Serif Regular and Inter Bold. The result is a faithful adaptation, not a pixel-identical capture of a specific OS's font rendering.

The outlines are derived from Noto Serif and Inter, fonts distributed under the SIL Open Font License 1.1. See https://fonts.google.com/noto/specimen/Noto+Serif and https://rsms.me/inter/ for upstream font information. No font software is bundled or relicensed here; the license concerns the branding artwork and original repository materials.

## Recommended use

- Use the light version on pale surfaces and dark version on dark surfaces.
- Prefer SVG for scalable documents and interfaces. PNG is provided for software that cannot render SVG.
- Preserve proportions; avoid stretching, rotating or adding visual effects.
- Allow surrounding clear space of at least one quarter of the icon width.
- Use the icon alone at small sizes (16–32 px). Use the full logo at widths of 150 px or more for legibility.
- Monochrome black and white variants use inverse symbol colors; place them on the appropriate contrasting background.
- Treat these as visual recommendations, not extra license restrictions.

## Editing

Open `source/logo-master.svg` in Inkscape or another vector editor. It has distinct symbol and wordmark groups with editable paths. `source/palette.json` records the variant colors in order: square, mu, main wordmark, suffix. Use the master outlines for consistent future editions; do not retype the logo using a different system font. Export transparent PNGs as needed.

## Attribution

Mufi-lang branding — Mufi-lang project, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Link to the source and identify adaptations where applicable. Copyright licensing does not convey trademark rights or endorsement.
