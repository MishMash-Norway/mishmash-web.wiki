mishmash.no has three language versions: English (the source), Bokmål under `/no/` (written by hand) and Nynorsk under `/nn/`, which is generated from the Bokmål pages at build time. The reasoning and the survey behind it are on the site at [/internal/nynorsk/](https://mishmash.no/internal/nynorsk/).

## How the Nynorsk pages are made

`scripts/build_nynorsk.py` runs before every build in CI. For each page under `site/no/` it translates the title, the description and the body with Apertium's Bokmål to Nynorsk pair, followed by the pair's e-infinitive variant, which gives moderate Nynorsk with "vi". Liquid tags, code, link targets, HTML, emphasis markers, acronyms and the names in `site/_data/nynorsk_glossary.yml` are cut out before translation and put back afterwards, so the translator never touches them. The result goes to `site/nn-auto/`, which git ignores, with a permalink under `/nn/` and a footer note that the page is an automatic translation of the Bokmål page. The UI strings are generated the same way into `site/_data/translations_nn.yml`.

Locally, run `python3 scripts/build_nynorsk.py` before `bundle exec jekyll build`. If Apertium is not installed the script uses the public service at apertium.org with a cache in `.nynorsk-cache/`; on Ubuntu `sudo apt-get install apertium apertium-nno-nob` makes it run offline. `--status` lists which pages are reviewed and which are automatic.

## Reviewing a page

A generated page stays marked as automatic until someone who writes Nynorsk has read it. To review:

1. Build the site and copy the generated file from `site/nn-auto/<path>` to `site/nn/<path>` (same path).
2. Correct the text. Keep the frontmatter, but set `translation.automatic: false` so the footer stops calling it automatic; keep `translation.source_url` so the language switch still finds the Bokmål page.
3. Commit. From then on the generator skips that page, so a later change to the Bokmål page must be carried over by hand; `--status` shows which pages are reviewed.

Start with the front page and the about pages.

## The glossary

`site/_data/nynorsk_glossary.yml` has two lists. `keep` holds names and terms the translator must not touch (MishMash, MeshUp, Freesound, Wikidata). `replace` holds substitutions applied to the output when the centre wants one fixed form (Forskingsrådet). Add to it when a review finds the same mistake twice.

## Related

- [[Site Features]] for the language switch
- [[Deployment]] for the CI steps
