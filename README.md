# Mufi-Lang branding

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/svg/logo-dark.svg">
  <img src="assets/svg/logo-light.svg" alt="Mufi-lang" width="240">
</picture>

Version 1.0.0 — reusable visual assets for the Mufi programming language.

## Assets

| Asset | Light backgrounds | Dark backgrounds |
|---|---|---|
| Logo | [SVG](assets/svg/logo-light.svg) | [SVG](assets/svg/logo-dark.svg) |
| Icon | [SVG](assets/svg/icon-light.svg) | [SVG](assets/svg/icon-dark.svg) |
| Wordmark | [SVG](assets/svg/wordmark-light.svg) | [SVG](assets/svg/wordmark-dark.svg) |
| Monochrome | [Black/dark ink](assets/svg/logo-black.svg) | [White ink](assets/svg/logo-white.svg) |

Transparent PNG exports are in `assets/png/`. Icons are available at 16, 32, 64, 128, 256, 512 and 1024 pixels square; logos and wordmarks at 240, 480 and 960 pixels wide. `assets/favicon.ico` and `assets/favicon-dark.ico` contain multiple icon resolutions. All SVGs use outlines, not live text.

## Usage

Copy an asset into your project. For GitHub Markdown:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
  <img src="assets/logo-light.svg" alt="Mufi-lang" width="240">
</picture>
```

For a website with an explicit theme toggle, copy `css/branding.css` and both logos into your project. Use `mufi-logo mufi-logo-light` and `mufi-logo mufi-logo-dark` on the respective images; set `data-theme="dark"` on a common ancestor. Give both images the same meaningful alt text; the inactive image is hidden. For Astro under a GitHub Pages subpath, prefix public asset URLs with `import.meta.env.BASE_URL` (ensuring one separating slash).

## Static preview

Run `python3 -m http.server 8000` from the repository root and open `http://localhost:8000/`. For GitHub Pages choose **Deploy from a branch**, `main`, `/ (root)`. The preview needs no dependencies or build step. All links are relative.

## Licensing

The original branding assets and accompanying repository material are offered under [Creative Commons Attribution-ShareAlike 4.0 International](https://creativecommons.org/licenses/by-sa/4.0/) (SPDX: `CC-BY-SA-4.0`), to the extent rights exist. See [LICENSE](LICENSE) for the full license. No third-party font files are distributed. The license does not grant trademark rights or imply endorsement.

Suggested attribution: **Mufi-lang branding — Mufi-lang project, CC BY-SA 4.0.** Include a link to the source repository when available, the license link, and an indication of any modifications.

See [Brand guidelines](BRAND_GUIDELINES.md) for design details and typography provenance.
