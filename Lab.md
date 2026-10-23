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

## The shared authority register

[Felles autoritetsregister](https://bibliotekutvikling.no/kunnskapsorganisering/vokabularer/felles-autoritetsregister-for-personer-og-korporasjoner/) is the register of persons and corporate bodies that Norwegian libraries share, run by the National Library and Sikt. Libraries use it to say which person a book, a manuscript or a recording is by. Each entry has a record number, which Wikidata stores as property [P1015](https://www.wikidata.org/wiki/Property:P1015) (NORAF ID).

### What a record holds

A record is a MARC authority record, served as JSON. For a person it holds:

- field 100: the established form of the name and the dates, such as `Bull, Ole` and `1810-1880`;
- field 400: other forms of the name, such as `Bull, Ole Bornemann`;
- field 667: a short note on who the person is, such as `Fiolinist og komponist`;
- fields 043, 375 and 386: country, gender and nationality;
- `identifiersMap`: the record's persistent handle (`hdl.handle.net/11250/…`) and, where known, its ISNI, VIAF, Bibbi and Discogs identifiers.

It holds no biography, no pictures and no list of works. Its purpose is to say who someone is and which identifiers elsewhere belong to the same person.

### The interface

Both calls are open and send `Access-Control-Allow-Origin: *`, so a reader's browser can call them from mishmash.no:

- one record: `https://authority.bibsys.no/authority/rest/authorities/v2/<record number>?format=json`
- search, as SRU returning MARC XML: `https://authority.bibsys.no/authority/rest/sru?operation=searchRetrieve&query=Bull%2C%20Ole&recordSchema=marcxchange`

A search by name returns several people with similar names, so a record is best chosen by its number, found through Wikidata (P1015) or through the search and checked against the dates.

### How the site uses it

`heritage.html` with `source="noraf"` and the record number shows a person from the register: the name and dates, the note, the other forms of the name, and links to the handle, ISNI, VIAF and the Wikidata item that carries the same P1015 value.

```liquid
{% include heritage.html source="noraf" id="90092217" %}
```

Under that it lists up to five items in the National Library by the same person. The library's catalogue does not carry the register's record number on its items, so the include matches on the established name and the dates together: it searches the catalogue for the exact name, fetches the full record of the first ten hits, and keeps those whose dates agree. An item is linked by its URN:NBN where it has one, and by its catalogue address otherwise. A person recorded in the catalogue without dates, or with dates written differently, is not matched.

The example on [mishmash.no/lab/heritage/](https://mishmash.no/lab/heritage/) is Ole Bull, record 90092217.

### Possible uses beyond the lab

The register's identifiers could tie the directory's people, and the composers and performers that pages mention, to ISNI and VIAF in the same way NVA and ORCID tie people to their results. This is not built.

## The footprint page

`/lab/footprint/` (and `/no/lab/footprint/`) shows the weight of the site. It reads `/data/page-weight.json`, which `scripts/measure_page_weight.mjs` writes at every deployment: the eight weighed pages, and the opening conference news post weighed again as it would be with photos as JPEG, fonts at full size, every carousel photo on arrival, and the YouTube players loaded with the page, beside the median desktop page from the HTTP Archive. `site/assets/js/footprint.js` draws the bars in plain SVG and plays each version as one note per 25 kB with Web Audio, without libraries, so the page stays light itself. The video figure is measured against YouTube's servers and varies between builds; the others come from the files on disk. In a local build the JSON file is missing unless the measurement has been run after `jekyll build` and `scripts/subset_fonts.py`.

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
