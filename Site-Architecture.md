The MishMash website is a [Jekyll](https://jekyllrb.com/) static site hosted on GitHub Pages. It uses the [Cayman remote theme](https://github.com/pages-themes/cayman) with extensive custom CSS.

## Repository layout

Jekyll is configured with `source: site` in the root `_config.yml`. The repo is split:

```
mishmash-web/
├── _config.yml              # Jekyll config (points source at site/)
├── Gemfile                  # Ruby dependencies
├── .github/workflows/       # CI, deploy, nightly sync
├── config/                  # Local credentials, tag_merge_map.yml
├── scripts/                 # Python automation and the ui theme switcher
├── themes/                  # Student UI themes, published at /ui/<name>/
└── site/                    # ← all published site content
    ├── _data/               # YAML data (translations, results, glossary, …)
    ├── _directory/          # people, institutions, projects collection
    ├── _events/             # events collection
    ├── _news/               # news collection
    ├── _includes/           # reusable HTML snippets
    ├── _layouts/            # page templates
    ├── about/               # about & organisation pages
    ├── accessibility/       # accessibility statement
    ├── assets/              # CSS, JS, images, portraits, logos
    ├── chat/                # in-browser chat prototype + knowledge.json
    ├── events/              # events index, ICS calendar
    ├── faq/                 # frequently asked questions
    ├── gallery/             # gallery, bubbles, soundscape
    ├── images/              # institution images
    ├── internal/            # password-protected pages
    ├── news/                # news index, partner news
    ├── no/                  # Norwegian pages
    ├── people/network/      # interactive people network graph
    ├── privacy/             # privacy statement
    ├── results/             # results list and research pulse
    ├── search/              # search interface
    ├── ui/                  # student theme gallery
    ├── vacancies/
    ├── wp1/ … wp7/          # work package pages
    ├── 404.html
    ├── CNAME
    ├── index.md             # front page
    ├── robots.txt
    └── search.json          # Liquid template → search index
```

Build output goes to `_site/` at the repo root (gitignored).

## Key configuration — `_config.yml`

```yaml
source: site
destination: _site
include: [CNAME]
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

- `jekyll-remote-theme` — the Cayman base theme
- `jekyll-feed` — RSS and Atom feeds for news and events
- `jekyll-redirect-from` — supports `redirect_from` in frontmatter
- `jekyll-sitemap` — generates `sitemap.xml`, with internal pages excluded
- `jekyll-seo-tag` — page metadata for search engines and link previews

The `defaults` block sets layouts per directory collection, so person, institution and project entries need no `layout` field of their own. It also marks everything under `no/` as an automatic translation, and keeps internal pages out of the sitemap.

## Jekyll collections

| Collection | Source folder | Output URL |
| --- | --- | --- |
| `events` | `site/_events/` | `/events/:title/` |
| `news` | `site/_news/` | `/news/:title/` |
| `directory` | `site/_directory/` | `/:path/` (overridden per entry) |

Directory entries set explicit permalinks, e.g. `/people/{slug}/`, `/institutions/{slug}/`, `/projects/{slug}/`.

## Layouts (`site/_layouts/`)

| File | Purpose |
| --- | --- |
| `default.html` | Base layout — header, navigation, footer, language switcher, SEO |
| `page.html` | Simple content wrapper for about/WP/institution pages |
| `person.html` | Person profile with affiliations, tags, publications |
| `event.html` | Event metadata, iCalendar generation |
| `internal.html` | Password-gated pages (client-side SHA-256) |
| `meeting.html` | Board/council meeting pages |

## Includes (`site/_includes/`)

Around thirty reusable snippets. The ones you are most likely to meet:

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
| `lang-switcher.html` | English ↔ Norwegian switcher |
| `audience-switcher.html`, `stretch.html` | Adaptive content. See [[Adaptive Content]] |
| `gallery-list.html`, `soundscape.html`, `research-pulse.html` | See [[Site Features]] |
| `institution-map.html` | Map of partner institutions |
| `wp-directory-list.html`, `related-projects.html`, `pick-thumb.html`, `page-about.html` | Listing helpers |

## Data files (`site/_data/`)

| File | Content |
| --- | --- |
| `translations.yml` | Interface strings (`en`, `nb`) |
| `glossary.yml` | Glossary terms, shared with stretchtext |
| `audiences.yml` | Reading levels for adaptive content |
| `mishmash_results.yml` | MishMash publications from NVA (nightly sync) |
| `result_type_normalize.yml`, `result_type_order.yml` | Result type handling |
| `partner_events.yml`, `partner_news.yml` | Fetched from partner sites |
| `partners.yml` | The partner list, maintained by hand |
| `work_packages.yml` | Work package metadata and leader membership |
| `tag_groups.yml`, `tag_list.yml`, `tag_clustering.yml` | Research tag grouping |
| `institution_locations.yml` | Map coordinates for institutions |
| `wikidata_institutions.yml` | Institution facts pulled from Wikidata |
| `gallery.yml` | Curated gallery entries |
| `ui_themes.yml` | Alternative UI themes listed at `/ui/`, including `bubbles`, the pre-2026 look |
| `ai_colophon.yml` | Generated AI contribution statistics |
| `page_about_defaults.yml` | Defaults for the "About the page" footer |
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

Styling belongs in these files. Layouts use classes, not inline styles. Colours and fonts come from the `--mm-*` tokens in `brand.css`, never hard-coded values. Logo files are in `site/assets/images/logo/`.

## Adaptive content

Pages with `adaptive: true` in front matter get the audience switcher and stretchtext support. Reading levels are defined in `site/_data/audiences.yml`; the assets are `adaptive.css`, `assets/js/adaptive.js`, and the `audience-switcher.html` / `stretch.html` includes. Authoring guide: [[Adaptive Content]].

## Alternative UI themes (`themes/`, repo root)

Alternative frontends, built by student groups or used to try out a new look. Each `themes/<name>/` shadows files in `site/` at build time, driven by `scripts/ui` (list, new, serve, build, promote). Current themes are `bubbles` (the look the site had until September 2026), `example`, `techy`, `artsy` and `sfa`.

These are published. The deploy workflow builds every theme it finds into `/ui/<name>/` and lists them at `/ui/`, using `site/_data/ui_themes.yml`. Internal pages are excluded from the previews. The main site at the root is unaffected by them until a theme is promoted with `./scripts/ui promote <name>`, which copies it into `site/` and saves the outgoing look as a theme.

Guide: [[Visual Identity and Theming]], [[Student Development]] and `themes/README.md` in the repository.

## Multilingual support

- Default: English (`en`)
- Norwegian: `site/no/` (e.g. `site/no/about/description/index.md`)
- Set `lang: nb` in Norwegian front matter
- Link EN ↔ NO with `translation_url`
- Prefer absolute asset paths (`/assets/...`) in shared includes

## People network

`site/people/network/index.html` renders an interactive D3 graph of researchers connected by shared institutions, tags, or work packages.

- Connection modes: institutions, tags, work packages (from `site/_data/work_packages.yml`)
- Role filters: Board, Council, Members (`Member` role), WP Leaders (slugs in `work_packages.yml`)
- Tag display groups: `site/_data/tag_groups.yml`
- Styles: `site/assets/css/people-network.css`
