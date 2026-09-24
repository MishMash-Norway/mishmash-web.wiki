The site deploys automatically to GitHub Pages when changes merge to `main`.

## Workflows (`.github/workflows/`)

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `pages.yml` | Push to `main`, manual | Builds the site and the theme previews, deploys to GitHub Pages |
| `web-tests.yml` | Pull request, push to `main`, manual | Nine quality checks, four blocking |
| `enrich-directory-people.yml` | Daily 05:00 UTC, manual | Nightly data sync; may commit to `main` |

## Build and deploy (`pages.yml`)

On every push to `main`:

1. Check out the repository with full history, which the next step needs
2. `scripts/generate_page_git_meta.py`: write last-edited dates for every content file into `site/_data/page_git_meta.yml`. See [[Page Metadata]]
3. `scripts/generate_ai_colophon_stats.py`: regenerate the AI contribution statistics
4. `scripts/build_knowledge_base.py`: rebuild the chat knowledge base
5. Install Apertium, then in one step: `build_nynorsk.py` (the Nynorsk mirror), `measure_languages.py` (the language share), `build_open_data.py` (the JSON and CSV at `/data/`) and `build_avif.py` (AVIF variants of large photographs). See [[Nynorsk]]
6. `bundle exec jekyll build --trace`: build `site/` into `_site/`
7. `scripts/subset_fonts.py`: cut the font files in the build down to the characters the site uses. Later, after the Node setup, `scripts/measure_page_weight.mjs` weighs a set of pages in a headless browser and estimates the carbon per visit, written to `/data/page-weight.json` and shown on the AI colophon
8. `node scripts/build_embeddings.mjs`: embed the search index for the on-device [semantic search](https://mishmash.no/lab/semantic-search/); the model is cached between runs
9. Build every student UI theme into `_site/ui/<name>/`, stripping internal pages and the CNAME from each preview
10. Upload and deploy to GitHub Pages, live at [mishmash.no](https://mishmash.no) via `CNAME`

Deployment retries twice with a pause, because GitHub Pages intermittently fails while syncing files. A first attempt showing as failed is not necessarily a problem.

`_site/` is gitignored and never committed.

## Quality checks (`web-tests.yml`)

Named "Web Quality Checks". Nine jobs, four of them blocking:

| Job | Blocking | What it does |
| --- | --- | --- |
| Validate directory data | Yes | `validate_directory.py`, the script unit tests, a provenance check on generated images, the terminology record (`check_terminology.py`) and the alternative text on event pictures (`check_event_alt.py`), plus a non-blocking readability report (`check_readability.py --strict`) |
| Build static site | Yes | Apertium is installed and `build_nynorsk.py` generates the Nynorsk mirror, then `jekyll build --trace` |
| Check links in generated HTML | Yes | htmlproofer, internal links only |
| Validate HTML (Nu) | Yes | Nu HTML checker over `_site` |
| Accessibility scan (Pa11y) | Yes | pa11y-ci with the axe-core and HTML CodeSniffer engines against the pages listed in `.pa11yci.json`, in both languages; any error fails |
| External link audit | No | htmlproofer against external links, with an ignore list |
| Student themes | No | Builds the theme previews, scans each theme's front and about pages for accessibility, and compares the front pages with `tests/visual/baselines/theme-*.png` |
| Menus and contrast | Yes | `tests/visual/menus.spec.js` dismisses the header menus with Escape and with a press elsewhere, and `check_contrast.mjs` measures the colours in the states a page scan cannot reach |
| Visual regression | No | Playwright screenshots of seven stable pages compared with `tests/visual/baselines`; report and diffs kept as an artifact |
| Lighthouse | No | Performance, accessibility, best-practice and SEO scores on four pages; reports kept as a workflow artifact |

These block a pull request from merging cleanly. They do not block a direct push to `main`, because `pages.yml` deploys independently of them. That asymmetry is the reason to use [[Branches and Pull Requests]] for anything substantial.

## Nightly directory sync

`enrich-directory-people.yml` runs daily at 05:00 UTC:

1. Enrich people: `enrich_directory_from_nva.py` refreshes profiles from NVA and ORCID
2. Sync results: `sync_results_from_nva.py` updates `site/_data/mishmash_results.yml`
3. Resolve Wikidata: `sync_wikidata.py` fills `urls.wikidata` and pulls institution facts
4. Fix reciprocity: `sync_directory_reciprocity.py` repairs bidirectional cross-links
5. Merge tags: `merge_tags.py` applies `config/tag_merge_map.yml`
6. Sync Zenodo: `sync_results_from_zenodo.py` collects deposits from the MishMash community and the grant
7. Generate artwork: `generate_daily_bubbles.py` regenerates the daily bubble images, with their provenance marker
8. Mark provenance: `image_provenance.py --mark` refreshes the IPTC markers on generated images
9. Build thumbnails: `build_thumbnails.py` makes the square WebP thumbnails for listings
10. Validate: `validate_directory.py` checks directory integrity
11. Commit and push to `main` if anything changed

This workflow pushes directly to `main` without a pull request. Pull before starting work if you rely on up-to-date directory data.

Requires repository secrets: `NVA_CLIENT_ID`, `NVA_CLIENT_SECRET`.

## Local development

```bash
bundle install
bundle exec jekyll serve --livereload   # http://127.0.0.1:4000
bundle exec jekyll build --trace        # output to _site/
```

Full instructions: [[Running the Site Locally]].

## Notes

- `future: true`: future-dated events and news are published immediately
- `timezone: Europe/Oslo`: event dates use Oslo offset in front matter
- `vendor/` contains gem cache; do not edit

## Publishing a change

Committing to `main`, from the browser or from your machine, publishes within two to three minutes. See [[Your First Edit]].

For anything larger than a small text fix, branch instead so the quality checks run before publication. See [[Branches and Pull Requests]].
