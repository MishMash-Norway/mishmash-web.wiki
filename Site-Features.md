This page lists the site's features beyond pages, news, events and the directory: what exists, who maintains it, and whether you can safely edit it.

Most are generated from data files or from the nightly sync rather than written by hand.

## Front page

`site/index.md` and `site/no/index.md`. The page is assembled almost entirely from includes: upcoming events, recent news, partner news, partner events, and the partner list.

Editing the front page usually means editing the data behind one of those blocks, not the page itself.

## FAQ

`site/faq/index.md`, published at `/faq/`, with the Bokmål version at `site/no/faq/index.md` (`/no/faq/`) and the Nynorsk one generated from it at `/nn/faq/`. The questions are in seven groups: the centre, joining and taking part, computing power and AI tools, events, communication and content, the website, and more.

The FAQ is written by hand, using HTML `<details>` elements so each answer expands. Add a question to the English and the Bokmål page in the same change, in the same place. To add a question, copy the pattern from a neighbouring entry, including the `id` attribute, which makes individual questions linkable.

## The about pages

Written by hand, in English under `site/about/` and in Bokmål under `site/no/about/`, and listed on `/about/`. Both versions must be edited together; the Nynorsk edition is generated.

- Description carries the argument of the centre: why, how, what, what it has undertaken, when and who. It uses reading levels, so a change usually has to be made at each level.
- Organisation says how each body is composed and how often it meets; the subpages list the members.
- Open research states how the centre publishes, shares data and releases code, and why it says open research rather than open science. Link here rather than restating the rules on another page.
- Research training covers doctoral fellows, the micro courses at the symposia, students, and lifelong learning.
- Code of conduct says what the centre expects of everyone taking part and how to raise a concern. It is revised with the members at the symposia, so expect it to change.
- Key facts (`/about/facts/`) is built from `site/_data/centre.yml` and `centre_funding.yml`, so a figure there is changed in the data, not on the page.
- Terms of use (`/about/terms/`) is written by hand.
- The languages page and the AI colophon have their own sections below; the glossary is described in [[Terminology]].

Each work package page ends with a short sustainability section naming the UN Sustainable Development Goals its work serves, and pointing to the open research page.

## Gallery

`/gallery/`, built by `_includes/gallery-list.html` from two sources.

The main list is the expositions published by members in the [Research Catalogue](https://www.researchcatalogue.net/), in `site/_data/research_catalogue.yml`, harvested nightly by `sync_research_catalogue.py` and rendered by `_includes/exposition-list.html`. Each card shows the cover image where the work's licence allows it, the title linked to the exposition, the authors with directory members linked to their pages, the abstract and a line giving year, portal, licence and DOI. Nothing there is edited by hand.

Under "Selected works" comes the curated file `site/_data/gallery.yml`, for artistic work that lives outside the Research Catalogue. Each entry has `title`, `url`, `kind`, `byline`, `description` and optionally `year` and `external`. Norwegian variants are `title_nb`, `kind_nb` and so on. Adding an entry means adding a block to the YAML file. The heading only appears when the file has entries.

Artistic results registered in the national research archive stay in the [results list](https://mishmash.no/results/), where the metadata belongs; the gallery shows works, not records.

The site's own pieces are not here: the bubbles, the daily artwork, the soundscape, the people network, the heritage viewer and the semantic search are in the [[Lab]], and alternative interfaces at `/ui/`. The gallery is for artistic work from the network.

## Lab

`/lab/` collects the browser experiments, shown as cards: every page with the `lab` layout is listed with its authors, data note and AI note. Eleven pieces live there: the [interactive bubbles](https://mishmash.no/lab/bubbles/), [today's generated artwork](https://mishmash.no/lab/daily-bubbles/), the [research soundscape](https://mishmash.no/lab/soundscape/), the [people network](https://mishmash.no/lab/people-network/), [heritage objects](https://mishmash.no/lab/heritage/), [semantic search](https://mishmash.no/lab/semantic-search/), [the WebXR network prototype](https://mishmash.no/lab/webxr/), [the opening ceremony as a machine heard it](https://mishmash.no/lab/opening-ceremony/), [two sounds from Freesound convolved](https://mishmash.no/lab/sound-actions/), [the footprint of this website](https://mishmash.no/lab/footprint/) and the [term atlas](https://mishmash.no/lab/term-atlas/). How to add one: [[Lab]].

## Soundscape

`/lab/soundscape/`, rendered by `_includes/soundscape.html` with `assets/css/soundscape.css`.

The page plays the centre's publication stream as sound. Every result in the national research archive becomes a note played in chronological order: the result type sets the timbre, the number of contributors builds the chord, and the institution picks the pitch. Because the data is synced nightly, the piece changes from day to day.

Sound only starts when the visitor presses play.

## Research pulse

`/results/pulse/` and `/no/results/pulse/`, rendered by `_includes/research-pulse.html` with `assets/css/pulse.css`.

The page shows visualisations of centre activity drawn from the nightly research results sync and from the event calendar. It requires JavaScript; without it, visitors are pointed at the plain results list.

## People network

`/lab/people-network/`, an interactive graph of researchers connected by shared institutions, research tags, or work packages.

The graph has filters for board, council, members and work package leaders. Tag display groups come from `site/_data/tag_groups.yml`. See [[Directory]] and [[Tags and Keywords]].

## Institution map

`_includes/institution-map.html`, with coordinates in `site/_data/institution_locations.yml`. Coordinates are also pulled from Wikidata into `site/_data/wikidata_institutions.yml`.

## Ask MishMash

`/chat/`, where a reader asks a question and gets an answer written from this site's pages.

The model runs in the reader's browser through WebLLM, so the question and the answer stay on their machine. Two things come from elsewhere on a first visit: the model, from its public host, and the runtime, from a package mirror. If the mirror cannot be reached the page says so and the knowledge base still loads.

The assistant answers only from the passages it is given, says so when they do not cover the question, and every answer lists the pages it used, as links: each passage carries the address of its page.

The knowledge base is `site/chat/knowledge.json`, around two megabytes, built by `scripts/build_knowledge_base.py` from pages, news, events and the directory, and rebuilt at every deploy. The Bokmål pages are indexed alongside the English ones, so a question asked in Norwegian meets Norwegian text and the answer cites a page the reader can read. The generated Nynorsk pages are skipped, since they repeat the Bokmål ones. At most one passage per page reaches an answer, which is the measured best. A document can be added by putting a Markdown or text file in `site/chat/docs/`, but only one the centre has already published on a page: everything under `site/` is served, so a file there is downloadable whether or not anything links to it, and its text can turn up in an answer. The quality checks fail if any passage has no page behind it.

Retrieval lives in `site/assets/js/chat-retrieval.js` rather than in the page, so that it can be measured. `tests/chat/questions.json` holds questions with the page that should answer each, and a CI job (`scripts/eval_chat_retrieval.mjs`) fails when fewer than 90 per cent of them find their page among the four passages retrieved; the set holds 31 questions. Add a question whenever a real one comes in. The same job checks that the JavaScript tokenizer still agrees with the Python one that builds the index, against `tests/chat/tokenizer-cases.json`.

The page itself carries a short account of what the assistant can answer, what it has no access to, and how it can be wrong. Keep that account true when the assistant changes.

The answers are written by a small model and can be wrong; the pages it names are the record.

## Partner news and partner events

`site/_data/partner_news.yml` and `site/_data/partner_events.yml`, shown on the front page and at `/news/partner-news/`.

Both files are kept by hand, or through the event issue form, which `scripts/issue_to_pr.py` turns into a record. After adding a record, run `scripts/fetch_partner_og_data.py`, which fills its title, description and picture address from the partner's page, and copy the picture, see below. Partner events are listed at `/events/partner-events/` in three groups: On now (started and not yet ended, such as an exhibition), Upcoming (not yet started) and Past (ended). An event without an `end_date` ends on the day it starts, so give a run of several days or weeks both `start_date` and `end_date`. The front page shows only events that have not yet started, so a long exhibition does not hold one of its places for months. See [[Scripts and Automation]].

The partner list itself is `site/_data/partners.yml`, grouped by category, rendered by `_includes/partner-list.html`. It is maintained by hand, with `name_nb` and `url_nb` for the Norwegian front page.

## AI colophon

`/about/ai-colophon/` is an account of where AI has been involved in building the site, generated from the Git history by `scripts/generate_ai_colophon_stats.py` into `site/_data/ai_colophon.yml`, and rendered with `_includes/ai-colophon-commits.html`.

The daily bubble artwork shown there is generated by `scripts/generate_daily_bubbles.py` during the nightly sync.

See [[Page Metadata]] for the per-page declaration.

## Results and result types

`/results/`, from `site/_data/mishmash_results.yml`, synced nightly.

Result types are rendered consistently across archives by `site/_data/result_type_normalize.yml` and `result_type_order.yml`, plus the `nva-*` includes that normalise, order, resolve and render each card. Do not hand-edit the results data. See [[Directory]] and [[Scripts and Automation]].

A result that carries a DOI also says whether a reader without a subscription can open it. The status comes from OpenAlex and the licence from Crossref, collected nightly into `site/_data/results_openalex.yml`; a card with a free version shows a mark, the Creative Commons licence where there is one, and a link to that version.


## Student UI themes

`/ui/`, listing alternative frontends built by student groups, from `site/_data/ui_themes.yml`.

Each theme lives in `themes/<name>/` at the repository root and shadows files in `site/` at build time. Current themes are `bubbles` (the earlier bubbles look), `example`, `techy` and `sfa`.

These are published: the deploy workflow builds every theme it finds into `/ui/<name>/`, excluding internal pages. See [[Student Development]].

## Search

`/search/`, a client-side full-text search over an index generated at build time. See [[Search]].

## Internal pages

`/internal/`, a public index of internal resources: the kiosk, the QR code generator, the MeshUp run-of-show, computing access per institution at `/internal/compute/`, the brand and communication pages and the surveys. The work package pages under it and the funding page are password-protected. The password check happens in the browser and is a light barrier rather than real security. Board and council meetings are public, under `/about/organisation/`. See [[Work Package Pages]].

## Adaptive content

`/about/description/`, the glossary and the seven work package pages, each with its Norwegian counterpart, carry the same content at three reading levels, with inline stretchtext linked to the site glossary. The default level is advanced. See [[Adaptive Content]].

## Suggest a change, and forms for contributors

Every page footer has a "Suggest a change" link that opens a GitHub issue form with the page address filled in. The repository also has forms for a news post, an event and a MeshUp talk (`.github/ISSUE_TEMPLATE/`). A maintainer turns an accepted form into the file it describes. See [[Adding News]] and [[Adding Events]] for the direct route.

## Kiosk view

`/kiosk/` is a full-screen page for a screen in a lobby: the next five events, the latest three news posts and a card with a QR code to the site, rotating every twelve seconds in large type. Open it in a browser in full-screen mode and leave it; it drops events that have ended and reloads itself once a day. It sets `sitemap: false` and carries a `noindex` tag, and it is left out of the accessibility scan in `.pa11yci.json`, since it is an experiment for information screens.

## Offline reading

The site has a web manifest and a small service worker (`site/sw.js`). Pages a reader has opened stay readable without coverage, and the site can be installed on a phone. Internal pages, the chat and the search data are never cached. The cache is keyed by the build revision, so a deploy replaces it.

## Semantic search (lab)

`/lab/semantic-search/` searches the site by meaning. `scripts/build_embeddings.mjs` embeds the search index at deploy with a small multilingual sentence model and writes `/data/embeddings.bin` and `.json`; the page runs the same model in the browser (fetched from a content network on first use, about 30 MB) to embed the query and rank items by similarity. Queries never leave the device. Node dependencies are in `package.json`; the deploy workflow caches the model.

## Semantic search follow-up

At `/lab/semantic-search/`, semantic retrieval remains an opt-in 130 MB model download. If loading fails, the keyword column still searches the Jekyll index and the meaning column reports that model search is unavailable.

## Posts from members' own sites

A member who gives a feed gets their five most recent posts on their own directory page, under "Latest blog posts" after the latest results, with a link to each post and to the feed; nothing is copied beyond a title, a date and a line. A member opts in by having a `feeds` list added to their directory entry, and `scripts/fetch_member_feeds.py` collects the posts nightly into `site/_data/member_posts.yml`, which is committed by the nightly job and read by `_includes/member-posts.html`. Keeping the file in git means a feed that is down for a night does not empty a page. The same script's `--discover` reports which members' personal websites already publish a feed, so they can be invited.

`/news/member-blogs/` redirects to the people search. Project pages use the generic page layout and do not show posts, although the script collects them for projects too.

Media contributions have no page of their own either. They are registered in the national research archive like any other result and appear in the [results list](https://mishmash.no/results/) under the Media filter; `/news/in-the-media/` redirects there.

## Datasets and software

Datasets and software are results like any other: they are registered in NVA under the MishMash project and appear in the results list from there, filtered by type with the rest. The site reads NVA only; a deposit that is not registered in NVA is not listed.

## Open data

`/data/` offers people, institutions, projects, results, events, the glossary (`terminology`) and the term list (`terms`) as JSON and CSV, and the centre's facts as `centre.json`, built at every deployment by `scripts/build_open_data.py` from the directory, the results file and the events collection. Each file carries its licence and sources; people hold only the professional fields the privacy notice lists. The page declares the files as a schema.org DataCatalog, and `/llms.txt` points to them.

## Languages

The site has three versions: English, Bokmål under `/no/` and Nynorsk under `/nn/`, the last generated at build time. The switch in the header is driven by `site/_data/languages.yml`; `/about/languages/` explains the versions and shows the measured share of each language. See [[Nynorsk]].

## Legal and information pages

`/privacy/`, `/accessibility/` and their Norwegian counterparts are edited by hand. The accessibility page describes what the site does, how it is checked and its known limitations. It states the legal baseline, WCAG 2.1 level AA, and the level the checks hold the site to, AAA for contrast; keep it in step with `.pa11yci.json` and with what the Pa11y scan reports.

## Breadcrumbs and abbreviations

Every page but the three front pages opens with a trail from the language's front page, drawn by `_includes/breadcrumbs.html` from the address. Each ancestor is looked up among the pages and the collections for its title; an ancestor with no page of its own, such as the institutions folder, is shown without a link. The people folder has no listing page either, so its crumb leads to the search filtered to people. A page can switch the trail off with `breadcrumbs: false` in its front matter. This is the location cue WCAG 2.4.8 asks for.

The "about this page" panel lists the abbreviations that occur on the page with their expansion in the page's language, from `site/_data/abbreviations.yml`. The include tests the page source for each entry at build time, so no script is needed for the list. The same list is handed to `assets/js/abbreviations.js`, which turns the first occurrence of each abbreviation in the running text into a stretchtext toggle with the expansion, never inside a heading, a link, a control or code, and never more than once per term. `tests/visual/abbreviations.spec.js` holds that behaviour in CI. Do not wrap abbreviations by hand. When a page introduces an abbreviation, add it to that file with its English, Bokmål and Nynorsk expansion; the Nynorsk is written by hand there because the file does not go through the generator. This is the mechanism WCAG 3.1.4 asks for.

## Partner pictures

The partner news and partner events listings show a small copy of the picture each partner's page names, made once by `scripts/build_partner_thumbnails.py` as a 240 px square WebP in `site/assets/images/partner-thumbs/` and served from this site (issue #73). Each record in `partner_events.yml` and `partner_news.yml` carries `thumb`, `thumb_source` and `thumb_fetched`. After adding records by hand, run `python3 scripts/fetch_partner_og_data.py` and then the thumbnail script, and commit the new thumbnail with the records; the nightly directory workflow runs the thumbnail step too, so a record left without a copy gets one overnight. A picture that cannot be copied leaves the record as it was, and the listing falls back to the partner's address for that one.

## WebXR network prototype

`/lab/webxr/` places people and projects from the directory in a Three.js spatial scene. It keeps a flat, draggable canvas and a readable list as fallback. The immersive headset button appears only when the browser reports WebXR support. Kiosk mode can be activated with the Kiosk mode button or `?kiosk=1`; it hides surrounding chrome and enters fullscreen when the browser allows it. Slow rotation pauses when the visitor requests reduced motion. Three.js modules are self-hosted under `site/assets/js/lib/three/`.

## Related

- [[Site Architecture]]: where all of this lives in the repository
- [[Scripts and Automation]]: what generates the data files
- [[Deployment]]: what runs when

## How this page has developed

- 13 September 2026: the main look became the MishMash visual identity; the earlier look is kept as the `bubbles` theme.
- 18 September 2026: the retrieval check found 31 of 31 questions.
- The member blogs page that gathered all members' posts was removed; its address redirects.
- 25 September 2026: the Zenodo sync was removed, and results come from NVA only.
- 26 September 2026: partner pictures are copied to this site (issue #73); the partner events page went from 17.2 MB to 0.7 MB.
- 6 November 2026: the FAQ in Bokmål, the footprint and term atlas in the lab, the full set of open data files, the accessibility levels; fetching a partner page's title, description and picture is run by hand, and only the thumbnail step runs nightly.
