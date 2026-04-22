# Site Architecture

The MishMash website is a [Jekyll](https://jekyllrb.com/) static site hosted on GitHub Pages. It uses the [Cayman remote theme](https://github.com/pages-themes/cayman) with extensive custom CSS.

## Key configuration — `_config.yml`

```yaml
markdown: kramdown
remote_theme: pages-themes/cayman@v0.2.0
url: "https://mishmash.no"
timezone: Europe/Oslo
future: true   # publishes events with future dates
```

**Plugins:**
- `jekyll-remote-theme` — Cayman base theme
- `jekyll-feed` — generates RSS/Atom feeds for events and news
- `jekyll-redirect-from` — supports `redirect_from` in frontmatter

## Folder structure

```
mishmash-web/
├── _config.yml            # Jekyll configuration
├── _data/                 # YAML data files (translations, partner events)
├── _events/               # Events collection (Markdown files)
├── _includes/             # Reusable HTML snippets
├── _layouts/              # HTML templates
├── _news/                 # News collection (Markdown files)
├── _site/                 # Build output (generated, do not edit)
├── about/                 # About pages (description, organisation)
├── assets/css/            # Custom CSS and theme CSS
├── assets/images/         # Images
├── chat/                  # AI chat interface and knowledge base
├── directory/             # Directory collection (people, institutions, projects)
│   ├── people/            # One subfolder per person
│   └── institutions/      # One subfolder per institution
├── events/                # Events index, ICS calendar files
├── gallery/               # Photo galleries
├── internal/              # Password-protected pages
├── news/                  # News index
├── no/                    # Norwegian (Bokmål) language versions
├── people/                # Redirect → /about/description/#who
├── results/               # Results and publications
├── scripts/               # Python/Ruby utility scripts
├── search/                # Search UI (index.html) 
├── search.json            # Jekyll Liquid template for search index
├── wp1/ … wp7/            # Public work package pages
└── vendor/                # Ruby gem cache (do not edit)
```

## Jekyll collections

Three collections are declared in `_config.yml`:

| Collection | Source folder | Output URL |
|---|---|---|
| `events` | `_events/` | `/events/{title}/` |
| `news` | `_news/` | `/news/{title}/` |
| `directory` | `directory/` | `/directory/{path}/` |

## Layouts (`_layouts/`)

| File | Purpose |
|---|---|
| `default.html` | Base layout — header, navigation, footer, lang switcher, SEO tags. All other layouts inherit from this. |
| `page.html` | Simple content wrapper (`.page` + `.container` divs). Used for WP pages, about pages. |
| `event.html` | Extends `default`. Renders event metadata (date, end date, location) and generates iCalendar data. |
| `internal.html` | Password-gated layout using client-side SHA-256 authentication. Content hidden until correct password entered. |
| `meeting.html` | Extends `default`. Displays meeting metadata (title, date, start/end times, location). |

## Includes (`_includes/`)

| File | Purpose |
|---|---|
| `events_front_page.html` | Shows the next 3 upcoming events with image, date, location, and description. |
| `news_front_page.html` | Shows recent news items (configurable limit). |
| `partner_events_front_page.html` | Shows events sourced from partner institutions. |
| `events_wp_pages.html` | Filters and lists events for a specific WP. |
| `board_meetings.html` | Lists board meeting pages. |
| `council_meetings.html` | Lists council meeting pages. |
| `lang-switcher.html` | Language selector (English ↔ Norwegian). Auto-detects if a Norwegian page exists. |

## CSS (`assets/css/`)

| File | Purpose |
|---|---|
| `custom.css` | MishMash brand styles: colours (`#A7A1F4` purple, `#C1F7AE` green, `#363644` text), fonts (Inter + Raleway), footer, header gradient, search badge colours. |
| `style.css` | Cayman theme CSS (loaded remotely). |
| `icons.css` | Icon definitions. |

## Multilingual support

- Default language: English (`en`)
- Norwegian Bokmål pages in `no/` (e.g. `no/index.md`)
- UI strings stored in `_data/translations.yml` keyed by language code
- Language switcher in every layout via `lang-switcher.html`

## Data files (`_data/`)

| File | Content |
|---|---|
| `translations.yml` | All UI strings in `en` and `nb` |
| `partner_events.yml` | Externally sourced AI events from partner institutions |
| `other_events.yml` | Additional external events |
