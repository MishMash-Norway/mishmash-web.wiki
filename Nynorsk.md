mishmash.no has three language versions: English (the source), Bokmål under `/no/` (machine translations and pages a person has written or reviewed) and Nynorsk under `/nn/`, which is generated from the Bokmål pages at build time. The reasoning and the survey behind it are on the site at [/internal/nynorsk/](https://mishmash.no/internal/nynorsk/).

## How the Nynorsk pages are made

`scripts/build_nynorsk.py` runs before every build in CI. For each page under `site/no/` it translates the title, the description and the body with Apertium's Bokmål to Nynorsk pair, followed by the pair's e-infinitive variant, which gives moderate Nynorsk with "vi". Liquid tags, code, link targets, HTML, emphasis markers (both the double asterisks of bold and the single ones of italics), acronyms and the names in `site/_data/nynorsk_glossary.yml` are cut out before translation and put back afterwards, so the translator never touches them. The translated text is then repaired where the translator damages Markdown: it likes to put a space before the dot of an ordered list marker, which stops the list being a list, and `scripts/test_build_nynorsk.py` holds a test for each repair. The result goes to `site/nn-auto/`, which git ignores, with a permalink under `/nn/`, a notice at the top and a footer note that the page is an automatic translation of the Bokmål page. The UI strings are generated the same way into `site/_data/translations_nn.yml`.

Two parts of the site are not translated: the internal pages, and the board meeting documents under `site/no/about/organisation/board/meetings/`, which are kept in Bokmål only (`SKIP_DIRS` and `SKIP_PATHS` in the script). The old `/nn/` addresses of the meeting pages redirect to the Bokmål pages.

Locally, run `python3 scripts/build_nynorsk.py` before `bundle exec jekyll build`. If Apertium is not installed the script uses the public service at apertium.org with a cache in `.nynorsk-cache/`; on Ubuntu `sudo apt-get install apertium apertium-nno-nob` makes it run offline. `--status` lists which pages are reviewed and which are automatic.

## Reviewing a page

A generated page stays marked as automatic until someone who writes Nynorsk has read it. To review:

1. Build the site and copy the generated file from `site/nn-auto/<path>` to `site/nn/<path>` (same path).
2. Correct the text. Keep the frontmatter, but set `translation.automatic: false` so the footer stops calling it automatic; keep `translation.source_url` so the language switch still finds the Bokmål page.
3. Commit. From then on the generator skips that page, so a later change to the Bokmål page must be carried over by hand; `--status` shows which pages are reviewed.

A reviewed page is also let back in to the AI training crawlers and loses its text-and-data-mining reservation (see below), since corrected Nynorsk is what models should learn from.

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

## The term list

`site/_data/terms.yml` holds the centre's everyday vocabulary in English, Bokmål and Nynorsk: positions, the units of a university, education and research administration, and AI terms. A person adds an entry with the Bokmål term; `python3 scripts/fetch_terms_termportalen.py` fills in the English and Nynorsk terms, the definition, the source, the licence and a link from [Termportalen](https://www.termportalen.no/), trying UHR's termbase for higher education (CC BY 4.0) first and then the termbase for artificial intelligence (CC0). Termportalen has no open API, so the script reads each concept's page, one request a second; a term it cannot find is printed and left for a person. An entry with `source: centre` was decided by hand, with the reason in `note`, and the script never touches it.

The build puts the listed Nynorsk term in wherever Apertium renders the Bokmål term differently, whole words only. `--check-terms` fails when a page that uses a listed term in Bokmål lacks the listed Nynorsk term on the generated page, ignoring link targets; it runs with `--check-glossary` in the quality checks. Inflected forms are not matched, so a term that only appears inflected is not checked. When the check fails, the fix is either a rule in `replace` (the translator got a name or a construction wrong) or a correction in `terms.yml`. The list is published as `/data/terms.json` and `terms.csv`, each row with its source's licence.

## Keeping the machine Nynorsk out of AI training

Unreviewed machine translation should not become material for future language models. Every generated page therefore carries three signals, and a reviewed page under `site/nn/` carries none of them:

- `site/robots.txt` closes `/nn/` to the crawlers that collect training data (GPTBot, ClaudeBot, Google-Extended, CCBot, Applebot-Extended, meta-externalagent), while search engines still index it. It is a Liquid file, and each reviewed page gets an `Allow` line from `nynorsk_status.yml`.
- `site/.well-known/tdmrep.json` and the page's `tdm-reservation` meta reserve the page against text and data mining, in the form the EU copyright directive provides for. The JSON file is Liquid too, with reviewed pages listed before the `/nn/` reservation.
- `<meta name="dcterms.language" content="nn-t-nb-t0-und">` says the page is Nynorsk machine translated from Bokmål (BCP 47 transformed content, RFC 6497), and the page's JSON-LD names Apertium as `translator` and the Bokmål page as `isBasedOn`.

Crawlers follow these by choice, and copies harvested earlier stay where they are. The terms page and `llms.txt` state the same reservation in words.

## Why the pages are not reviewed before publishing

Språkrådet's [evaluation of Bokmål to Nynorsk tools](https://sprakradet.no/wp-content/uploads/Fra-bokmal-til-nynorsk-evaluering-av-maskinomsetjingsverktoy-hausten-2025.pdf) (autumn 2025) found errors in about four in ten sentences from every tool tested, Apertium included, and advises government bodies to draft with an Apertium-based tool and have a person with solid Nynorsk check every text. The site follows the first piece of advice and not the second: the Nynorsk edition is an experiment in what the tools do on their own, marked as such on every page. Issue #78 adds the review: agent review that flags errors for a person, a review queue, and reviewers among members who write Nynorsk daily.

## Where things stand

No page has been reviewed yet, so `site/nn/` does not exist; it is created with the first reviewed page. The deploy workflow runs the generator without `--check-glossary` and `--check-terms`; the checks run in the build job of the quality checks. Of the 40 terms in `terms.yml` (counted on 6 November 2026), 28 come from Termportalen, 19 from UHR's termbase and 9 from the termbase for artificial intelligence, one was decided by the centre, and the other 11 wait for a person.

## Related

- [[Terminology]] for the three-language record the Nynorsk terms come from, and the term list from Termportalen
- [[Site Features]] for the language switch
- [[Deployment]] for the CI steps
