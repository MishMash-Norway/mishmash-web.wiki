The lab at [mishmash.no/lab/](https://mishmash.no/lab/) is where the site tries things in the browser: the research soundscape, the people network, and whatever a work package wants to show next. A lab page is an ordinary page with the `lab` layout and a `lab` block in its frontmatter, and the lab index lists every such page by itself.

## Adding a piece

1. Copy `site/lab/_template/` to `site/lab/<short-slug>/` and rename `index.md` as you like.
2. Fill in the frontmatter: `title`, `permalink` (`/lab/<short-slug>/`), `description`, and the `lab` block with `authors`, `date`, `status`, `data` and `ai`.
3. Put the piece itself in the body: a container the script draws into, a `<noscript>` line, and the scripts at the end. Stylesheets go in `site/assets/css/`, scripts in `site/assets/js/`, and the page loads them with `custom_css` and a `<script>` tag.
4. Commit on a branch and open a pull request, so the checks run before the piece is public.

The `lab` block is shown at the top of the page. `data` says what the piece draws on and where it comes from; `ai` says how AI was involved, in one sentence. Both are part of the site's commitment to declare its sources and its use of AI; see [[Page Metadata]] and the [AI colophon](https://mishmash.no/about/ai-colophon/).

## What a piece must do

- Work without JavaScript to the extent of saying what the reader is missing.
- Pass the accessibility scan like every other page: controls are buttons, images have text, colours have contrast. A piece that is inherently visual can add a text or table alternative, as the research pulse does.
- Load nothing from third parties that tracks readers. Data files belong in the repository or come from the sources listed in [[Web Philosophy]].
- Start sound only when the reader asks for it.

`search: false` in the frontmatter keeps a piece out of the site search.

## Showing a heritage object

Any page, not only a lab page, can show an object from a Norwegian collection in place:

```liquid
{% include heritage.html source="nb" id="URN:NBN:no-nb_digifoto_20180307_00007_NB_NS_NM_05512" %}
{% include heritage.html source="dimu" id="3df10c96-b33b-45c1-92bf-d9211ce574c8" caption="Optional caption instead of the object's title" %}
```

`nb` takes the object's URN:NBN, the National Library's persistent identifier, which the include looks up to the catalogue item and links through `urn.nb.no` (the catalogue's item id, the last part of an nb.no/items/ address, also works, but prefer the URN); `dimu` takes the artifact uuid from DigitaltMuseum's API, which also serves the National Museum; `europeana` takes a Europeana record id such as `/502/_011023280005`; `kulturnav` takes the uuid of a KulturNav authority (a person, place or term) and shows its description instead of an image; `noraf` takes a record number from the shared authority register for persons and corporate bodies (Felles autoritetsregister, Wikidata's P1015) and shows the established name and dates, the other forms of the name, the register's note, links to its handle, ISNI, VIAF and Wikidata, and up to five items in the National Library with the same name and dates. The reader's browser fetches the metadata and image from the collection, the rights statement is shown as the collection gives it, and a link leads back to the source.

A Europeana record of type sound or video gets a player instead of a picture, with the collection's preview as the poster where there is one. The player carries `preload="none"`, so nothing is fetched and the collection learns nothing until a reader presses play. Use openly licensed material: what is played comes from the collection's server, and the licence line under it is the reader's only guide to what may be done with it.

See [mishmash.no/lab/heritage/](https://mishmash.no/lab/heritage/) for the examples: objects from five sources (the National Library, DigitaltMuseum, Europeana, KulturNav and the shared authority register), among them pictures, a manuscript, two authority records, a recording and a film.

## Publishing an analysis rather than a recording

`/lab/opening-ceremony/` is the pattern for a piece built on a recording. The analysis runs locally with [avsegmenter](https://github.com/fourMs/avsegmenter) in the event's own folder; what the site gets is a small extract, a JSON file of about 60 kB under `site/assets/data/` made by `scripts/build_opening_analysis.py`, holding the parts, the sound kinds, the speaker turns and a loudness curve. The recording itself stays where it was published, and the page fetches nothing from it until a reader presses play.

Two habits go with it. Say what the analysis missed, on the page, in the same voice as what it found. And keep speaker clusters unnamed unless a person has checked them: the pipeline says "this sounds like the same voice", not who it is.

## Sound from Freesound

`_includes/freesound.html` shows Freesound's own player for a sound, as a button that puts the player in place when a reader presses it:

```liquid
{% include freesound.html id="863344" title="Opening Champagne bottle" %}
```

It waits for the press because the player is a third-party iframe: opening it lets freesound.org see the reader. The iframe loads only from freesound.org and cdn.freesound.org. `/assets/js/embed-on-request.js` does the same for any `button[data-embed-src]`, so another third-party embed can use the pattern.

`scripts/sync_freesound.py` collects title, author, licence, tags and the preview address for a user's sounds, or for a list of sound ids, into `site/_data/freesound.yml`. It uses the public sound pages and oEmbed, so it needs no API key, and it keeps only sounds under a Creative Commons licence. A page can then fetch a sound itself and work on it, as `/lab/sound-actions/` does with the Web Audio API. Show the licence and a link beside anything played that way.

## The opening ceremony as text

`scripts/build_opening_transcript.py <folder>` builds the text alternative to the opening ceremony recording from the caption files in the recording's archive folder, one part per programme item, in the language each part was spoken in: the edited Norwegian track for most of the evening, the original captions for the two parts held in English. Names the captions misheard are put back as the programme spells them. It writes `site/events/aulaen2026-transcript/` and the `site/no/` mirror with `published: false`; a person reads the text against the recording, removes that line, and links the pages from the event page and the lab page. That is the last of the WCAG 1.2 criteria the site can meet by itself; sign language and extended audio description are a decision.

## Related

- [[Site Features]] for the pieces that exist
- [[Student Development]] for the wider student tracks

## How this page has developed

- 23 September 2026: Freesound's player stopped loading a Google font, after a request from this site, so the iframe loads from Freesound alone.
