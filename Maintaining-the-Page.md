# Maintaining the Page

Day-to-day maintenance runbook for mishmash.no.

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
| Projects | `site/_directory/projects/` |
| Vacancies | `site/vacancies/index.md` |
| Results data | `site/_data/mishmash_results.yml` |
| UI strings | `site/_data/translations.yml` |
| Layouts & CSS | `site/_layouts/`, `site/_includes/`, `site/assets/css/` |

## Routine checklist

1. Branch from `main`
2. Edit the right collection or data file
3. Build and validate locally
4. Open PR, wait for **Web Quality Checks**
5. Merge and confirm Pages deployment

## Local quality checks

```bash
bundle exec jekyll build --trace
bundle exec htmlproofer ./_site --disable-external --no-enforce-https
python3 scripts/validate_directory.py
```

Optional accessibility (matches CI):

```bash
python3 -m http.server 4000 --directory _site &
npx --yes wait-on@7 http://127.0.0.1:4000/
npx --yes pa11y-ci@3 --config .pa11yci.json
```

## After NVA sync

The nightly workflow may reintroduce tag spelling variants. Audit and merge:

```bash
python3 scripts/merge_tags.py --report
python3 scripts/merge_tags.py --dry-run
```

## Password-protected internal pages

Internal WP pages use `internal_password_hash` in root `_config.yml`.

Rotate password:

```bash
echo -n 'newpassword' | sha256sum
```

Replace the hash value and redeploy.

## Common pitfalls

- Use absolute asset paths (`/assets/...`) in shared includes
- `future: true` publishes future-dated events immediately
- Directory cross-links must be reciprocal — run `validate_directory.py`
- Do not hand-edit `mishmash_results.yml` unless you know why; use `sync_results_from_nva.py`
- Never commit `config/nva-credentials*.json` or `venv/`

## More detail

- Repo: [CONTRIBUTING.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/CONTRIBUTING.md)
- Scripts: [scripts/README.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/scripts/README.md)
- [[Directory]], [[Tags and Keywords]], [[Scripts and Automation]]
