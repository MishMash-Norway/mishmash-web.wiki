Running the site on your own machine gives you the real page, styled exactly as it will be published, updating as you type. It also lets you catch a broken build before it reaches the live site.

This is the first page in the wiki that needs a terminal. It is a handful of commands, run once for setup and one command each time afterwards.

You should have a copy of the repository already, from [[Editing in VS Code]]. VS Code has a terminal built in: open it with `Ctrl+` backtick, and it starts in the right folder.

## What you need

Ruby, because the site is built with Jekyll, which is written in Ruby.

On macOS, install [Homebrew](https://brew.sh/) if you do not have it, then `brew install ruby`.

On Windows, use [RubyInstaller](https://rubyinstaller.org/). Take the version marked with Devkit, and run the MSYS2 step the installer offers at the end.

On Linux, `sudo apt install ruby-full build-essential zlib1g-dev` or your distribution's equivalent.

Python 3 is needed for the automation scripts and for the steps CI runs before the build: the nynorsk mirror, the language share, the open data files and the AVIF variants. A plain `bundle exec jekyll build` works without them, but the local site then has no `/nn/` pages.

## Setup, once

From the repository folder:

```bash
bundle install
```

This reads `Gemfile` and downloads Jekyll and its plugins. It takes a few minutes the first time and prints a lot. Warnings are normal; errors are not.

## Every time after that

```bash
bundle exec jekyll serve --livereload
```

Wait for `Server address: http://127.0.0.1:4000/` and open that in your browser.

You now have the whole site running locally. Edit a file, save it, and the browser reloads by itself. Stop the server with `Ctrl+C`.

The first build takes a minute or two, because there are several hundred pages including the directory. Later rebuilds are quick.

## Checking your work before you push

The same checks that run in CI can run here, which is much faster than waiting for the Actions tab.

First the generated parts, as CI does before its build. The nynorsk step uses a local Apertium if installed and otherwise the apertium.org service, with a cache; the service can give a different result from CI, so read the published page:

```bash
python3 scripts/build_nynorsk.py
python3 scripts/measure_languages.py
python3 scripts/build_open_data.py
```

Does the site build at all:

```bash
bundle exec jekyll build --trace
```

Are the internal links intact:

```bash
bundle exec htmlproofer ./_site --disable-external --no-enforce-https
```

Is the directory data consistent, which is needed if you touched anything under `site/_directory/`:

```bash
python3 scripts/validate_directory.py
```

That last one needs the Python dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r scripts/requirements.txt
```

On Windows the activation line is `.venv\Scripts\activate` instead. Run the scripts from that environment, never from the system Python with packages installed globally.

The quick prose checks take a second each:

```bash
python3 scripts/check_dashes.py
python3 scripts/check_liquid_conditions.py
python3 scripts/check_terminology.py
python3 scripts/check_event_alt.py
python3 scripts/check_event_offsets.py
```

If you touched a Bokmål page under `site/no/`, also run the Nynorsk checks CI runs before its build:

```bash
python3 scripts/build_nynorsk.py --check-glossary --check-terms
```

Getting these green locally means the blocking checks in CI will very likely pass. The remaining blocking jobs, HTML validation, the accessibility scan, the menus, abbreviations and contrast, and the Ask MishMash retrieval score, are described in [[Branches and Pull Requests]]; the accessibility scan is below.

The visual regression tests run with `npm ci` and then `npm run visual`, the theme screenshots with `npm run visual:themes`, and `npm run visual:update` refreshes the baselines. The specs live in `tests/visual/`.

## Optionally, the accessibility scan

Matching what CI runs, in a second terminal while the site is built:

```bash
python3 -m http.server 4000 --directory _site &
npx --yes wait-on@7 http://127.0.0.1:4000/
npx --yes pa11y-ci@4 --config .pa11yci.json
```

This needs Node.js. The scan runs at WCAG 2.1 level AAA, as in CI. Worth running if you have changed a layout or CSS; unnecessary for text edits. For the states a scan cannot reach, the open menus and the search results, run `node scripts/check_contrast.mjs` against the built site.

## Trying a student UI theme

The repository carries alternative frontends built by students. To view the site through one:

```bash
./scripts/ui list
./scripts/ui serve techy
./scripts/ui serve default --port 4001
```

These are published on the live site too, at `/ui/<name>/`. See [[Student Development]].

## Common problems

`bundle: command not found`: Ruby is not installed, or not on your PATH. Reopen the terminal after installing.

`Could not find gem ...`: run `bundle install` again. If it persists, delete `Gemfile.lock` and retry.

`Address already in use`: a server is already running, perhaps in another window. Use `--port 4001`, or stop the other one.

The build succeeds but a page is missing: check the frontmatter has a closing `---`, and that a page you expect to be published does not have `published: false`.

Changes not appearing: some changes, `_config.yml` in particular, are not picked up by livereload. Stop the server and start it again.

Permission errors while installing gems on macOS or Linux: you are using the system Ruby. Install a separate one with Homebrew or a version manager rather than using `sudo`.

## Related

- [[Editing in VS Code]]: getting the repository onto your machine
- [[Scripts and Automation]]: what else is in `scripts/`
- [[Maintaining the Page]]: the full maintenance runbook
- [[Student Development]]: themes and backend projects
