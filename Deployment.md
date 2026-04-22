# Deployment

The site is deployed automatically to GitHub Pages via GitHub Actions.

## Workflows (`.github/workflows/`)

| Workflow | Trigger | What it does |
|---|---|---|
| `pages.yml` | Push to `main`, or manual `workflow_dispatch` | Builds Jekyll and deploys to GitHub Pages |
| `web-tests.yml` | Pull request, push to `main`, or manual | Runs quality checks and tests (build verification, accessibility) |

## Build process

1. On push to `main`, `pages.yml` triggers
2. GitHub Actions installs Ruby gems (including Jekyll and plugins)
3. Jekyll builds the site into `_site/`
4. The `_site/` output is pushed to GitHub Pages
5. The site is live at [https://mishmash.no](https://mishmash.no)

## Local development

```bash
# Install Ruby gems
bundle install

# Serve locally with live reload
bundle exec jekyll serve --livereload

# Build without serving
bundle exec jekyll build
```

The site is then available at `http://localhost:4000`.

## Notes

- `future: true` in `_config.yml` means future-dated events are published immediately
- The `_site/` folder is committed to the repo (used by GitHub Pages)
- The `vendor/` folder contains gem caches — do not edit
