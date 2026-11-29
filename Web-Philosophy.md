The MishMash website is the centre's communication channel and also a research and teaching project. As the [channel strategy](https://mishmash.no/internal/kanalstrategi/) puts it, developing the site on an open platform "gives people in the network the opportunity to take part in developing the solution." This page sets out the ideas behind how the site is built. For the practical guides, see [[Adaptive Content]], [[Student Development]], and [[Site Architecture]].

## The site as a laboratory, and the explaining as dissemination

The centre tries things on the site, in public. That is what [[Lab]] is for: each page there takes one question about what a browser, an open collection or a model can do, builds the smallest thing that answers it, and reports what came out, including what did not work.

The report matters as much as the build. A lab page that only demonstrates gives the reader nothing to take away; one that explains how it works gives them something they can use, and that is dissemination in its own right: most people never see the inside of a modern website, and a centre studying AI and creativity is well placed to show one. So each experiment carries an explanation of the machinery beneath it, written for somebody who does not build websites.

What that looks like in practice:

- The heritage page shows objects from five sources and then explains how an object arrives: the record is fetched in the reader's browser, the collection's own server delivers the file, the rights statement comes from the record rather than from us, and nothing is copied here. It also says where this fails, which Norwegian collections allow it and which do not.
- The opening ceremony page runs a real recording through the centre's own analysis toolbox, then sets out what each way of sensing the room contributed and where each one failed, rather than reporting a number.
- The Freesound page draws a waveform from measurements taken at build time, so a reader can see what a recording looks like before the page fetches it, and says why that choice was made.
- The search and chat pages run a model in the reader's own browser and say what that costs and what it protects.

Three habits keep the pages accurate. Measure rather than describe, so a claim on a lab page has a script behind it that can be run again. Show the failure next to the result, since a technique that works on one recording and not on another is more useful to a reader than a success. And name the limitation before the reader finds it; that is the difference between a demonstration and a report.

A lab page is allowed to be temporary. Each one carries a note saying it is experimental and may change or disappear, and without that condition the centre could not try things.

## One source of truth: pull, do not retype

Facts should live in one authoritative place and be *pulled* into the website, not copied by hand. Hand-copied information drifts out of date; linked information stays correct.

Current sources:

| Source | What we pull | How |
| --- | --- | --- |
| [NVA](https://nva.sikt.no/) (Norwegian National Research Archive) | Publications/results, person data, projects, affiliations | Nightly sync (`scripts/enrich_directory_from_nva.py`, `scripts/sync_results_from_nva.py`) |
| [ORCID](https://orcid.org/) | Person identifiers and works when NVA is missing | `scripts/enrich_directory_from_nva.py`, `scripts/discover_orcid_public_search.py` |
| [Wikipedia](https://en.wikipedia.org/) | Institution summaries | `scripts/sync_institution_summaries.py`, `scripts/sync_wikidata.py` |
| [Wikidata](https://www.wikidata.org/) | Identifiers for people and institutions; ROR identifiers, short names, websites, coordinates and logos of institutions | `scripts/sync_wikidata.py` |
| [OpenAlex](https://openalex.org/) and Crossref | Whether a result is free to read | `scripts/enrich_results_from_openalex.py` |
| [Research Catalogue](https://www.researchcatalogue.net/) | Expositions by members | `scripts/sync_research_catalogue.py` |
| Members' own sites | Their latest posts, from the feed they name | `scripts/fetch_member_feeds.py` |
| [Freesound](https://freesound.org/) | Facts and peaks of the sounds the lab uses | `scripts/sync_freesound.py` |
| Partner web pages | Link-preview metadata and a small copy of the picture for hand-entered partner events | `scripts/fetch_partner_og_data.py`, `scripts/build_partner_thumbnails.py` |
| [Felles autoritetsregister](https://bibliotekutvikling.no/kunnskapsorganisering/vokabularer/felles-autoritetsregister-for-personer-og-korporasjoner/) (shared authority register for persons and corporate bodies) | Established name, dates, other name forms and identifiers (handle, ISNI, VIAF) of a person, on the heritage lab page | In the reader's browser, through `heritage.html` with `source="noraf"`; see [[Lab]] |

Wikidata and Wikimedia extend the same approach to linked data. In place:

- The centre's own facts (dates, funder and project number, host, identifiers) held once in `site/_data/centre.yml` with a source for each, shown on [key facts](https://mishmash.no/about/facts/), published as `data/centre.json` and described as a schema.org ResearchProject on the front pages. Who holds a role is read from the directory.
- Wikidata identifiers for people (matched exactly through ORCID) and institutions (through Wikipedia), as `urls.wikidata` beside `urls.nva` and `urls.orcid`, so entities on mishmash.no are linked to the global knowledge graph. The identifiers are exposed as `sameAs` in each page's structured data, and `scripts/report_wikidata_diff.py` reports where the directory and Wikidata disagree.
- Facts from Wikidata instead of hand-maintained ones: ROR identifiers, short names, official websites, coordinates and Commons logos of institutions.

Planned directions (good student projects, see [[Student Development]]):

- Wikidata identifiers for projects.
- Wikimedia Commons as the preferred home for openly licensed images (portraits, event photos), embedded rather than duplicated.
- Contributing back: as a publicly funded centre, MishMash should enrich the commons it draws from, for example by ensuring researchers and partner institutions have correct Wikidata entries. *The difference report lists the candidates; the write-back waits for a bot account.*

The rule of thumb for any new content type: *find the authoritative source, link to it, sync from it, and if no authoritative open source exists, consider making our data citable and reusable so it can become one.*

## One text, many readers: adaptive content and stretchtext

Research communication usually forces a choice: write for peers or write for the public. The MishMash site instead experiments with adaptive content: the same page carries several parallel versions of its content, and the reader chooses a reading level. This builds on Ted Nelson's 1967 idea of stretchtext, text that the reader can stretch: unfolding more detail in place, or contracting it away.

Two mechanisms, both live on the [about page](https://mishmash.no/about/description/):

- Reading levels: whole sections written at three complexity levels (simple, standard, advanced), switched with a control at the top of the page and remembered across pages. The levels describe the text, not the reader, and roles are deliberately kept out of the ladder.
- Stretchtext: inline terms that unfold an explanation in place. Definitions are shared with the site-wide [glossary](https://mishmash.no/about/glossary/), so the in-text explanations and the glossary never drift apart.

Principles behind the design:

1. The reader chooses. We do not guess, profile, or track readers. The source text, the advanced level, is the default; the plainer versions are a choice. This sidesteps the ethical problems of "personalised" content while keeping the benefits.
2. Progressive disclosure, one URL. All variants live on the same page at the same address, so nothing is hidden on separate "for kids" pages, and links always work regardless of the reader's level.
3. Degrade gracefully. Without JavaScript, the default variant and all stretchtext content is shown. Search engines and the site search see all variants.
4. Honest about cost. Every adaptive page multiplies writing and maintenance effort by the number of variants. The experiment is evaluated accordingly; see the [communication strategy](https://mishmash.no/internal/communication-strategy/).

The reading levels, and how they map to tone, typical readers, and channels, are defined in the [communication strategy](https://mishmash.no/internal/communication-strategy/); the technical authoring guide is [[Adaptive Content]].

## Transparent, experimental use of AI

The site is developed *with* AI: drafting reading-level variants, writing code and automation, machine translation. This is deliberate and declared: machine translation is marked on the pages concerned, AI-assisted development is visible in the public commit history, and the [communication strategy](https://mishmash.no/internal/communication-strategy/) states the practice. Human editors review everything before publication and remain responsible for it, with one marked exception: the generated Nynorsk pages are published unreviewed, as an experiment in what the tools do on their own (see [[Nynorsk]]). For a centre that studies creative uses of AI, building its own channel this way is itself an experiment.

## An open, hackable site

- Static site, plain text. Jekyll + Markdown + YAML in a public GitHub repository. No database and no CMS accounts: a pull request is the editorial interface, and the whole site can be rebuilt from source by anyone.
- Student co-development. Students build alternative frontends (UI themes switched with `scripts/ui`) and backend automation (Python sync scripts); see [[Student Development]]. The production site is protected by CI checks, not by restricting who can try things.
- Three languages. English is the default; key sections are mirrored in Bokmål under `/no/…`, in line with the Norwegian Language Act, and a Nynorsk version is generated from the Bokmål under `/nn/…`, marked as such on every page. See [[Nynorsk]].
- Accessibility. Quality checks include HTML validation, pa11y accessibility scans at WCAG 2.1 level AAA (the law asks for level AA), and browser tests of the states a scan cannot reach (open menus, unfolded abbreviations, focused links, the names on event pictures); a theme can declare WCAG AAA and is then measured against it. Adaptive content must remain accessible (keyboard-operable switcher and stretchtext, sensible no-JS fallbacks).

## Why GitHub, and not a CMS?

The obvious choices for a Norwegian research centre would have been Vortex (the CMS used across Norwegian universities) or WordPress. Choosing a plain-text site in a public GitHub repository instead is partly practical, but for a centre working on AI it is also a conceptual statement.

The practical case:

- Version control and review. Every change is a commit; every substantial change can be a reviewed pull request; CI checks links, HTML, accessibility, and directory consistency before anything reaches mishmash.no.
- Automation-friendly. The nightly NVA/ORCID/Wikidata syncs, tag normalisation, and validation all operate on plain files. Against a CMS, each of these would be a fragile integration against someone else's API and permission model.
- No accounts, no lock-in. Contributors need a GitHub account, not an institution-specific CMS role. For a consortium spanning many institutions, Vortex would tie the centre's channel to one host institution's system; WordPress would add a database, plugins and constant security patching.
- Nothing to run. GitHub Pages serves static files; there is no server to maintain, break into, or migrate.

The conceptual case, which matters for an AI centre:

1. Content as data. Markdown and YAML are as machine-readable as they are human-readable. The whole site is a corpus that scripts and AI systems can operate on directly, which is what makes the adaptive content, the chat knowledge base, and the sync pipelines possible. A CMS hides content behind a database and an editing UI; here, the content *is* the database.
2. Provenance you can verify. With so much generated content, it matters to be able to prove who (or what) wrote each line. The git history is a complete, public audit trail of human and AI contributions, and the [AI colophon](https://mishmash.no/about/ai-colophon/) is only possible because of it. No CMS provides that.
3. Reproducibility. Anyone can rebuild the entire site from source. This applies the open-research values of the centre's science to its own communication.
4. A platform for human–machine co-creation. Pull requests put human editors, student developers, and AI assistance under one review process. The website can thereby be what the channel strategy calls "a development project in itself": an experiment in the kind of human–machine collaboration MishMash studies.

The trade-off: the entry barrier is higher than a CMS editing box. The mitigations are this wiki, which starts from no prior knowledge at [[Start Here]] and [[Your First Edit]], the automation that removes most routine editing, and declared AI assistance for the rest ([[Using GitHub Copilot]]).

## The experiments, in one list

| Experiment | Status | Where |
| --- | --- | --- |
| Adaptive reading levels | Live on the description page, the glossary and the seven work package pages, in all three languages | [[Adaptive Content]] |
| Stretchtext + shared glossary | Live on the same pages, and abbreviations unfold site-wide | [[Adaptive Content]] |
| Per-page provenance footer | Live site-wide: last edited, licence, data sources, AI support | [[Page Metadata]] |
| Publication stream as sound | Live at [/lab/soundscape/](https://mishmash.no/lab/soundscape/) | [[Site Features]] |
| AI-assisted site development (transparent) | Ongoing, declared per page and aggregated on the [AI colophon](https://mishmash.no/about/ai-colophon/) | [[Page Metadata]] |
| Student UI themes | Live, four themes published at [/ui/](https://mishmash.no/ui/) | [[Student Development]] |
| NVA/ORCID/Wikipedia sync | In production, nightly | [[Directory]], [[Scripts and Automation]] |
| Wikidata/Wikimedia integration | Live: identifiers resolved for people (via ORCID) and institutions (via Wikipedia); ROR identifiers, short names, websites, coordinates and Commons logos pulled into the directory; every entity page carries `sameAs` | this page, [[Directory]] |
| Chat interface over site content | Prototype live at [/chat/](https://mishmash.no/chat/), running in the browser | [[Site Features]] |
| Semantic search on the reader's device | Experiment live at [/lab/semantic-search/](https://mishmash.no/lab/semantic-search/): the index is embedded at deploy, the query in the browser, nothing sent anywhere | [[Site Features]] |
| Nynorsk mirror generated at build time | Live at `/nn/`, with a review path and the share measured on [/about/languages/](https://mishmash.no/about/languages/) | [[Nynorsk]] |
| Heritage objects in place | Live at [/lab/heritage/](https://mishmash.no/lab/heritage/): the National Library, DigitaltMuseum, Europeana, KulturNav and the shared authority register through their open APIs | [[Lab]] |
| The site as open data | Live at [/data/](https://mishmash.no/data/): people, institutions, projects, results, events, the glossary and the term list as JSON and CSV with their licences, and the centre's facts | [[Site Features]] |
| Provenance on generated images | Live: IPTC digital source type written at build and checked in CI | [[Scripts and Automation]] |
| Sound from Freesound, convolved in the browser | Live at [/lab/sound-actions/](https://mishmash.no/lab/sound-actions/): waveforms drawn from build-time measurements, so nothing is fetched until a reader presses play | [[Lab]] |
| A recording read by machine | Live at [/lab/opening-ceremony/](https://mishmash.no/lab/opening-ceremony/): the opening ceremony segmented by the centre's own toolbox, with what each channel contributed and where each failed | [[Lab]] |
| The site's own measurements published | Live: language share, page weight and carbon estimate, accessibility and Lighthouse scores | [[Deployment]] |

Coordination happens through [the MishMash website project](https://mishmash.no/projects/the-mishmash-website/).

## How this page has developed

- The Wikidata connector began as a planned direction and is in place for people and institutions; the write-back waits for a bot account.
- 26 September 2026: the default reading level became the advanced text, and the site gained its third language version earlier in September.

## Wikidata write-back status

The Wikidata integration currently pulls facts and identifiers and produces a read-only difference report. It does not write people or institution facts back to Wikidata. Person write-back remains blocked until the profile explicitly records `wikidata_writeback: true` for public-professional facts; `false` is opt-out and an unset field is unknown. A future bot write-back needs reviewed account, approval and opt-out tests.

## Privacy and measurement

The public privacy pages state that MishMash does not use visitor analytics, cookies or third-party tracking. Generated measurements of accessibility, page weight, language share and builds do not observe individual readers. Reader-journey counts or feedback collection should remain disabled until a specific communication question, a privacy-preserving service and the public disclosure are all approved.
