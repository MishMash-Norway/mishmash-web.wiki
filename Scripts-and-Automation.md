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
| `enrich_directory_from_nva.py` | Refresh people from NVA/ORCID (affiliation, tags, bio, publications, portrait, other projects) |
| `sync_results_from_nva.py` | Sync MishMash publications to `site/_data/mishmash_results.yml` |
| `fill_missing_nva_orcid.py` | Add missing `urls.nva` / `urls.orcid` from NVA only |
| `discover_orcid_public_search.py` | Fill remaining missing `urls.orcid` via the public ORCID search API, only when institution history matches |
| `assign_wps_from_mailing_lists.py` | Tag people with `wps` (WP1-WP7) from sympa mailing list dumps |
| `validate_directory.py` | Validate directory entries, roles, and bidirectional cross-links |
| `generate_directory_governance.py` | Generate people/institutions from board, council, WP leaders |
| `sync_directory_reciprocity.py` | Fix reciprocity in directory cross-links; normalise path-style slug lists |
| `import_directory_survey_csv.py` | Legacy survey importer — **do not run**; kept only for two helpers used by `assign_wps_from_mailing_lists.py`. See scripts/README.md |
| `merge_tags.py` | Merge similar tags using `config/tag_merge_map.yml` |
| `tag_merge.py` | The merge logic used by `merge_tags.py` |
| `sync_wikidata.py` | Resolve Wikidata identifiers and pull institution facts |
| `generate_directory_entries.py` | Create directory entries in bulk |
| `import_people_from_xlsx.py` (+ `import_people_xlsx_common.py`, `import_people_from_xlsx_all.py` wrapper) | Import people from the participation-form and directory-form XLSX exports: consent filter, URLs, work packages, position, department, institution (resolved via institution aliases), tags. `--dry-run` first. See [[Directory]] |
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

## Event fetching

| Script | Purpose |
| --- | --- |
| `fetch_uio_events.py` | Scrape UiO/Ritmo event pages → `site/_events/` |
| `fetch_rss_to_events.py` | RSS feed → event Markdown |
| `fetch_partner_ai_events.py` | Crawl partner sites → `site/_data/partner_events.yml` |

## Institution helpers

| Script | Purpose |
| --- | --- |
| `sync_institution_wikipedia.py` | Wikipedia summaries for institutions |
| `sync_institution_websites.py` | Institution website URLs |
| `sync_institution_summaries.py` | Sync institution summary text |
| `link_institution_logos.py`, `download_partner_logos.py` | Logo assets |
| `retry_failed_logos.py`, `cleanup_partner_logos.py` | Repair and tidy logo downloads |
| `find_institutional_websites.py` | Locate institution websites |
| `fetch_partner_og_data.py` | Fetch link preview data from partner sites |

## Images and assets

| Script | Purpose |
| --- | --- |
| `make_portraits_transparent.py` | Remove portrait backgrounds |
| `convert_portraits_to_greyscale.py` | Greyscale portraits |
| `compress_large_portraits.py` | Compress oversized portraits |
| `combine_image_slices.py` | Combine two images side by side |
| `make_qr_code.py` | QR codes for internal pages |
| `generate_bubble_gifs.sh` | Animated bubble logo variants |
| `generate_daily_bubbles.py` | Daily bubble artwork, run by the nightly sync |
| `make_drawings_of_portraits.py` | Drawing-style portrait variants |
| `svg_to_ico.py`, `find_svg_ico.py` | Favicon generation |

## Chat / knowledge base

| Script | Purpose |
| --- | --- |
| `build_knowledge_base.py` | Build JSON knowledge base for the AI chat interface |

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
./scripts/ui build artsy --baseurl /ui/artsy
```

The deploy workflow uses `list` and `build` to publish every theme at `/ui/<name>/`. See [[Student Development]].

## Tests

Test files sit next to the scripts they cover, named `test_*.py`. Run one directly:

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
