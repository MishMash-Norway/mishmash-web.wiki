This page is the day-to-day maintenance runbook for mishmash.no. It assumes you work locally and know the stack.

If you are new, start at [[Start Here]] instead. For getting the site running on your own machine, see [[Running the Site Locally]].

## Stack

| Component | Details |
| --- | --- |
| Generator | Jekyll 3.10 through the `github-pages` gem, Cayman remote theme |
| Source | `site/` (see `_config.yml` `source: site`) |
| Hosting | GitHub Pages → [mishmash.no](https://mishmash.no) |
| CI | `.github/workflows/web-tests.yml` |
| Deploy | `.github/workflows/pages.yml` on push to `main` |
| Nightly sync | `.github/workflows/enrich-directory-people.yml` |

## Local setup

```bash
bundle install
bundle exec jekyll serve --livereload
# → http://127.0.0.1:4000

python3 -m venv .venv && source .venv/bin/activate
pip install -r scripts/requirements.txt
```

Full instructions, including installing Ruby: [[Running the Site Locally]].

## Content map

| What | Where |
| --- | --- |
| Front page | `site/index.md`, `site/no/index.md` |
| About & organisation | `site/about/`, `site/no/about/` |
| Work packages | `site/wp1/` … `site/wp7/`, `site/internal/wp*/` |
| Events | `site/_events/` |
| News | `site/_news/` |
| People | `site/_directory/people/` |
| Institutions | `site/_directory/institutions/` |
| Projects | `site/_directory/projects/` (counts: see [[Directory]]) |
| Vacancies | `site/vacancies/index.md` |
| FAQ | `site/faq/index.md`, `site/no/faq/index.md` |
| Board meeting documents | `site/no/about/organisation/board/meetings/YYYY-MM-DD/index.md`, in Bokmål only |
| Results data | `site/_data/mishmash_results.yml` |
| WP leader list | `site/_data/work_packages.yml` |
| UI strings | `site/_data/translations.yml` |
| Layouts & CSS | `site/_layouts/`, `site/_includes/`, `site/assets/css/` |

## Routine checklist

1. Pull `main`, since the nightly sync commits to it
2. Branch from `main`
3. Edit the right collection or data file
4. Build and validate locally
5. Open a pull request, wait for Web Quality Checks
6. Merge and confirm the Pages deployment

Small text fixes can go straight to `main`; the checks do not gate a direct push. See [[Branches and Pull Requests]].

## Local quality checks

```bash
bundle exec jekyll build --trace
bundle exec htmlproofer ./_site --disable-external --no-enforce-https
python3 scripts/validate_directory.py
```

The full sequence, mirroring the blocking jobs in CI, is `build_and_ci.local_ci_sequence` in [CONTENT_HANDOVER.yml](https://github.com/MishMash-Norway/mishmash-web/blob/main/CONTENT_HANDOVER.yml).

The directory validator prints errors (fix before merge) and warnings (deprecated roles, missing NVA/ORCID, path-style slug lists, WP leader role mismatches).

Optional accessibility (matches CI):

```bash
python3 -m http.server 4000 --directory _site &
npx --yes wait-on@7 http://127.0.0.1:4000/
npx --yes pa11y-ci@4 --config .pa11yci.json
npx playwright test -c tests/visual/playwright.config.js tests/visual/menus.spec.js
npx playwright test -c tests/visual/playwright.config.js tests/visual/abbreviations.spec.js
node scripts/check_contrast.mjs
python3 scripts/check_event_alt.py
```

Pa11y runs at the `WCAG2AAA` standard, in `.pa11yci.json` and `.pa11yci.themes.json` alike. The legal baseline is WCAG 2.1 level AA, and the [accessibility statement](https://mishmash.no/accessibility/) says both.

Pa11y loads a page and looks at what arrives, so it never sees the skip link,
which exists only while focused, an unopened menu, or a search result drawn
after a query. The last four commands measure those states.
`check_contrast.mjs` opens each state in a browser and measures the colours it
paints, `menus.spec.js` drives the header menus with a keyboard and a pointer,
`abbreviations.spec.js` unfolds an abbreviation, and `check_event_alt.py` holds
every picture of a person on an event page to a name that is in the directory
or written on the page. All four run in the workflow and all four block: the
event check in the directory job, the other three in the job named Menus,
abbreviations and contrast.

`check_contrast.mjs` measures at level AAA by default, 7:1 for text and 4.5:1 for large text; `--level AA` measures at the legal baseline, 4.5:1 and 3:1. To see how far the site is from AAA on the criteria beyond contrast, `node scripts/measure_aaa.mjs` reports contrast at 7:1, targets under 44 pixels and lines over 80 characters. On the main site CI runs it with `--fail --target-min 24` in the Menus, abbreviations and contrast job: contrast at 7:1, lines of running text at most 80 characters (a `max-width: 80ch` in `custom.css`) and targets outside running text at least 24 by 24 pixels block, while targets under the 44 pixels of AAA are reported only. Issue #76 holds the figures. A theme whose `_config.yml` declares `wcag_target: AAA` is measured with `--fail` in the theme job, so a theme that claims AAA has to reach it.

## After changing the look

The visual regression check compares seven pages with the screenshots in `tests/visual/baselines`. After an intended change to layouts or CSS, refresh them from a local build and commit the new images with the change:

```bash
npm ci && npx playwright install chromium
python3 -m http.server 4000 --directory _site &
npm run visual:update
```

`npm run visual` runs the comparison without updating. The student themes have their own spec: build the previews as `pages.yml` does, then `npm run visual:themes` or `npm run visual:themes:update`. The pages and the masks are listed in `tests/visual/visual.spec.js`.

## After NVA sync

The nightly workflow (05:00 UTC) runs in order:

1. `enrich_directory_from_nva.py`: refresh people from NVA and ORCID
2. `sync_results_from_nva.py`: update `mishmash_results.yml`, then `enrich_results_from_openalex.py` for open-access status
3. `sync_research_catalogue.py` and `fetch_member_feeds.py`: expositions and members' posts
4. `sync_wikidata.py`: resolve Wikidata identifiers and institution facts
5. `fetch_centre_funding.py`: the centre's grant from the Research Council's project database
6. `sync_directory_reciprocity.py`: fix bidirectional cross-links
7. `merge_tags.py`: apply `config/tag_merge_map.yml`
8. `generate_daily_bubbles.py`: regenerate the daily bubble artwork
9. `image_provenance.py --mark`, `build_thumbnails.py`, `build_partner_thumbnails.py`: provenance markers and thumbnails
10. `validate_directory.py`: sanity check
11. Commit and push to `main` if anything changed, then start the deploy with `gh workflow run pages.yml`, since a push with the workflow's own token starts no other workflow

To run the same steps locally:

```bash
python3 scripts/enrich_directory_from_nva.py --discover-nva --discover-nva-loose --max-works 10
python3 scripts/sync_results_from_nva.py
python3 scripts/sync_wikidata.py
python3 scripts/sync_directory_reciprocity.py
python3 scripts/merge_tags.py
python3 scripts/validate_directory.py
```

Audit tag variants before adding new merge mappings:

```bash
python3 scripts/merge_tags.py --report
python3 scripts/merge_tags.py --dry-run
```

## Directory conventions

New people come in through the participation form. The procedure, nine steps with the scripts in order and the things never to do, is `automation.people_import_from_the_form` in `CONTENT_HANDOVER.yml`; follow it rather than writing a new import.

- Use slug references in cross-link lists, not `/people/…` paths
- Use canonical roles, which are Title Case: `Member`, `Work Package Leader`, `Board Member`, and so on. See [[Directory]]
- WP leaders must appear in both `site/_data/work_packages.yml` and person `roles`

## Password-protected internal pages

Internal pages use `internal_password_hash` in the root `_config.yml`. The default password is recorded in a comment there.

Rotate password:

```bash
echo -n 'newpassword' | sha256sum
```

Replace the hash value and redeploy.

## Common pitfalls

- Use absolute asset paths (`/assets/...`) in shared includes
- `future: true` publishes future-dated events immediately
- Directory cross-links must be reciprocal; run `validate_directory.py`
- Do not hand-edit `mishmash_results.yml` unless you know why; use `sync_results_from_nva.py`
- Never commit credentials: `config/nva-credentials*.json` and `config/nettskjema-credentials.json` are git-ignored, and the only files tracked in `config/` are `README.md`, `tag_merge_map.yml` and the `*.example.json` files. `.venv/` is ignored too
- A page that should be built but not announced, such as a draft call, sets `sitemap: false` and `noindex: true`, is linked from nowhere, and opens with a bracketed note saying what is missing
- NVA sync overwrites `tags` on profiles with `urls.nva`: tag merge runs nightly to normalise variants

## More detail

- Repo: [CONTRIBUTING.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/CONTRIBUTING.md)
- Scripts: [scripts/README.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/scripts/README.md)
- [[Directory]], [[Tags and Keywords]], [[Scripts and Automation]], [[Deployment]], [[Site Features]]

## How this page has developed

- 24 September 2026: an audit by the UiO web team found three contrast failures in states the page scan cannot reach; `check_contrast.mjs`, `menus.spec.js` and `check_event_alt.py` were added.
- 26 September 2026: the stack row corrected from Jekyll 4 to the Jekyll 3 the `github-pages` gem pins, and the counts moved to [[Directory]].
- 6 November 2026: the accessibility scan and `check_contrast.mjs` moved to level AAA; the grant step, the deploy dispatch, the FAQ, the board meeting documents and unannounced pages were added.
