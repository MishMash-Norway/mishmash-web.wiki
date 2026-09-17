Python scripts live in `scripts/`. Install dependencies:

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r scripts/requirements.txt
```

Paths default to `site/` (see `scripts/repo_paths.py`). Full details: [scripts/README.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/scripts/README.md) in the repo.

## Directory and data sync

| Script | Purpose |
| --- | --- |
| `enrich_directory_from_nva.py` | Refresh people from NVA/ORCID (affiliation, tags, bio, publications, portrait, other projects). NVA is authoritative; ORCID only for people without an NVA profile. Guest/visiting affiliations are ignored (see [[Directory]]). Also discovers missing `urls.nva` (`--discover-nva`) |
| `sync_results_from_nva.py` | Sync MishMash publications to `site/_data/mishmash_results.yml` |
| `discover_orcid_public_search.py` | Fill remaining missing `urls.orcid` via the public ORCID search API, only when institution history matches |
| `assign_wps_from_mailing_lists.py` | Tag people with `wps` (WP1-WP7) from sympa mailing list dumps |
| `validate_directory.py` | Validate directory entries, roles, and bidirectional cross-links |
| `sync_directory_reciprocity.py` | Fix reciprocity in directory cross-links; normalise path-style slug lists |
| `merge_tags.py` | Merge similar tags using `config/tag_merge_map.yml` |
| `tag_merge.py` | The merge logic used by `merge_tags.py` |
| `sync_wikidata.py` | Resolve Wikidata identifiers and pull institution facts |
| `import_people_from_xlsx.py` (+ `import_people_xlsx_common.py`) | Import people from the participation-form and directory-form XLSX exports: consent filter, URLs, work packages, position, department, institution (resolved via institution aliases), tags. `--dry-run` first. See [[Directory]] |
| `fetch_nettskjema_export.py` | Download a form's Excel report through the Nettskjema API (participation form 625226 or directory update form 635360) into `temp/`, optionally running the people import; needs an API client, see `config/README.md` |
| `institution_short_names.py` | Derive institution short names |
| `directory_io.py`, `repo_paths.py` | Shared helpers — import these rather than reimplementing paths |

### Nightly CI

`.github/workflows/enrich-directory-people.yml` runs daily at 05:00 UTC and may push to `main`:

1. `enrich_directory_from_nva.py --discover-nva --discover-nva-loose --max-works 10`
2. `sync_results_from_nva.py`
3. `sync_wikidata.py`
4. `sync_directory_reciprocity.py`
5. `merge_tags.py`
6. `generate_daily_bubbles.py`
7. `validate_directory.py`
8. Commit changes under `site/_directory/`, `site/_data/` and `site/assets/images/`

NVA credentials: `config/README.md` — never commit credential files. GitHub Actions uses the repository secrets `NVA_CLIENT_ID` and `NVA_CLIENT_SECRET`.

### Enrich behaviour highlights

- Active affiliations only — inactive NVA affiliations are ignored
- Selected works — excludes lectures, media, and works where the person is NVA role Supervisor
- Other projects — active NVA projects only (ended projects filtered out)
- `name` and `title` — never overwritten by sync
- A failed NVA fetch skips the person (no ORCID fallback); expired access tokens are refreshed mid-run

## Events and partner data

| Script | Purpose |
| --- | --- |
| `import_meshups_from_xlsx.py` | MeshUp schedule spreadsheet → `site/_events/` (preview by default, `--write` to apply) |
| `fetch_partner_og_data.py` | Fill `og_title`/`og_description`/`og_image` for hand-entered `site/_data/partner_events.yml` entries |

Events and partner events are otherwise written by hand — see [[Adding Events]].

## Institution helpers

| Script | Purpose |
| --- | --- |
| `sync_institution_summaries.py` | Fill empty institution summaries from the Wikipedia article in `urls.wikipedia` |
| `link_institution_logos.py` | Copy a partner logo into `site/images/institutions/` and link it from the institution entry |
| `cleanup_partner_logos.py` | Tidy logo filenames in `assets/images/logos/partners/` |
| `fetch_partner_og_data.py` | Fetch link preview data from partner sites |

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

## Chat / knowledge base

| Script | Purpose |
| --- | --- |
| `build_knowledge_base.py` | Build `site/chat/knowledge.json` for the chat page. Runs at every deploy (`pages.yml`) |

## Site metadata and quality

| Script | Purpose |
| --- | --- |
| `generate_page_git_meta.py` | Last-edited dates from Git history → `site/_data/page_git_meta.yml`. Runs at deploy. See [[Page Metadata]] |
| `generate_ai_colophon_stats.py` | AI contribution statistics → `site/_data/ai_colophon.yml`. Runs at deploy |
| `check_readability.py` | LIX readability per reading level. Runs non-blocking in CI. See [[Adaptive Content]] |
| `nva_result_types.py`, `nva_publication_contributors.py` | Shared NVA parsing helpers |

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

Test files sit next to the scripts they cover, named `test_*.py`. The Web Quality Checks workflow runs all of them (except the credential check) on every push. Run one directly:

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
python3 scripts/test_nva_api_auth.py   # requires NVA credentials
```

New scripts should come with a `test_*.py` alongside them.

## Config files

| File | Purpose |
| --- | --- |
| `config/tag_merge_map.yml` | Canonical tag names and variants to merge |
| `config/nva-credentials.prod.json` | NVA API credentials (gitignored) |

## Listing thumbnails

`scripts/build_thumbnails.py` writes square WebP thumbnails for news, event and portrait images into `site/assets/images/thumbs/`; see [[Adding Images]]. It runs nightly after the directory sync.

## Form issues to pull requests

`scripts/issue_to_pr.py <issue>` turns a news, event or MeshUp form issue into a branch and pull request; `--dry-run` prints the file it would write. It needs the GitHub CLI logged in. Anything it could not parse is left as a `CHECK` comment in the front matter for the maintainer.

## Reports against the web of knowledge

Two read-only scripts write Markdown reports and change nothing:

- `scripts/report_wikidata_diff.py` compares every person and institution that has a Wikidata item with Wikidata: facts that differ, facts Wikidata has that the site could pull, and facts the site has that a reviewed bot could write back.
- `scripts/report_openalex.py` takes every DOI in the results list and reports what OpenAlex (open-access status, citations, abstracts, topics) and Crossref (licences) would add.

Both take `--out file.md`.

## Nynorsk mirror

`scripts/build_nynorsk.py` generates the `/nn/` pages from `site/no/` with Apertium before every build; see [[Nynorsk]].

## Open data files

`scripts/build_open_data.py` writes the JSON and CSV files under `site/data/` before every build; the files are ignored by git. `scripts/measure_languages.py` writes the language share used on `/about/languages/`. Both run in the same CI step as the Nynorsk generator.

## Zenodo deposits

`scripts/sync_results_from_zenodo.py` runs nightly after the NVA sync and writes `site/_data/zenodo_records.yml`: every record in the [MishMash community on Zenodo](https://zenodo.org/communities/mishmash/) and every deposit that names the Research Council grant 357438, deduplicated by DOI and marked when NVA already lists it. The results page shows them under datasets and software, and the open data results file includes them. To be listed, a member deposits in the community or fills in the grant in Zenodo's funding field.

## Provenance markers on generated images

Images the site generates are listed in `site/_data/generated_images.yml` with their IPTC digital source type (`algorithmicMedia` for script-drawn images, `trainedAlgorithmicMedia` for anything an AI model makes). `scripts/image_provenance.py --mark` writes the marker, the creator, the licence and the terms link into each file (SVG directly, raster files through exiftool); `--check` runs in the quality checks and fails when a listed file lacks its marker. The daily bubbles generator embeds the marker itself. Add a row to the list whenever a new generated image joins the site.
