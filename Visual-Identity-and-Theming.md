The website uses the MishMash visual identity: a stacked MISH/MASH wordmark, four pastel surface colours with a matched wordmark colour for each, and a condensed bold typeface. This page says where the identity lives in the repository, how to use it when you add or change something, and how to swap the site's whole look.

The identity is shown on the internal page [mishmash.no/internal/brand/](https://mishmash.no/internal/brand/) (Norwegian: [/no/internal/brand/](https://mishmash.no/no/internal/brand/)), with the rules and the logo files for download. The reference for developers and automated tools is [`BRAND.md`](https://github.com/MishMash-Norway/mishmash-web/blob/main/BRAND.md) in the repository.

## Where the identity lives

| What | Where |
| --- | --- |
| Design tokens (colours, pairings, tints, fonts) | `site/assets/css/brand.css` |
| The styling built from the tokens: header, wordmark, navigation, headings, links, brand page | `site/assets/css/identity.css` |
| Site-wide components (footer, event lists, search, results cards, …) | `site/assets/css/custom.css`, using the tokens |
| The rolling wordmark in the header: random pauses, directions and stagger; static under reduced motion | `site/assets/js/wordmark.js` |
| Fonts: Inter, Raleway and Roboto Condensed, self-hosted | `site/assets/fonts/`, declared in `site/assets/css/fonts.css` |
| The wordmark as an inline SVG, used by the layout | `site/_includes/mm-wordmark.svg` |
| Logo files: wordmarks, animated SVG, colourway tiles, favicon, social image | `site/assets/images/logo/` |
| The bubbles (news and event thumbnails, placeholder portraits), in the identity palette | `site/assets/images/bubbles/` |
| Header, section colour, favicon and social image | `site/_layouts/default.html` |
| Tagline and the "Visual identity" menu label, both languages | `identity_tagline`, `nav_about_brand` in `site/_data/translations.yml` |
| The brand page | `site/internal/brand/index.md` (Norwegian: `site/no/internal/brand/index.md`; `/no/about/brand/` redirects there) |
| Regenerating the animated wordmark and derived images | `scripts/build_identity_logo.py` (only if the wordmark changes) |
| Social and contact icons: green tile, ink outline glyph (Tabler Icons, MIT) | `site/assets/images/icons/catalogue/`, built by `scripts/build_icons.py` |

## Using it

- Colours: use the `--mm-*` custom properties from `brand.css`. Green, blue and pink are surfaces with ink text; ink on them reaches 11.05:1, 9.60:1 and 8.76:1. The purple is a surface for decoration only, the wordmark, artwork and the event badge's rule: ink on it reaches 5.64:1 and white 2.89:1, so no text sits on it. Text that has to be purple uses `--mm-purple-text`, and a surface that has to carry white text uses `--mm-purple-dark`; both are #594aab, 7.02:1 either way. Link hover is ink on the purple tint. Never use the pastel purple under text. Secondary text uses `--mm-ink-70` (#4d494a), 8.87:1 on white and at least 7.73:1 on the tints, never an ad hoc grey, and small labels such as the search badges sit on the identity surfaces with ink, so that no text on the site falls below 7:1, level AAA of WCAG 2.1. The Pa11y scan, `scripts/check_contrast.mjs` and `scripts/measure_aaa.mjs` measure at that level; the legal baseline is level AA, 4.5:1. Running text in the main column is capped at 80 characters a line, and links and controls outside running text are at least 24 by 24 pixels (rules at the end of `custom.css`).
- Sections: each part of the site has a surface colour, chosen in the layout and set as a class on `<body>`: green for the front page and general pages, blue for news, events and the work packages, pink for the directory and the results. The wordmark takes the paired colour: black, yellow, red. The purple band is not used for any section, since no text may sit on it.
- Type: headings, tagline and navigation use Roboto Condensed 700 (the open-licence web stand-in for Acumin Condensed Bold, which is print-only). Body text is Inter. All fonts are served from the repository; never add a remote font service.
- Logo: use the files in `site/assets/images/logo/` unaltered. The animated SVG works as a plain `<img>` with a fixed loop; the header uses the inline mark with `wordmark.js`, which keeps rolling at random. Both show the static mark to readers who prefer reduced motion.
- Images without a photograph: the bubbles remain the default placeholder for news and events (`/assets/images/bubbles/mishmash_bubbles_notext.svg`), in the identity's colours.

## Themes and previews

Alternative looks live in `themes/<name>/` and are published as live previews at `mishmash.no/ui/<name>/`, listed at [mishmash.no/ui/](https://mishmash.no/ui/). A theme shadows files in `site/` at build time and never affects the main site by itself. [[Student Development]] and `themes/README.md` explain how to build one.

The earlier bubbles look is kept as the `bubbles` theme: [mishmash.no/ui/bubbles/](https://mishmash.no/ui/bubbles/).

## Swapping the main look

The main site's look is whatever is in `site/`. To make a theme the main look:

```bash
./scripts/ui promote my-theme --keep-as look-2025
```

The command saves the current versions of every file the theme overrides as a new theme (`themes/look-2025/`, so the outgoing look stays browsable on `/ui/`), copies the theme's files into `site/`, removes `themes/my-theme/` (a copy left behind would drift from `site/`), strips the theme badge, and swaps the gallery entries in `site/_data/ui_themes.yml`. Keys in the theme's `_config.yml` are printed for you to merge by hand. It refuses to run with uncommitted changes under `site/` or `themes/`, so the swap is one clean commit. Then build, check ([[Running the Site Locally]]), and commit `site/`, `themes/` and `_config.yml` together.

Promotion copies files; it does not edit content or recolour images. Recolouring images for a new palette is a separate step. The originals of the recoloured bubble, icon and cube images are kept in `themes/bubbles/`.

## How this page has developed

- Launch to 13 September 2026: the bubbles look (gradient header, two overlapping bubbles as emblem), now `themes/bubbles/`.
- 13 September 2026: the 2026 visual identity, designed by an external agency and delivered in August 2026, became the main look. It was first published as a preview theme, then promoted. The bubble, icon and cube images were recoloured to the new palette in the same change.
- 25 September 2026: the work packages moved from the purple band to the blue band, since ink on the purple reaches 5.64:1 and falls short of AAA; the purple surface carries no page header since.
- 6 November 2026: `--mm-ink-70` was darkened from #5c5859 to #4d494a when the contrast checks moved to level AAA.
