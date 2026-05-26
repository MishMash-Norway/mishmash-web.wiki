# Maintaining the Page

This runbook describes day-to-day maintenance of the MishMash website.

## Stack and deployment

- Static site generator: Jekyll
- Theme/plugins configured in `_config.yml`
- CI checks: `.github/workflows/web-tests.yml`
- Deployment: `.github/workflows/pages.yml`
- Production URL: [mishmash.no](https://mishmash.no)

## Local setup

### Ruby/Jekyll

```bash
bundle install
bundle exec jekyll serve --livereload
```

Open: `http://127.0.0.1:4000`

### Optional Python scripts

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r scripts/requirements.txt
```

## Content maintenance map

- Front page: `index.md`
- About pages: `about/` and Norwegian mirrors in `no/about/`
- Events collection: `_events/`
- News collection: `_news/`
- Directory collection:
  - People: `_directory/people/`
  - Institutions: `_directory/institutions/`
  - Projects: `_directory/projects/`
- Shared data: `_data/`
- Shared templates/layouts: `_includes/` and `_layouts/`

## Routine maintenance checklist

1. Create a feature branch.
2. Make content updates in the right collection/folder.
3. Build locally.
4. Validate links and accessibility.
5. Open PR and wait for CI checks.
6. Merge to `main` and confirm Pages deployment.

## Local quality checks

### Build

```bash
bundle exec jekyll build --trace
```

### Internal links

```bash
bundle exec htmlproofer ./_site --disable-external --no-enforce-https
```

### Accessibility

```bash
python3 -m http.server 4000 --directory _site &
npx --yes wait-on@7 http://127.0.0.1:4000/
npx --yes pa11y-ci@3 --config .pa11yci.json
```

## Password-protected internal pages

Internal WP pages depend on `internal_password_hash` in `_config.yml`.

To rotate the password hash:

```bash
echo -n 'newpassword' | sha256sum
```

Replace `internal_password_hash` with the resulting SHA-256 digest.

## Common pitfalls

- Use absolute asset paths (`/assets/...`) in shared pages/includes to avoid broken links in language-specific pages.
- Check heading anchors carefully to avoid hash-link failures in link checks.
- Future-dated content is rendered because `future: true` is enabled in `_config.yml`.

## Useful scripts

See `scripts/README.md` for helper scripts that maintain content and assets (event fetching, directory generation, image utilities).
