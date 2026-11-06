The site deploys automatically to GitHub Pages when changes merge to `main`.

## Workflows (`.github/workflows/`)

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `pages.yml` | Push to `main`, manual | Builds the site and the theme previews, deploys to GitHub Pages |
| `web-tests.yml` | Pull request, push to `main`, manual | Eleven quality checks, seven blocking |
| `enrich-directory-people.yml` | Daily 05:00 UTC, manual | Nightly data sync; may commit to `main` |

## Build and deploy (`pages.yml`)

On every push to `main`:

1. Check out the repository with full history, which the next step needs
2. `scripts/generate_page_git_meta.py`: write last-edited dates for every content file into `site/_data/page_git_meta.yml`. See [[Page Metadata]]
3. `scripts/generate_ai_colophon_stats.py`: regenerate the AI contribution statistics
4. `scripts/build_knowledge_base.py`: rebuild the chat knowledge base
5. Install Apertium, then in one step: `build_nynorsk.py` (the Nynorsk mirror), `measure_languages.py` (the language share), `build_open_data.py` (the JSON and CSV at `/data/`) and `build_avif.py` (AVIF variants of large photographs). See [[Nynorsk]]
6. `bundle exec jekyll build --trace`: build `site/` into `_site/`
7. `scripts/subset_fonts.py`: cut the font files in the build down to the characters the site uses
8. After the Node setup, `node scripts/build_embeddings.mjs` embeds the search index for the on-device [semantic search](https://mishmash.no/lab/semantic-search/); the model is cached between runs. Then `scripts/measure_page_weight.mjs` weighs a set of pages in a headless browser and estimates the carbon per visit, written to `/data/page-weight.json` and shown on the AI colophon
9. Build every student UI theme into `_site/ui/<name>/`, stripping internal pages and the CNAME from each preview
10. Upload and deploy to GitHub Pages, live at [mishmash.no](https://mishmash.no) via `CNAME`

Deployment retries twice with a pause, because GitHub Pages intermittently fails while syncing files. A first attempt showing as failed is not necessarily a problem.

`_site/` is gitignored and never committed.

## Quality checks (`web-tests.yml`)

Named "Web Quality Checks". Eleven jobs, seven of them blocking:

| Job | Blocking | What it does |
| --- | --- | --- |
| Validate directory data | Yes | `validate_directory.py`, a provenance check on generated images, the dash and Liquid checks (`check_dashes.py`, `check_liquid_conditions.py`), the terminology record (`check_terminology.py`), the alternative text on event pictures (`check_event_alt.py`), the UTC offsets of event times (`check_event_offsets.py`) and the script unit tests, plus a non-blocking readability report (`check_readability.py --strict`) |
| Build static site | Yes | Apertium is installed and `build_nynorsk.py --check-glossary --check-terms` generates the Nynorsk mirror and fails on an idle glossary rule or a listed term that does not come out in its listed Nynorsk form; then `measure_languages.py`, `build_open_data.py`, `build_avif.py` and `jekyll build --trace`, then `check_event_jsonld.py` on the built event pages |
| Check links in generated HTML | Yes | htmlproofer, internal links only |
| Validate HTML (Nu) | Yes | Nu HTML checker over `_site` |
| Accessibility scan (Pa11y) | Yes | pa11y-ci with the axe-core and HTML CodeSniffer engines against the pages listed in `.pa11yci.json`, in all three languages, at the `WCAG2AAA` standard; any error fails |
| External link audit (non-blocking) | No | htmlproofer against external links, with an ignore list |
| Student themes (non-blocking) | No | Builds the theme previews, scans each theme's front and about pages for accessibility, reports how far the main site is from AAA (`measure_aaa.mjs`), requires AAA of a theme that declares `wcag_target: AAA`, and compares the front pages with `tests/visual/baselines/theme-*.png` |
| Menus, abbreviations and contrast | Yes | `tests/visual/menus.spec.js` dismisses the header menus with Escape and with a press elsewhere, `abbreviations.spec.js` unfolds an abbreviation once in the page's language, and `check_contrast.mjs` measures the colours in the states a page scan cannot reach at 7:1, its default level AAA |
| Ask MishMash finds the right pages | Yes | Rebuilds the knowledge base and scores the retrieval with `eval_chat_retrieval.mjs --min 0.9` |
| Visual regression (non-blocking) | No | Playwright screenshots of seven stable pages compared with `tests/visual/baselines`; report and diffs kept as an artifact |
| Lighthouse (non-blocking) | No | Performance, accessibility, best-practice and SEO scores on four pages; reports kept as a workflow artifact |

The blocking jobs show a red cross on a pull request. `main` has no required checks or reviews, so nothing stops a merge or a direct push; the cross is the signal. They do not block a direct push to `main`, because `pages.yml` deploys independently of them. That asymmetry is the reason to use [[Branches and Pull Requests]] for anything substantial.

## Nightly directory sync

`enrich-directory-people.yml` runs daily at 05:00 UTC:

1. Enrich people: `enrich_directory_from_nva.py` refreshes profiles from NVA and ORCID
2. Sync results: `sync_results_from_nva.py` updates `site/_data/mishmash_results.yml`, then `enrich_results_from_openalex.py` adds open-access status (non-blocking)
3. Expositions and posts: `sync_research_catalogue.py` and `fetch_member_feeds.py`
4. Resolve Wikidata: `sync_wikidata.py` fills `urls.wikidata` and pulls institution facts (non-blocking)
5. Fetch the grant: `fetch_centre_funding.py` writes the centre's grant from the Research Council's project database to `site/_data/centre_funding.yml` (non-blocking)
6. Fix reciprocity: `sync_directory_reciprocity.py` repairs bidirectional cross-links
7. Merge tags: `merge_tags.py` applies `config/tag_merge_map.yml`
8. Generate artwork: `generate_daily_bubbles.py` regenerates the daily bubble images
9. Mark provenance: `image_provenance.py --mark` refreshes the IPTC markers on generated images
10. Build thumbnails: `build_thumbnails.py` for the listings, then `build_partner_thumbnails.py` for the partner pictures
11. Validate: `validate_directory.py` checks directory integrity
12. Commit and push to `main` if anything changed, under `site/_directory`, `site/_data`, `site/_events` and the portrait, thumbnail, partner-thumbnail, daily-bubble and exposition image folders; the job refuses to push anything outside those paths
13. Start the deploy (`pages.yml`) by a dispatch, since a push made with the workflow's own token starts no other workflow; the quality checks do not run on the sync commit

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

## How this page has developed

- 6 November 2026: the accessibility scan and the contrast check moved to level AAA, and the grant lookup was added to the list of nightly steps.
- 4 November 2026: the sync began to start the deploy itself; before, its commits reached the site only with the next push by a person.
- 26 September 2026: the menu, abbreviation and contrast tests moved out of the theme job into a blocking job of their own, and the nightly commit step began to stage the thumbnail folders it builds.
