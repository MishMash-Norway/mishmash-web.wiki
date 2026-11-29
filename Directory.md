The directory is a Jekyll collection recording people, institutions, and projects associated with MishMash. Entries live under `site/_directory/` and are published at clean URLs (`/people/…`, `/institutions/…`, `/projects/…`).

The counts move: people arrive through the form import and projects by hand, and the nightly sync fills the entries in rather than creating them. Count with `ls -p site/_directory/people | grep / | grep -vc _template`, and the same for `institutions` and `projects`. Measured on 6 November 2026: 251 people, 65 institutions and 39 projects. `/people/` itself redirects to the who section of the description page.

For AI-assisted directory work, use the repository's [CONTENT_HANDOVER.yml](https://github.com/MishMash-Norway/mishmash-web/blob/main/CONTENT_HANDOVER.yml). It records the person-entry fields, slug and cross-link rules, fields overwritten by the nightly NVA/ORCID sync, and the relevant validation commands.

## Structure

```
site/_directory/
├── people/
│   ├── _template/index.md       # Template for new entries
│   └── {slug}/index.md          # One folder per person
├── institutions/
│   ├── _template/index.md
│   └── {slug}/index.md
└── projects/
    └── {slug}/index.md
```

Each entry is a Markdown file with YAML front matter. Body content is optional.

## Published URLs

| Type | Permalink | Legacy redirect |
| --- | --- | --- |
| Person | `/people/{slug}/` | `/directory/people/{slug}/` |
| Institution | `/institutions/{slug}/` | `/directory/institutions/{slug}/` |
| Project | `/projects/{slug}/` | none |

## Cross-links

Reference related entries by slug in list fields (`people`, `institutions`, `projects`):

```yaml
people:
  - alexander-refsum-jensenius
  - eirik-sorbo
```

Do not use path-style references like `/people/alexander-refsum-jensenius/`. The validator warns about these; `sync_directory_reciprocity.py` normalises them on save during the nightly sync.

Links must be bidirectional: if an institution lists a person, that person must list the institution (and likewise for projects).

## Person entry (example)

New entries start from `site/_directory/people/_template/`, which carries the full field list.

```yaml
---
published: false                  # Remove or set true when the entry is ready
type: person
slug: alexander-refsum-jensenius
permalink: /people/alexander-refsum-jensenius/
name: Alexander Refsum Jensenius
title: Alexander Refsum Jensenius
position: Professor
department:
institution: university-of-oslo
institutions:
  - university-of-oslo
affiliation_units: []
nva_affiliations: []
projects: []
wps: []
roles:
  - Board Leader
urls:
  personal_website: ''
  institutional_website: https://www.uio.no/...
  github:
  linkedin:
  orcid: https://orcid.org/...
  nva: https://nva.sikt.no/...
  wikidata:
  youtube:
  mastodon:
  instagram:
aliases: []
# Give a feed and the five newest posts appear on your own directory page,
# collected nightly; a Hugo site usually has one at /index.xml
feeds: []
# Consent to appear in the directory; the membership form counts for the
# basic scope, a portrait needs a separate yes
consent:
  date:
  scope: directory
# Leave unset until the person explicitly opts in.
wikidata_writeback:
tags: []
search_keywords: []
selected_works: []
source_mentions: []
summary:
layout: person
redirect_from:
  - /directory/people/alexander-refsum-jensenius/
---
```

`layout` is set automatically for everything under `_directory/people`, so it can be omitted.

`published: false` keeps a draft entry out of the built site. The template ships with it set, so remove it or set it to `true` when the entry is ready.

Entries may also carry an optional `page_about` block controlling the "About the page" footer. See [[Page Metadata]].

## Governance roles

The `roles` field is curated by hand and drives the filters on `/lab/people-network/`. The canonical list is defined in `scripts/validate_directory.py`, and it is Title Case throughout.

| Role | Used for |
| --- | --- |
| `Member` | Consortium members who are not work package leaders |
| `Work Package Leader` | The leaders listed in `site/_data/work_packages.yml` |
| `Council Member` | Scientific council |
| `Board Member`, `Board Leader` | Board of directors |
| `Director`, `Deputy Director`, `Research Advisor`, `Administrative Coordinator` | Centre leadership |
| `Associate Member`, `Affiliate Member` | External stakeholders |

Lowercase second words are deprecated and produce a validator warning naming the replacement: `Work package leader`, `Council member`, `Board member`, `Deputy director`, `Research advisor`, `Administrative coordinator`, `Associate member` and `Affiliate member`. So are `Full member`, which becomes `Member`, and `Work Package Leader Group member`, which becomes `Work Package Leader`.

Work package leaders are identified from `work_packages.yml` rather than from `roles` alone. Anyone listed there must also carry `Work Package Leader` in `roles`, or the validator warns.

## Institution entry (example)

```yaml
---
type: institution
slug: university-of-oslo
name: University of Oslo
short_name: UiO
people:
  - alexander-refsum-jensenius
projects: []
urls:
  website: https://www.uio.no/english/
  wikipedia: https://en.wikipedia.org/wiki/University_of_Oslo
  wikidata: https://www.wikidata.org/wiki/Q486156
  ror: https://ror.org/01xtthb56
  brreg: https://virksomhet.brreg.no/nb/oppslag/enheter/971035854
layout: page
permalink: /institutions/university-of-oslo/
---
```

## Wikidata

`python3 scripts/sync_wikidata.py` resolves Wikidata QIDs into `urls.wikidata`, with people matched exactly via ORCID (P496) and institutions via their English Wikipedia article, and pulls basic institution facts (coordinates, logo, website, inception) into `site/_data/wikidata_institutions.yml`. Ambiguous ORCID matches (duplicate Wikidata items) are skipped with a warning. Person pages show a Wikidata icon; institution pages link Wikidata next to Wikipedia.

## Wikidata write-back consent

`scripts/report_wikidata_diff.py` is read-only and reports opt-in, opt-out and unknown write-back candidates. Set `wikidata_writeback: true` only after explicit consent for public-professional facts. Set `false` to record an opt-out. Leave it unset when consent is unknown.

No person or institution fact is written to Wikidata by the current pull sync or report. A future write-back needs a reviewed bot account, a separate approval step and tests for excluded people.

## Register identifiers

An institution page carries four pointers beside its website: Wikipedia, Wikidata, ROR and, for a Norwegian body, Enhetsregisteret. `python3 scripts/sync_institution_registers.py` fills the last three from Wikidata, which already records the Norwegian organisation number as property P2333 for most of them, along with the country.

Searching Enhetsregisteret by name does not work. It returned an unrelated company registered that year for one centre, and a chamber choir for a festival. The script never matches on name; it takes the number from Wikidata and then checks that the register's own website agrees with the directory's.

Wikidata records the number of a legal entity. A research centre inside a university or a foundation is not one, so the number recorded against it may be its parent's. Two entries here are in that position, and the check flags them instead of filing a centre under its owner. Anything the script cannot confirm is printed for a person rather than written.

## Register facts

Verified Norwegian register facts are stored under `register` in an institution entry:

```yaml
register:
  founded: "1991"
  industry: "Forskning og eksperimentell utvikling"
  employees: 42
  legal_form: "Stiftelse"
```

The values come from Enhetsregisteret through `scripts/sync_institution_registers.py`. It writes facts only after the organisation number has resolved and its own website agrees with the institution entry. Ambiguous parent-entity cases are left for a person. These facts improve thin pages without inventing an encyclopaedic description.

## NVA and ORCID sync

Many person fields are refreshed nightly from [NVA](https://nva.sikt.no/) (and ORCID as fallback) by `scripts/enrich_directory_from_nva.py`. GitHub Actions workflow: `.github/workflows/enrich-directory-people.yml`.

Overwritten when `urls.nva` is set:
- `position`, `department`, `institution`, `institutions`, `nva_affiliations` (active affiliations only; guest and visiting roles are ignored)
- `tags`, `search_keywords`, `summary`, `selected_works`, `other_projects`
- `urls.institutional_website`, `urls.nva`, `urls.orcid`
- `image` (portrait download)

Guest and visiting affiliations (NVA role labels containing *guest*, *gjest*, or *visiting*) are courtesy affiliations, not real ones. The script filters them out before choosing the primary affiliation and the institution list, and it removes stale guest data written by earlier imports: the guest entry in `nva_affiliations`, the guest institution from `institutions` (and from `institution`), the guest `position`/`department` when no real position replaces them, and the person from the guest institution's `people` list (otherwise `sync_directory_reciprocity.py` would copy the institution back). A person whose only NVA affiliation is a guest role therefore ends up with an empty `position` and `institution`; add the real employer by hand if it is known, NVA will not overwrite it. Tests: `scripts/test_nva_guest_affiliations.py`.

Preserved for manual curation:
- `name`, `title`, `slug`
- `roles`, `projects`, `source_mentions`
- Social URLs (`github`, `linkedin`, `youtube`, …)
- Markdown body

### Selected works filtering

`selected_works` on person profiles excludes:

- Lectures and conference lectures, media appearances, and letters to the editor
- Works where the profile holder is listed in NVA as Supervisor, or on theses (master's, PhD, etc.) with any non-author role such as RoleOther

The enrich script scans all NVA results for the person, then keeps the 10 most recent eligible works (not the first 10 in API order).

### Other projects

`other_projects` lists the ongoing NVA research projects the person takes part in, as listed on their [NVA research profile](https://nva.sikt.no/) (excluding MishMash). The sync asks NVA for the projects that have the person as a participant and keeps those with status ACTIVE. A project linked only through a co-authored result is not included.

To add a person: copy `site/_directory/people/_template/`, set `slug`, `name` and `urls.orcid`, and `urls.nva` if the person has a profile, then run enrich locally or wait for the nightly job. Every member needs an ORCID; board and council members are exempt. `validate_directory.py` fails on a published member without one, except the people listed in `site/_data/orcid_pending.yml`, who lacked one on 6 November 2026 and are reported as warnings. That list only shrinks: remove a line when the ORCID arrives, and never add one.

```bash
python3 scripts/enrich_directory_from_nva.py --discover-nva --discover-nva-loose --max-works 10
python3 scripts/enrich_directory_from_nva.py --slug some-person --dry-run
```

The nightly enrich run discovers missing `urls.nva` by name and institution (`--discover-nva`) and copies the ORCID iD linked from the NVA profile. For people with no NVA profile, or an NVA profile without an ORCID identifier, run `scripts/discover_orcid_public_search.py`, which queries the public ORCID registry directly and only fills `urls.orcid` when a candidate's ORCID employment history overlaps the person's known institution or department. Ambiguous or unverifiable candidates are printed for manual review rather than applied.

```bash
python3 scripts/discover_orcid_public_search.py --dry-run
```

### Fields the sync must leave alone

When a person asks for a position or biography that their NVA or ORCID record does not yet carry, set the fields by hand and list them under `locked_fields`, for example `locked_fields: [position, summary]`. `enrich_directory_from_nva.py` then leaves those fields as they are. Ask the person to update the record as well, and remove the lock once the record agrees, so the sync takes over again.

## Governance roles and WP leaders

Board, council and WP-leader roles are maintained by hand in each person's `roles`. The canonical WP leader list lives in `site/_data/work_packages.yml`, as `members` of each of WP1–WP7; the validator warns when a listed leader lacks the `Work Package Leader` role.

## Adding people from the participation form

People join MishMash through the participation form (a Nettskjema). The scripts for the whole procedure exist and are tested; an import never needs a new script, and every step below is safe to repeat. The same procedure, written for an agent, is `automation.people_import_from_the_form` in `CONTENT_HANDOVER.yml`.

```bash
# 1. Download the newest export through the Nettskjema API and dry-run the import.
#    Needs config/nettskjema-credentials.json (see config/README.md).
python3 scripts/fetch_nettskjema_export.py --import
# 2. Read every WARNING. Add an alias or create an institution for each
#    "unresolved institution", then run the dry run again.
# 3. Write the import, from the export the fetcher just saved.
python3 scripts/import_people_from_xlsx.py --xlsx temp/data-….xlsx
# 4. Reciprocal links and validation.
python3 scripts/sync_directory_reciprocity.py
python3 scripts/validate_directory.py
# 5. Look the new people up in NVA and ORCID, one --slug per new entry.
python3 scripts/enrich_directory_from_nva.py --discover-nva --slug <new> --slug <new>
python3 scripts/build_thumbnails.py
# 6. Mailing lists: files for a list owner to paste into Sympa; nothing is sent.
python3 scripts/sympa_additions_from_form.py --since <date of the previous import>
# ... with --open: one list at a time, its block on the clipboard and its add page in the browser
python3 scripts/sympa_additions_from_form.py --since <date of the previous import> --open
```

The scripts leave three things to you. A row submitted with a first name only gets its full name from the institution's staff page before it is published, and the folder, slug, permalink, name and title are renamed to match. Every institution you create needs a place in `site/_data/compute_access.yml`, a Norwegian one under `institutions` with a category and a foreign one under `excluded`, or `test_compute_access.py` fails the quality workflow. And `git diff` on `site/_directory/people` is read before the commit: names and identifiers on existing entries must not have changed. Then build the site, run htmlproofer, and commit `site/_directory` and `site/_data/compute_access.yml` in one commit that says how many people came in and what was created.

Rules the importer enforces:

- Only rows answering Yes to "Do you want to be added to the MishMash directory?" are imported. Rows without an answer are skipped and need a follow-up with the person. The answer decides only what is shown on the website: the mailing lists take everyone who submitted the form.
- New entries are created from `people/_template/` and published straight away, since the person consented on the form. Run `enrich_directory_from_nva.py --discover-nva --slug <slug>` for them afterwards, then check position, department, tags and institution.
- Existing entries are matched by slug or by `aliases`; URLs are filled, `wps` merged, and only *empty* position/department/institution/tags are filled. `roles` and the bio are never touched.
- `institution` must be a slug. The importer matches the submitted institution name against `name`, `short_name`, `slug` and `aliases` of the institution entries and warns about anything it cannot resolve. Create the institution (copy `institutions/_template/`, fill `name`, `short_name`, `country`, `city`, `urls.website`) or add the spelling to an existing entry's `aliases`, then re-run, which is safe to repeat.
- People with `urls.nva` get position, department, institution, tags and summary overwritten by the nightly NVA sync. Position, department and institution come only from a current NVA affiliation; a person whose NVA affiliations have all ended keeps what the entry has. Lasting fixes for them belong in NVA.
- `nva_rejected` lists NVA profile ids that the name search found but that belong to someone else with the same name. The sync never links a profile on that list, so a wrong match stays fixed.
- Link fields take an address. A bare GitHub username or Bluesky handle is turned into one; anything else that is not an address (a name, a LinkedIn username) is dropped, and the field stays empty.

Also make sure `wps` is set: the WP pages list every person whose `wps` contains the label, or who takes part in a seed-funding project tagged with it (`_includes/wp-directory-list.html`). WP leaders come from `site/_data/work_packages.yml` and are listed separately.

Full script-by-script field ownership: [scripts/README.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/scripts/README.md#adding-people-how-the-scripts-fit-together).

## Work package membership from mailing lists

The `wps` field on a person entry (e.g. `wps: [WP1, WP3]`) records which work packages someone belongs to. This is separate from the `Work Package Leader` role and from `work_packages.yml`, which only track the leaders.

MishMash's WP1–WP7 Sympa mailing lists are the best available record of general WP membership. Export each list from Sympa as `wp{N}@mishmash.no.txt` (one `email<TAB>Name` per line) into a folder such as `temp/` (gitignored), then run:

```bash
python3 scripts/assign_wps_from_mailing_lists.py --dumps-dir temp --dry-run
python3 scripts/assign_wps_from_mailing_lists.py --dumps-dir temp
```

This matches each mailing list member to a person entry by normalised name, slug, or email local-part, and merges the matching `WPN` tag into `wps` (no duplicates). Entries that cannot be matched are printed as unmatched, since they are either not yet in the directory (worth contacting to fill in the directory survey) or matched under a sufficiently different name/nickname that manual review is needed.

## Validation

```bash
python3 scripts/validate_directory.py
```

Errors (must fix before merge): missing required fields, slug and folder mismatch, references to entries that do not exist, broken reciprocity, a published member without an ORCID who is not on `site/_data/orcid_pending.yml`, and a person on that list who has an ORCID.

Warnings (informational): deprecated or non-standard roles, a member on the pending list still without an ORCID, a board or council member or an unpublished entry with neither NVA nor ORCID, path-style slug lists, work package leaders missing the `Work Package Leader` role.

Fix reciprocity automatically:

```bash
python3 scripts/sync_directory_reciprocity.py
```

## Tags

Research tags appear in `tags` and `search_keywords` on profiles and events. NVA import can introduce spelling variants. Normalise with the tag merge tooling; see [[Tags and Keywords]]. The nightly CI runs `merge_tags.py` after each NVA sync.

## People network

`/lab/people-network/` visualises connections by institution, tag, or work package.

Role filters:
- Board: roles containing "Board"
- Council: roles containing "Council"
- Members: exact role `Member`
- WP Leaders: slugs listed in `site/_data/work_packages.yml`

Tag display groups are defined in `site/_data/tag_groups.yml`.

## Search

Directory entries are indexed in `site/search.json` with `type` values `person`, `institution`, or `project`.

## Slug rules

Lowercase ASCII letters, digits, and hyphens only, as produced by `slugify()` in `scripts/import_people_xlsx_common.py`: accents are stripped and æ→ae, ø→o, å→a (so *Løken* becomes `loken`, *Årstein* becomes `arstein`). Existing slugs follow this rule; do not introduce `oe`/`aa` variants, which would create duplicate entries.

## What a person entry holds, and what may be published

The published fields are professional only: name, position and department, institution and work packages, roles, identifiers (ORCID, NVA, Wikidata), the results synced from NVA, a short bio, the links the person gave, and a portrait where they agreed to one. No private contact details are stored. `consent` records the scope. A `facebook` address is neither rendered nor exported, and the template has no such field. The [privacy notice](https://mishmash.no/privacy/) states this publicly, along with the rule that the nightly sync never overwrites the hand-entered fields, and how an entry is corrected or unpublished. The same fields, and only those, go into the open data at [/data/](https://mishmash.no/data/).

## How this page has developed

- Spring 2026: the directory consent question was added to the participation form; earlier rows have no answer.
- August 2026: about 170 people, 40 institutions and 38 projects.
- September 2026: the `facebook` field was dropped from the person template.
- 25 September 2026: the people import from the form was run end to end, and the procedure recorded in `CONTENT_HANDOVER.yml`.
- 6 November 2026: the counts were measured again, and the fixed count of work package leaders was taken out, since `work_packages.yml` is the record.
- 6 November 2026: a missing ORCID became an error for a published member, with the members then lacking one listed in `site/_data/orcid_pending.yml`.

## Project status and sub-projects

Project entries may carry `status: active` or `status: completed` and `parent: <project-slug>`. Completed projects are grouped separately. Sub-projects are listed under an active parent and validated for unknown parents and cycles. Active is the default if status is omitted.
