Day-to-day maintenance runbook for mishmash.no. This page assumes you work locally and know the stack.

If you are new, start at [[Start Here]] instead. For getting the site running on your own machine, see [[Running the Site Locally]].

## Stack

| Component | Details |
| --- | --- |
| Generator | Jekyll 4.x, Cayman remote theme |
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

python3 -m venv venv && source venv/bin/activate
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
| People | `site/_directory/people/` (~170 entries) |
| Institutions | `site/_directory/institutions/` (40 entries) |
| Projects | `site/_directory/projects/` (38 entries) |
| Vacancies | `site/vacancies/index.md` |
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

The directory validator prints errors (fix before merge) and warnings (deprecated roles, missing NVA/ORCID, path-style slug lists, WP leader role mismatches).

Optional accessibility (matches CI):

```bash
python3 -m http.server 4000 --directory _site &
npx --yes wait-on@7 http://127.0.0.1:4000/
npx --yes pa11y-ci@4 --config .pa11yci.json
npx playwright test -c tests/visual/playwright.config.js tests/visual/menus.spec.js
node scripts/check_contrast.mjs
python3 scripts/check_event_alt.py
```

Pa11y loads a page and looks at what arrives, so it never sees the skip link,
which exists only while focused, an unopened menu, or a search result drawn
after a query. An audit by the UiO web team on 24 September 2026 found three
contrast failures in exactly those places, which is why the last three commands
exist. `check_contrast.mjs` opens each state in a browser and measures the
colours it paints, `menus.spec.js` drives the header menus with a keyboard and
a pointer, and `check_event_alt.py` holds every picture of a person on an event
page to a name that is in the directory or written on the page. All three run in
the workflow and all three block.

To see how far the site is from AAA, `node scripts/measure_aaa.mjs` reports contrast at 7:1, targets under 44 pixels and lines over 80 characters; `check_contrast.mjs --level AAA` does the same for the states alone. On the main site neither blocks, and the figures and what they mean are on issue #76. A theme whose `_config.yml` declares `wcag_target: AAA` is measured with `--fail` in the theme job, so a theme that claims AAA has to reach it.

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
2. `sync_results_from_nva.py`: update `mishmash_results.yml`
3. `sync_wikidata.py`: resolve Wikidata identifiers and institution facts
4. `sync_directory_reciprocity.py`: fix bidirectional cross-links
5. `merge_tags.py`: apply `config/tag_merge_map.yml`
6. `generate_daily_bubbles.py`: regenerate the daily bubble artwork
7. `validate_directory.py`: sanity check
8. Commit and push to `main` if anything changed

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
- Never commit `config/nva-credentials*.json` or `venv/`
- NVA sync overwrites `tags` on profiles with `urls.nva`: tag merge runs nightly to normalise variants

## More detail

- Repo: [CONTRIBUTING.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/CONTRIBUTING.md)
- Scripts: [scripts/README.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/scripts/README.md)
- [[Directory]], [[Tags and Keywords]], [[Scripts and Automation]], [[Deployment]], [[Site Features]]
