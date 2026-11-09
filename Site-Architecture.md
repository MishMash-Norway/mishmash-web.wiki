The MishMash website is a [Jekyll](https://jekyllrb.com/) static site hosted on GitHub Pages. It uses the [Cayman remote theme](https://github.com/pages-themes/cayman) with extensive custom CSS.

## Repository layout

Jekyll is configured with `source: site` in the root `_config.yml`. The repo is split:

```
mishmash-web/
├── _config.yml              # Jekyll config (points source at site/)
├── AGENTS.md                # brief for coding agents; CLAUDE.md points to it
├── Gemfile                  # Ruby dependencies
├── package.json             # Node tooling: visual regression, embeddings
├── .github/workflows/       # CI, deploy, nightly sync
├── .github/copilot-instructions.md  # points Copilot to AGENTS.md
├── .github/ISSUE_TEMPLATE/  # Forms for corrections, news, events, MeshUps
├── config/                  # Local credentials (ignored), tag_merge_map.yml
│                            # internal plans live in the private admin repository, not here
├── scripts/                 # Python and Node automation, the ui theme switcher
├── tests/visual/            # Playwright screenshots and their baselines
├── themes/                  # Student UI themes, published at /ui/<name>/
└── site/                    # ← all published site content
    ├── _data/               # YAML data (translations, results, glossary, …)
    ├── _directory/          # people, institutions, projects collection
    ├── _events/             # events collection
    ├── _news/               # news collection
    ├── _includes/           # reusable HTML snippets
    ├── _layouts/            # page templates
    ├── _sass/               # shadows the theme's stylesheet (no Google Fonts)
    ├── .well-known/         # tdmrep.json: text and data mining terms (Liquid; reserves the generated Nynorsk)
    ├── about/               # about, organisation, terms, languages, colophon
    ├── accessibility/       # accessibility statement
    ├── assets/              # CSS, JS, images, portraits, logos, fonts
    ├── chat/                # in-browser chat prototype + knowledge.json
    ├── data/                # open data page; the JSON and CSV are built at deploy
    ├── events/              # events index, ICS calendar
    ├── faq/                 # frequently asked questions
    ├── gallery/             # gallery index (the bubbles are under lab/)
    ├── images/              # institution images
    ├── internal/            # password-protected pages, incl. brand and surveys
    ├── kiosk/               # full-screen lobby screen
    ├── lab/                 # browser experiments (soundscape, network, …)
    ├── news/                # news index, partner news, in the media
    ├── nn/                  # reviewed Nynorsk pages, created with the first one (generated ones are nn-auto/)
    ├── no/                  # Norwegian pages, Bokmål; board meeting documents only here
    ├── people/              # redirect to the who section of the description
    ├── privacy/             # privacy statement
    ├── results/             # results list and research pulse
    ├── search/              # search interface
    ├── ui/                  # student theme gallery
    ├── vacancies/
    ├── wp1/ … wp7/          # work package pages
    ├── 404.html
    ├── CNAME
    ├── index.md             # front page
    ├── llms.txt             # short description for language models
    ├── manifest.webmanifest # installable web app
    ├── robots.txt           # Liquid; closes /nn/ to AI training crawlers, reviewed pages excepted
    ├── search.json          # Liquid template → search index
    └── sw.js                # service worker for offline reading
```

Folders built at deploy and ignored by git: `site/nn-auto/` (the generated Nynorsk mirror), `site/data/*.json` and `*.csv` (open data), the `*.avif` variants under `assets/images/news`, `events` and `illustrations`, and `site/_data/translations_nn.yml`, `language_share.yml` and `nynorsk_status.yml`. The listing thumbnails in `site/assets/images/thumbs/` and the partner pictures in `partner-thumbs/` are generated too, but committed by the nightly workflow, so that a build does not depend on fetching them.

Beside `site/` at the repository root: `themes/` (alternative looks), `scripts/`, `tests/visual/` (the Playwright specs `visual`, `themes`, `menus` and `abbreviations` with `playwright.config.js`), `tests/chat/` (the retrieval question set), `tests/nb-media-access.mjs`, `config/` (credentials, ignored; `tag_merge_map.yml` and `README.md` are tracked), `BRAND.md`, `AGENTS.md` (the brief for coding agents, read by Copilot through `.github/copilot-instructions.md` and by Claude Code through `CLAUDE.md`), `CONTENT_HANDOVER.yml` (the content types, routing, runbooks and checks behind it), `CONTRIBUTING.md`, `.pa11yci.json`, `.pa11yci.themes.json` and `.lighthouserc.json`. Small data the browser reads, such as `tag-clusters.json` and `opening-ceremony-segments.json`, lives in `site/assets/data/`.

Build output goes to `_site/` at the repo root (gitignored).

## Key configuration: `_config.yml`

```yaml
source: site
destination: _site
include: [CNAME, .well-known]
markdown: kramdown
remote_theme: pages-themes/cayman@v0.2.0
url: "https://mishmash.no"
timezone: Europe/Oslo
future: true   # publishes events and news with future dates
sass:
  style: compressed
internal_password_hash: "…"   # SHA-256, for the internal pages
```

Plugins:

- `jekyll-remote-theme`: the Cayman base theme
- `jekyll-feed`: RSS and Atom feeds for news and events
- `jekyll-redirect-from`: supports `redirect_from` in frontmatter
- `jekyll-sitemap`: generates `sitemap.xml`, without the internal pages and any page that sets `sitemap: false`
- `jekyll-seo-tag`: page metadata for search engines and link previews

The `defaults` block sets layouts per directory collection, so person, institution and project entries need no `layout` field of their own. It also marks everything under `no/` as an automatic translation, and keeps internal pages out of the sitemap.

## Jekyll collections

| Collection | Source folder | Output URL |
| --- | --- | --- |
| `events` | `site/_events/` | `/events/:title/` |
| `news` | `site/_news/` | `/news/:title/` |
| `directory` | `site/_directory/` | `/:path/` (overridden per entry) |

Directory entries set explicit permalinks, for example `/people/{slug}/`, `/institutions/{slug}/`, `/projects/{slug}/`.

## Layouts (`site/_layouts/`)

| File | Purpose |
| --- | --- |
| `default.html` | Base layout: header, navigation, footer, language switcher, SEO |
| `page.html` | Simple content wrapper for about/WP/institution pages |
| `person.html` | Person profile with affiliations, tags, publications |
| `event.html` | Event metadata, iCalendar generation |
| `internal.html` | Password-gated pages (client-side SHA-256) |
| `meeting.html` | Board/council meeting pages |
| `lab.html` | Lab experiments: adds the authors, data and AI note |

## Includes (`site/_includes/`)

The folder holds around forty reusable snippets. The ones you are most likely to use:

| File | Purpose |
| --- | --- |
| `events_front_page.html` | Next upcoming events on the front page |
| `news_front_page.html` | Recent news items |
| `partner_news_front_page.html` | News fetched from partner feeds |
| `partner_events_front_page.html` | Partner institution events |
| `partner-list.html` | The partner list on the front pages |
| `events_wp_pages.html` | Work package filtered event lists |
| `nva-results-list.html` | Research results cards from NVA data |
| `nva-result-card.html`, `nva-normalize-result-type.html`, `nva-order-result-types.html`, `nva-resolve-result-type.html`, `nva-result-contributor-line.html`, `nva-results-expand-script.html`, `nva-person-result-visible.html` | The result rendering system |
| `person-selected-works.html` | Selected works on a person page |
| `page-about.html` | The "About the page" footer. See [[Page Metadata]] |
| `ai-colophon-commits.html` | Commit statistics on the AI colophon |
| `board_meetings.html`, `council_meetings.html` | Meeting lists |
| `lang-switcher.html` | Language drop-down, driven by `_data/languages.yml` |
| `lab-meta.html` | The lab header line. See [[Lab]] |
| `heritage.html` | An object from a heritage collection. See [[Lab]] |
| `photo-carousel.html` | A rotating photo gallery. See [[Adding Images]] |
| `freesound.html` | A sound from Freesound |
| `nynorsk-note.html` | The notice on generated Nynorsk pages |
| `audience-switcher.html`, `stretch.html` | Adaptive content. See [[Adaptive Content]] |
| `gallery-list.html`, `soundscape.html`, `research-pulse.html` | See [[Site Features]] |
| `institution-map.html` | Map of partner institutions |
| `wp-directory-list.html`, `related-projects.html`, `pick-thumb.html` | Listing helpers |
| `breadcrumbs.html` | The trail at the top of a page. See [[Site Features]] |
| `member-posts.html`, `exposition-list.html` | Posts from a member's own feed, Research Catalogue expositions |
| `youtube.html` | A video that loads on a press |
| `glossary-copy-link.html` | The copy-link button on a glossary entry |

## Data files (`site/_data/`)

| File | Content |
| --- | --- |
| `translations.yml` | Interface strings (`en`, `nb`) |
| `glossary.yml` | Glossary terms, shared with stretchtext |
| `audiences.yml` | Reading levels for adaptive content |
| `mishmash_results.yml` | MishMash publications from NVA (nightly sync) |
| `result_type_normalize.yml`, `result_type_order.yml` | Result type handling |
| `partner_events.yml`, `partner_news.yml` | Partner events and news, added by hand or through the issue forms; titles, descriptions and pictures filled from the partners' pages |
| `partners.yml` | The partner list, maintained by hand |
| `work_packages.yml` | Work package metadata and leader membership |
| `tag_groups.yml`, `tag_list.yml`, `tag_clustering.yml` | Research tag grouping |
| `institution_locations.yml` | Map coordinates for institutions |
| `wikidata_institutions.yml` | Institution facts pulled from Wikidata |
| `gallery.yml` | Curated gallery entries |
| `ui_themes.yml` | Alternative UI themes listed at `/ui/`, including `bubbles`, the earlier look |
| `centre.yml` | Canonical facts about the centre, for `/about/facts/` and `data/centre.json` |
| `centre_funding.yml` | The centre's grant, generated nightly from the Research Council's project database |
| `career_stages.yml` | Career stages for the Role filter on the search page |
| `terms.yml` | The everyday term list from Termportalen. See [[Terminology]] |
| `abbreviations.yml` | Abbreviations with their expansion in three languages. See [[Site Features]] |
| `compute_access.yml` | Computing access per institution, for `/internal/compute/` |
| `freesound.yml` | The Freesound sounds the lab uses |
| `member_posts.yml`, `research_catalogue.yml`, `results_openalex.yml` | Generated nightly: members' posts, expositions, open-access status |
| `ai_colophon.yml` | Generated AI contribution statistics |
| `page_about_defaults.yml` | Defaults for the "About the page" footer |
| `languages.yml` | The site's languages, in switch order. See [[Nynorsk]] |
| `nynorsk_glossary.yml` | Names and terms the Nynorsk translator must not touch |
| `generated_images.yml` | Generated images and their IPTC digital source type |
| `translations_nn.yml`, `language_share.yml`, `nynorsk_status.yml` | Generated at build; not in git |
| `page_git_meta.yml` | Last-edited dates, generated from Git history at deploy |

## CSS (`site/assets/css/`)

| File | Purpose |
| --- | --- |
| `brand.css` | Design tokens of the visual identity: colours, pairings, tints, fonts. See [[Visual Identity and Theming]] |
| `identity.css` | Header, wordmark, navigation, headings, links and the brand page, built from the tokens |
| `custom.css` | Site-wide components: footer, event lists, search, results cards, forms |
| `fonts.css` | Self-hosted web fonts (Inter, Raleway, Roboto Condensed) |
| `icons.css` | Icon definitions |
| `adaptive.css` | Adaptive content and stretchtext. See [[Adaptive Content]] |
| `people-network.css` | The D3 people network graph |
| `gallery.css`, `soundscape.css`, `pulse.css` | Gallery, soundscape and research pulse |
| `chat.css` | The chat prototype |
| `ui-gallery.css` | The student theme gallery at `/ui/` |
| `bubbles.css`, `compute.css`, `footprint.css`, `freesound-morph.css`, `kiosk.css`, `opening-segments.css`, `term-atlas.css` | Styles of single features and lab pages |

Styling belongs in these files. Layouts use classes, not inline styles. Colours and fonts come from the `--mm-*` tokens in `brand.css`, never hard-coded values. Logo files are in `site/assets/images/logo/`.

## Adaptive content

Pages with `adaptive: true` in front matter get the audience switcher and stretchtext support. Reading levels are defined in `site/_data/audiences.yml`; the assets are `adaptive.css`, `assets/js/adaptive.js`, and the `audience-switcher.html` / `stretch.html` includes. Authoring guide: [[Adaptive Content]].

## Alternative UI themes (`themes/`, repo root)

These are alternative frontends, built by student groups or used to try out a new look. Each `themes/<name>/` shadows files in `site/` at build time, driven by `scripts/ui` (list, new, serve, build, promote). Current themes are `bubbles` (the earlier bubbles look), `example`, `techy` and `sfa`.

The themes are published: the deploy workflow builds every theme it finds into `/ui/<name>/` and lists them at `/ui/`, using `site/_data/ui_themes.yml`. Internal pages are excluded from the previews. The main site at the root is unaffected by them until a theme is promoted with `./scripts/ui promote <name>`, which copies it into `site/` and saves the outgoing look as a theme.

Guide: [[Visual Identity and Theming]], [[Student Development]] and `themes/README.md` in the repository.

## Languages

The site has three versions: English (the source), Bokmål under `/no/`, written by hand, and Nynorsk under `/nn/`, generated from the Bokmål pages at every build. `site/_data/languages.yml` lists them in switch order with each language's code, label, own name, path prefix and front page; the layout computes every page's versions from that list, so the drop-down switch, the `hreflang` links and the section colours follow it. Adding a language means one row, a folder of pages and a strings file. See [[Nynorsk]] for how the mirror is made and reviewed, and `/about/languages/` for the measured share of each language.

## People network

`site/lab/people-network/index.html` renders an interactive D3 graph of researchers connected by shared institutions, tags, or work packages.

- Connection modes: institutions, tags, work packages (from `site/_data/work_packages.yml`)
- Role filters: Board, Council, Members (`Member` role), WP Leaders (slugs in `work_packages.yml`)
- Tag display groups: `site/_data/tag_groups.yml`
- Styles: `site/assets/css/people-network.css`

## How this page has developed

- 13 September 2026: the main look became the MishMash visual identity; the earlier look is kept as the `bubbles` theme.
- 26 September 2026: the tree and the tables caught up with the repository (people redirect, root files, the includes and data files added in September).
- 6 November 2026: `AGENTS.md`, the Copilot instructions, `.pa11yci.themes.json`, four data files and the feature stylesheets were added to the tree and the tables.
