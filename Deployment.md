# Deployment

The site deploys automatically to GitHub Pages when changes merge to `main`.

## Workflows (`.github/workflows/`)

| Workflow | Trigger | What it does |
| --- | --- | --- |
| `pages.yml` | Push to `main`, manual | Builds Jekyll (`source: site`) and deploys to GitHub Pages |
| `web-tests.yml` | PR, push to `main`, manual | Build, internal links, HTML validation, Pa11y accessibility |
| `enrich-directory-people.yml` | Daily schedule, manual | NVA/ORCID people sync + results sync; may commit to `main` |

## Build process

1. Push to `main` triggers `pages.yml`
2. GitHub Actions installs Ruby gems (Jekyll, plugins)
3. Jekyll builds `site/` into `_site/`
4. Output deploys to GitHub Pages
5. Live at [https://mishmash.no](https://mishmash.no) (via `CNAME`)

`_site/` is gitignored and not committed.

## Local development

```bash
bundle install
bundle exec jekyll serve --livereload   # http://127.0.0.1:4000
bundle exec jekyll build --trace        # output to _site/
```

## Notes

- `future: true` — future-dated events and news are published immediately
- `timezone: Europe/Oslo` — event dates use Oslo offset in front matter
- `vendor/` contains gem cache — do not edit
- Nightly NVA sync may push directly to `main` without a PR

## PR workflow (content changes)

1. Branch from `main`
2. Commit changes under `site/`
3. Open pull request
4. Wait for **Web Quality Checks**
5. Merge → automatic deploy
