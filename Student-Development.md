The MishMash website doubles as a development playground for students. [[Web Philosophy]] says why. There are two main tracks: frontend (alternative UIs) and backend (automation and data). Work is coordinated through [the MishMash website project](https://mishmash.no/projects/the-mishmash-website/).

## Getting set up

If you have not used GitHub before, work through [[Start Here]] and [[Your First Edit]] first. That is half an hour, and the rest of this page will make sense. Everyone should also sign up for [GitHub Education](https://github.com/education), which is free and includes Copilot; see [[Using GitHub Copilot]].

```bash
git clone https://github.com/MishMash-Norway/mishmash-web.git
cd mishmash-web
bundle install                          # Jekyll
bundle exec jekyll serve --livereload   # → http://127.0.0.1:4000

# backend work also needs:
python3 -m venv .venv && source .venv/bin/activate
pip install -r scripts/requirements.txt
```

Step-by-step, including installing Ruby: [[Editing in VS Code]] and [[Running the Site Locally]].

## Frontend: alternative UI themes

Each group builds a theme in `themes/<group-name>/` that *shadows* files in `site/` at build time: override one CSS file or redesign every layout, and everything you do not override falls back to the real site. The production site is never affected.

```bash
./scripts/ui list               # what exists
./scripts/ui new group-a        # scaffold your theme
./scripts/ui serve group-a      # run the site with your UI (livereload)
./scripts/ui serve techy        # try the existing themes: bubbles, example, techy, sfa
./scripts/ui serve default --port 4001   # the original, side by side
```

Your theme is published. The deploy workflow builds every theme it finds into `/ui/<name>/` and lists it on the [theme gallery](https://mishmash.no/ui/), described by an entry in `site/_data/ui_themes.yml`. The English internal pages under `/internal/` are stripped from the previews. The main site is unaffected by what you do in your theme folder. If the consortium adopts a theme, it is promoted into `site/` with `./scripts/ui promote <name>` and the outgoing look is kept as a theme; see [[Visual Identity and Theming]].

Full guide: [themes/README.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/themes/README.md) in the repository. If your theme overrides `_layouts/default.html`, keep the `page.adaptive` blocks so adaptive pages ([[Adaptive Content]]) keep working, and keep the `page-about.html` include so the provenance footer survives ([[Page Metadata]]).

## Backend: automation and data

The Python scripts in `scripts/` sync the directory from NVA/ORCID, fill link previews and pictures for the hand-kept partner news and events, normalise tags, process images, and validate everything ([[Scripts and Automation]]). Good starting points for student projects:

- Wikimedia Commons images: source openly licensed portraits and event photos, and contribute back
- Pulling more from Wikidata: identifiers and institution facts are done (`sync_wikidata.py`); projects and the write-back to Wikidata are next
- New data sources: more partner feeds, conference calendars, funding databases
- JSON endpoints: the site already publishes people, institutions, projects, results, events and terminology as JSON and CSV at `/data/`, plus `search.json` and `chat/knowledge.json`; an API with queries would be the next step
- The chat prototype at `/chat/`: retrieval quality, smaller models, evaluation. See [[Site Features]]
- Visualisation: the research pulse and the soundscape are both open to being taken further

Worked examples: the Wikidata connector (`sync_wikidata.py`) and the readability checks (`check_readability.py`, running in CI).

A theme can declare `wcag_target: AAA` in its `_config.yml`; CI then measures it with `scripts/measure_aaa.mjs --fail`, so a theme that claims AAA has to reach it.

Conventions for scripts: use the helpers in `scripts/directory_io.py` and `scripts/repo_paths.py`; add a `test_*.py` next to your script; never commit credentials (see [config/README.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/config/README.md)).

## House rules (both tracks)

1. Work on a branch, submit a pull request. `main` deploys straight to mishmash.no. See [[Branches and Pull Requests]].
2. Keep your work in your area: your theme folder, or your script plus its tests. Changes to shared files (`site/_layouts/`, `site/assets/css/custom.css`, sync scripts) need discussion in the PR.
3. Styling lives in CSS files, not inline styles. Layout markup uses classes (`.wp-dropdown`, `.adaptive`, …) styled from `site/assets/css/`.
4. Directory entries are folders with `index.md`, a `slug` matching the folder name, and a `permalink: /<section>/<slug>/`: the validator enforces this.
5. Cross-links by slug, not path (`university-of-oslo`, not `/institutions/university-of-oslo/`).
6. Validate before pushing:

```bash
bundle exec jekyll build --trace
bundle exec htmlproofer ./_site --disable-external --no-enforce-https
python3 scripts/validate_directory.py
```

## Where to ask

Open an issue in the repository, or contact the website project team via [the project page](https://mishmash.no/projects/the-mishmash-website/).

## How this page has developed

- The Wikidata connector and the readability checks began as student suggestions.
