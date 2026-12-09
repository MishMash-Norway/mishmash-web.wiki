Python scripts live in `scripts/`. Install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r scripts/requirements.txt
```

Run the scripts from that environment, never from the system Python with packages installed globally. Paths default to `site/` (see `scripts/repo_paths.py`). Full details: [scripts/README.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/scripts/README.md) in the repo.

## Directory and data sync

| Script | Purpose |
| --- | --- |
| `enrich_directory_from_nva.py` | Refresh people from NVA/ORCID (affiliation, tags, bio, publications, portrait, other projects). NVA is authoritative; ORCID only for people without an NVA profile. Guest/visiting affiliations are ignored (see [[Directory]]). Also discovers missing `urls.nva` (`--discover-nva`) |
| `sync_results_from_nva.py` | Sync MishMash publications to `site/_data/mishmash_results.yml`; how it works, for other centres: [[Showing NVA Results on a Website]] |
| `discover_orcid_public_search.py` | Fill remaining missing `urls.orcid` via the public ORCID search API, only when institution history matches |
| `assign_wps_from_mailing_lists.py` | Tag people with `wps` (WP1–WP7) from Sympa mailing list dumps |
| `validate_directory.py` | Validate directory entries, roles, and bidirectional cross-links |
| `sync_directory_reciprocity.py` | Fix reciprocity in directory cross-links; normalise path-style slug lists |
| `merge_tags.py` | Merge similar tags using `config/tag_merge_map.yml` |
| `tag_merge.py` | The merge logic used by `merge_tags.py` |
| `sync_wikidata.py` | Resolve Wikidata identifiers; pull institution facts (coordinates, logo, website, ROR, short name) and fill `urls.ror` and `urls.website` where an entry has none |
| `sync_research_catalogue.py` | Harvest 12 Research Catalogue portals over OAI-PMH, match exposition creators against the directory by name and alias, enrich each hit through the portal search JSON, and write `site/_data/research_catalogue.yml`. Cover images are downloaded to `site/assets/images/expositions/` only when the work carries a Creative Commons licence. Nightly |
| `report_wikidata_diff.py` | Read-only report: where the directory and Wikidata disagree, what can be pulled, and which people have opted in, out or remain unknown for write-back |
| `enrich_results_from_openalex.py` | For every result with a DOI, ask OpenAlex (CC0) for the open-access status and the best free copy, and Crossref for the publisher's licence → `site/_data/results_openalex.yml`, read by the result card. Abstracts are deliberately not taken. Nightly |
| `report_openalex.py` | Read-only report: what OpenAlex and Crossref would add to the results that carry a DOI |
| `import_people_from_xlsx.py` (+ `import_people_xlsx_common.py`) | Import people from the participation-form and directory-form XLSX exports: consent filter, URLs, work packages, position, department, institution (resolved via institution aliases), tags. `--dry-run` first. See [[Directory]] |
| `fetch_nettskjema_export.py` | Download a form's Excel report through the Nettskjema API (participation form 625226 or directory update form 635360) into `temp/`, optionally running the people import; needs an API client, see `config/README.md` |
| `institution_short_names.py` | Derive institution short names |
| `wikidata_centre_statements.py` | Write the QuickStatements batch that creates the centre's Wikidata item from `site/_data/centre.yml` and the directory (`--out`); a person pastes it into QuickStatements, and nothing is sent from the script |
| `directory_io.py`, `repo_paths.py` | Shared helpers: import these rather than reimplementing paths |

### Nightly CI

`.github/workflows/enrich-directory-people.yml` runs daily at 05:00 UTC and may push to `main`:

1. `enrich_directory_from_nva.py --discover-nva --discover-nva-loose --max-works 10`
2. `sync_results_from_nva.py`, then `enrich_results_from_openalex.py` (open-access status; non-blocking)
3. `sync_research_catalogue.py`, then `fetch_member_feeds.py`
4. `sync_wikidata.py`
5. `fetch_centre_funding.py` (non-blocking)
6. `sync_directory_reciprocity.py`
7. `merge_tags.py`
8. `generate_daily_bubbles.py`
9. `image_provenance.py --mark`
10. `build_thumbnails.py`, then `build_partner_thumbnails.py`
11. `validate_directory.py`
12. Commit changes under `site/_directory/`, `site/_data/`, `site/_events/` and the portrait, thumbnail, partner-thumbnail, daily-bubble and exposition image folders; the job refuses to push anything outside those paths
13. Start the deploy with `gh workflow run pages.yml`, since a push with the workflow's own token starts no other workflow

NVA credentials: `config/README.md`. Never commit credential files. GitHub Actions uses the repository secrets `NVA_CLIENT_ID` and `NVA_CLIENT_SECRET`.

### Enrich behaviour highlights

- Active affiliations only: inactive NVA affiliations are ignored
- Selected works: excludes lectures, media, and works where the person is NVA role Supervisor
- Other projects: the ongoing NVA projects the person takes part in, as listed on their research profile (status ACTIVE); a project linked only through a co-authored result is not included
- `name` and `title`: never overwritten by sync
- A failed NVA fetch skips the person (no ORCID fallback); expired access tokens are refreshed mid-run

## Events and partner data

| Script | Purpose |
| --- | --- |
| `import_meshups_from_xlsx.py` | MeshUp schedule spreadsheet → `site/_events/` (preview by default, `--write` to apply) |
| `fetch_partner_og_data.py` | Fill `og_title`/`og_description`/`og_image` for hand-entered `site/_data/partner_events.yml` entries. Run by hand after adding a record, before `build_partner_thumbnails.py` |
| `build_opening_transcript.py` | Build the opening ceremony transcript pages from the caption files, as unpublished drafts (`published: false`) |
| `sympa_additions_from_form.py` | List the form respondents to add to the mailing lists (`--xlsx`, `--since`, `--open` to open each list's add page with its block on the clipboard). Everyone who submits the form is listed; the directory question only decides what is shown on the website |
| `nva_project_managers.py` | Show which work package leaders are missing as local managers of the NVA project and write the payload (`--write` sends it; the site's token is read-only, so the change is made in the NVA interface) |

Events and partner events are otherwise written by hand; see [[Adding Events]].

## Institution helpers

| Script | Purpose |
| --- | --- |
| `sync_institution_summaries.py` | Fill empty institution summaries from the Wikipedia article in `urls.wikipedia`. It skips an entry that already has a summary, which protects hand-written text and also means a one-line stub blocks the real article for ever. Pass `--force --slug <slug>` to replace a stub |
| `sync_institution_registers.py` | Take the register identifiers that already exist: the Norwegian organisation number and the ROR identifier from Wikidata, and the country. Writes `urls.brreg` only when Enhetsregisteret's own website agrees with the directory's, compared on the organisation's own label so that `ntnu.no` and `ntnu.edu` are one body while `simula.no` and `simulamet.no` are two. Wikidata records the number of a legal entity, and a centre inside a university or a foundation is not one, so anything it cannot confirm is printed for a person |
| `link_institution_logos.py` | Copy a partner logo into `site/images/institutions/` and link it from the institution entry |
| `cleanup_partner_logos.py` | Tidy logo filenames in `assets/images/logos/partners/` |

## Images and assets

| Script | Purpose |
| --- | --- |
| `make_portraits_transparent.py` | Remove portrait backgrounds |
| `compress_large_portraits.py` | Compress oversized portraits |
| `combine_image_slices.py` | Combine two images side by side |
| `make_qr_code.py` | QR codes for internal pages |
| `generate_bubble_gifs.sh` | Animated bubble logo variants |
| `generate_daily_bubbles.py` | Daily bubble artwork, run by the nightly sync |
| `svg_to_ico.py` | Favicon generation |
| `build_thumbnails.py` | Square WebP thumbnails for the news, events, portraits and illustrations folders, into `site/assets/images/thumbs/`. Nightly, and committed |
| `build_partner_thumbnails.py` | Copy each partner picture once as a small WebP served from this site, and record its source on the entry (issue #73). Reading AVIF needs `pillow-avif-plugin`, which is in `requirements.txt` |
| `build_icons.py`, `build_identity_logo.py` | Regenerate the icon catalogue and the animated wordmark. See [[Visual Identity and Theming]] |
| `report_partner_image_terms.py` | Read what each partner site says about reuse of its pictures (`--out`, `--delay`); a report only |
| `build_avif.py` | AVIF variants of large photographs, served through `<picture>`. At deploy |
| `image_provenance.py` | Write and check the IPTC digital source type on generated images (`--mark`, `--check`) |

## Chat / knowledge base

| Script | Purpose |
| --- | --- |
| `build_knowledge_base.py` | Build `site/chat/knowledge.json` for Ask MishMash: one passage per section, each with the address of the page it comes from. Runs at every deploy (`pages.yml`) |
| `eval_chat_retrieval.mjs` | Score the retrieval against `tests/chat/questions.json` and check the two tokenizers still agree. The script's own floor is 80 per cent; CI runs it with `--min 0.9`, in a blocking job |

## Site metadata and quality

| Script | Purpose |
| --- | --- |
| `generate_page_git_meta.py` | Last-edited dates from Git history → `site/_data/page_git_meta.yml`. Runs at deploy. See [[Page Metadata]] |
| `generate_ai_colophon_stats.py` | AI contribution statistics → `site/_data/ai_colophon.yml`. Runs at deploy |
| `check_readability.py` | LIX readability per reading level. Runs non-blocking in CI. See [[Adaptive Content]] |
| `check_dashes.py` | Report spaced dashes and lone em dashes in the site's own prose, a common sign of machine-drafted text. Decodes `&mdash;` first, ignores quoted titles and synced records, and lists its accepted exceptions with a reason for each. Blocking in CI. See [[Markdown Basics]] |
| `check_terminology.py` | Every glossary entry has its term in English, Bokmål and Nynorsk and a standard text in English and Bokmål. Blocking in CI. See [[Terminology]] |
| `check_event_alt.py` | Every picture of a person on an event page names them, against the directory and the page text; a collage names each person, as `A (left) and B (right)`. Blocking in CI |
| `fetch_centre_funding.py` | Fetches the amount granted, the programme and the years from the Research Council's project database into `site/_data/centre_funding.yml`, which the facts page and the front page's structured data read. Runs nightly |
| `check_event_offsets.py` | Every event's `date` and `end_date` carry Oslo's UTC offset for that day, +01:00 outside summer time. Blocking in CI |
| `check_event_jsonld.py` | Every built event page describes itself as a schema.org Event with a name, start date and location, not as the BlogPosting jekyll-seo-tag writes for a dated page. Runs after the build; blocking in CI |
| `check_contrast.mjs` | Measure the text colours in the states a page scan cannot reach: the focused skip link, an open menu, a search result. Measures at level AAA, 7:1, by default; `--level AA` measures at the legal baseline, 4.5:1 (`--base`, `--site`, `--list`). Blocking in CI |
| `measure_aaa.mjs` | How far a site is from WCAG AAA: contrast at 7:1, targets under 44 pixels, lines over 80 characters (`--prefix`, `--fail`, `--target-min 24`). Blocking for the main site on contrast, line length and targets under 24 pixels, with targets under 44 reported; blocking on all of AAA for a theme that declares it |
| `check_liquid_conditions.py` | Report a condition that mixes `and` with `or`, which Liquid reads from the right and does not mean what it looks like, and a `where_exp` filter written with a boolean. Blocking in CI. See [[When Things Go Wrong]] |
| `nva_result_types.py`, `nva_publication_contributors.py` | Shared NVA parsing helpers |
| `measure_languages.py` | Count the words per language in the page sources → `site/_data/language_share.yml`, shown on `/about/languages/` |
| `subset_fonts.py` | Rewrite the font files inside `_site` with only the characters the built site uses, read from the HTML, the search index and the open data, plus a safety set for Norwegian, Sami and Kven letters and common punctuation. 450 kB to 201 kB. The sources under `site/assets/fonts/` are never touched. At deploy, after the build |
| `measure_page_weight.mjs` | Weigh a set of built pages in a headless browser with an empty cache, against a server that compresses text as GitHub Pages does, and estimate the carbon per visit → `_site/data/page-weight.json`, shown on the AI colophon. Counts everything a reader of the whole page is sent, but not the slides a carousel keeps hidden and not pictures hotlinked from other sites. Needs Playwright and its Chromium |
| `build_open_data.py` | Build the JSON and CSV files at `/data/` from the directory, results and events |
| `build_embeddings.mjs` | Embed the search index for the on-device semantic search (Node, not Python) |
| `build_nynorsk.py` | Generate the Nynorsk mirror from the Bokmål pages. See [[Nynorsk]] |
| `compare_nynorsk_reviews.py` | Compare agent reviews of the generated Nynorsk with each other and with a person's corrected page, as recall and precision per threshold, agent and category (issue #78); reads `temp/nynorsk-review/` |
| `fetch_terms_termportalen.py` | Fill `terms.yml` from Termportalen (UHR's termbase, the AI termbase). See [[Terminology]] |
| `issue_to_pr.py` | Turn an accepted issue-form submission into a branch and a pull request |

## The `ui` theme switcher

`scripts/ui` is a shell script, not Python:

```bash
./scripts/ui list
./scripts/ui new group-a
./scripts/ui serve techy
./scripts/ui build bubbles --baseurl /ui/bubbles
```

The deploy workflow uses `list` and `build` to publish every theme at `/ui/<name>/`. See [[Student Development]].

## Tests

Test files sit next to the scripts they cover, named `test_*.py`. The Web Quality Checks workflow runs all of them (except the credential check) on every push to `main` and every pull request. Run one directly:

```bash
python3 scripts/test_tag_merge.py
python3 scripts/test_directory_sync.py
python3 scripts/test_import_people_xlsx.py
python3 scripts/test_check_readability.py
python3 scripts/test_sync_wikidata.py
python3 scripts/test_page_git_meta.py
python3 scripts/test_generate_ai_colophon_stats.py
python3 scripts/test_nva_result_types.py
python3 scripts/test_nva_selected_works.py
python3 scripts/test_nva_enrich_person.py
python3 scripts/test_nva_other_projects.py
python3 scripts/test_nva_name_search.py
python3 scripts/test_nva_publication_contributors.py
python3 scripts/test_orcid_work_types.py
python3 scripts/test_build_nynorsk.py
python3 scripts/test_measure_languages.py
python3 scripts/test_build_open_data.py
python3 scripts/test_subset_fonts.py
python3 scripts/test_enrich_results_from_openalex.py
python3 scripts/test_sync_research_catalogue.py
python3 scripts/test_image_provenance.py
python3 scripts/test_issue_to_pr.py
python3 scripts/test_chat_tokenizer.py
python3 scripts/test_check_event_alt.py
python3 scripts/test_check_event_jsonld.py
python3 scripts/test_check_event_offsets.py
python3 scripts/test_fetch_centre_funding.py
python3 scripts/test_check_terminology.py
python3 scripts/test_compute_access.py
python3 scripts/test_fetch_member_feeds.py
python3 scripts/test_institution_matching.py
python3 scripts/test_nva_guest_affiliations.py
python3 scripts/test_translations.py
python3 scripts/test_career_stages.py
python3 scripts/test_wikidata_centre_statements.py
python3 scripts/test_nva_api_auth.py   # requires NVA credentials
python3 scripts/test_report_wikidata_diff.py
```

New scripts should come with a `test_*.py` alongside them.

## Config files

| File | Purpose |
| --- | --- |
| `config/tag_merge_map.yml` | Canonical tag names and variants to merge |
| `config/nva-credentials.prod.json`, `nva-credentials.test.json` | NVA API credentials per environment (gitignored); `nva-credentials.example.json` shows the shape |
| `config/nettskjema-credentials.json` | Nettskjema API credentials for the form export (gitignored) |

## Scripts that run at deploy

These write files that git ignores, so the built site has them but the repository does not. Run them locally in this order if you want the full site on your own machine:

```bash
python3 scripts/build_nynorsk.py        # /nn/ from site/no/ (needs apertium, else the public service)
python3 scripts/measure_languages.py    # the language share on /about/languages/
python3 scripts/build_open_data.py      # the JSON and CSV at /data/
python3 scripts/build_avif.py           # AVIF variants of large photographs
bundle exec jekyll build --trace
python3 scripts/subset_fonts.py         # cut the fonts in _site to the characters used
node scripts/measure_page_weight.mjs    # page weight and carbon, after the build
node scripts/build_embeddings.mjs       # embeddings for /lab/semantic-search/ (npm ci first)
```

Details of each are in the tables above and in [[Nynorsk]], [[Lab]] and [[Deployment]].

## Lab pieces with a build step

| Script | Purpose |
| --- | --- |
| `sync_freesound.py` | Collect the facts about a set of Freesound sounds without an API key, into `site/_data/freesound.yml`. It also decodes each preview once with ffmpeg and stores 128 peaks and a duration, so `/lab/sound-actions/` can draw a waveform from stored numbers, and a reader who does not play a sound sends no request to Freesound |
| `build_term_atlas.py` | Read Termportalen's termbase for artificial intelligence and `site/_data/terms.yml` into `site/lab/term-atlas/terms.json` for `/lab/term-atlas/`: the terms in three languages, the definitions, the links between them, how far Bokmål and Nynorsk part, and what Apertium makes of each term. One request a second, as in `fetch_terms_termportalen.py` |
| `build_opening_analysis.py` | Take what `/lab/opening-ceremony/` needs from the avsegmenter output, which lives outside this repository because the recording and its caches are several gigabytes. Reduces every measured track to one point per ten seconds on a shared time axis, writes the three strips at one common height, and omits a curve that never moves rather than draw a straight line where a reader expects a measurement. `--report` prints what the curves say per part, which is where the page's numbers come from |

## Reports that change nothing

`sync_courses_from_dbh.py` proposes candidate courses for the course directory from DBH's open table of courses at the partner institutions, matched by keyword, and writes them to `temp/` for review (issue #77); it changes nothing on the site.

`report_wikidata_diff.py` and `report_openalex.py` only read. Both take `--out file.md` and write Markdown; their findings are in the comments on issues #45 and #49.

`report_nb_media_access.py` asks what a page on another site can get from the National Library. Without options, it counts what is freely viewable per media type and reads one IIIF manifest each. `--rights` asks whether a recording is ever marked as out of copyright. `--list-old-music` writes every music record the catalogue dates before 1930, walked a year at a time because a single query for four decades stops paging part way through. The browser half of the question is `tests/nb-media-access.mjs`. Findings are in the comments on issue #74.

## Provenance on generated images

Images the site generates are listed in `site/_data/generated_images.yml` with their IPTC digital source type (`algorithmicMedia` for a script, `trainedAlgorithmicMedia` for an AI model). `image_provenance.py --mark` writes the marker, creator, licence and terms link into each file; `--check` runs in the quality checks and fails when one is missing. Add a row whenever a new generated image joins the site.

## How this page has developed

- September 2026: the first Wikidata and OpenAlex difference reports were posted on issues #45 and #49, and the National Library check on issue #74 found no recording marked out of copyright.
- 26 September 2026: the tables caught up with the scripts added in September (terminology, event pictures, contrast, AAA, partner pictures, the transcript, the mailing list helper).
- 6 November 2026: the term atlas, the Nynorsk review comparison, the DBH course candidates and the Wikidata batch for the centre were added to the tables, with the grant step and the deploy dispatch in the nightly list and `check_contrast.mjs` at level AAA by default.

## Social publishing drafts

`scripts/prepare_social_posts.py` prepares Mastodon and Bluesky drafts from news and event front matter. It supports kind, date and result limits and makes no network requests or posts. It is safe to run before account credentials or an opt-in publishing workflow exist.
