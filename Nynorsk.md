mishmash.no has three language versions: English (the source), Bokmål under `/no/` (written by hand) and Nynorsk under `/nn/`, which is generated from the Bokmål pages at build time. The reasoning and the survey behind it are on the site at [/internal/nynorsk/](https://mishmash.no/internal/nynorsk/).

## How the Nynorsk pages are made

`scripts/build_nynorsk.py` runs before every build in CI. For each page under `site/no/` it translates the title, the description and the body with Apertium's Bokmål to Nynorsk pair, followed by the pair's e-infinitive variant, which gives moderate Nynorsk with "vi". Liquid tags, code, link targets, HTML, emphasis markers (both the double asterisks of bold and the single ones of italics), acronyms and the names in `site/_data/nynorsk_glossary.yml` are cut out before translation and put back afterwards, so the translator never touches them. The translated text is then repaired where the translator damages Markdown: it likes to put a space before the dot of an ordered list marker, which stops the list being a list, and `scripts/test_build_nynorsk.py` holds a test for each repair. The result goes to `site/nn-auto/`, which git ignores, with a permalink under `/nn/` and a footer note that the page is an automatic translation of the Bokmål page. The UI strings are generated the same way into `site/_data/translations_nn.yml`.

Locally, run `python3 scripts/build_nynorsk.py` before `bundle exec jekyll build`. If Apertium is not installed the script uses the public service at apertium.org with a cache in `.nynorsk-cache/`; on Ubuntu `sudo apt-get install apertium apertium-nno-nob` makes it run offline. `--status` lists which pages are reviewed and which are automatic.

## Reviewing a page

A generated page stays marked as automatic until someone who writes Nynorsk has read it. To review:

1. Build the site and copy the generated file from `site/nn-auto/<path>` to `site/nn/<path>` (same path).
2. Correct the text. Keep the frontmatter, but set `translation.automatic: false` so the footer stops calling it automatic; keep `translation.source_url` so the language switch still finds the Bokmål page.
3. Commit. From then on the generator skips that page, so a later change to the Bokmål page must be carried over by hand; `--status` shows which pages are reviewed.

Start with the front page and the about pages.

## The languages list

`site/_data/languages.yml` lists the site's languages in the order the switch shows them, with each language's code, label, own name, path prefix, front page and, for a generated mirror, the language it is made from. The layout computes every page's versions from this list, so the switch, the hreflang links and the section colours follow it. Adding a language means one row here, a folder of pages under its prefix, and a `translations_<code>.yml` with its UI strings (or a section in `translations.yml`).

## The share of each language

`scripts/measure_languages.py` counts the words of every paragraph in the page sources by detected language before each build and writes `site/_data/language_share.yml`, shown on [/about/languages/](https://mishmash.no/about/languages/). It lists pages whose detected language disagrees with the declared one, which is worth a look now and then.

## The glossary

`site/_data/nynorsk_glossary.yml` has three lists. `keep` holds names and terms the translator must not touch (MishMash, MeshUp, Freesound, Wikidata). `replace` holds substitutions applied to the output, and it serves two purposes: a fixed form the centre wants (Forskingsrådet), and a repair for something the translator gets wrong on its own.

The second kind is worth adding as soon as a generated page shows it, because the same construction returns whenever a page is rewritten. Apertium drops the "d" of "Råd" when the word opens a table cell, reads "best" as "god", loses the plural in "like vilkår" and the definite form after "Kvar", turns a present tense into an infinitive in the e-infinitive pass, and now and then writes "Me" where the rest of the site writes "Vi". A replacement is a literal string, so give it enough context to be safe ("Rå frå", not "Rå").

The third list, `expected_unused`, names the rules that may legitimately match nothing, each with a comment saying why. The build counts what every rule repaired and prints the ones that did no work, and `python3 scripts/build_nynorsk.py --check-glossary` turns an unexplained idle rule into a failure. The Web Quality Checks workflow runs it that way, so a rule left behind by a rewritten sentence is caught rather than accumulating. When a rule is reported as idle, either delete it or, if it repairs what only the other back end gets wrong, add it to `expected_unused` with the reason.

The output also differs slightly between the two back ends: CI has Apertium installed and translates locally, while a laptop without it goes through the public service. A phrase that comes back wrong may come back wrong in two different ways, so check the built page after CI has run, not only the local build.

After editing the glossary, rebuild and read what the rules touched:

```
python3 scripts/build_nynorsk.py
grep -rn '<the new form>' site/nn-auto
```

## Where things stand

No page has been reviewed yet, so `site/nn/` does not exist; it is created with the first reviewed page. The deploy workflow runs the generator without `--check-glossary`; the check runs in the build job of the quality checks.

## Related

- [[Terminology]] for the three-language record the Nynorsk terms come from
- [[Site Features]] for the language switch
- [[Deployment]] for the CI steps
