# Directory

The directory is a Jekyll collection recording **people**, **institutions**, and **projects** associated with MishMash. Entries live under `site/_directory/` and are published at clean URLs (`/people/…`, `/institutions/…`, `/projects/…`).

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
| Project | `/projects/{slug}/` | — |

## Person entry (example)

```yaml
---
type: person
slug: alexander-refsum-jensenius
name: Alexander Refsum Jensenius
position: Professor
institution: university-of-oslo
institutions:
  - university-of-oslo
projects: []
roles:
  - Board Observer
urls:
  nva: https://nva.sikt.no/...
  orcid: https://orcid.org/...
  institutional_website: https://www.uio.no/...
tags: []
search_keywords: []
summary:
layout: person
permalink: /people/alexander-refsum-jensenius/
redirect_from:
  - /directory/people/alexander-refsum-jensenius/
---
```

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
layout: page
permalink: /institutions/university-of-oslo/
---
```

## NVA and ORCID sync

Many person fields are refreshed nightly from [NVA](https://nva.sikt.no/) (and ORCID as fallback) by `scripts/enrich_directory_from_nva.py`. GitHub Actions workflow: `.github/workflows/enrich-directory-people.yml`.

**Overwritten when `urls.nva` is set:**
- `position`, `department`, `institution`, `institutions`
- `tags`, `search_keywords`, `summary`, `selected_works`
- `urls.institutional_website`, `urls.nva`, `urls.orcid`
- `image` (portrait download)

**Preserved for manual curation:**
- `name`, `title`, `slug`
- `roles`, `projects`, `source_mentions`
- Social URLs (`github`, `linkedin`, `youtube`, …)
- Markdown body

To add a person: copy `site/_directory/people/_template/`, set `slug`, `name`, and `urls.nva` or `urls.orcid`, then run enrich locally or wait for the nightly job.

```bash
python3 scripts/enrich_directory_from_nva.py --discover-nva --discover-nva-loose --max-works 10
python3 scripts/enrich_directory_from_nva.py --slug some-person --dry-run
```

## Governance generation

Board, council, and WP leader lists can seed directory entries from organisation pages:

```bash
python3 scripts/generate_directory_governance.py
```

## Validation

Cross-links between people, institutions, and projects must be **bidirectional** (if an institution lists a person, that person must list the institution).

```bash
python3 scripts/validate_directory.py
```

Checks: required fields, slug/folder match, link resolution, reciprocity.

## Tags

Research tags appear in `tags` and `search_keywords` on profiles and events. NVA import can introduce spelling variants. Normalise with the tag merge tooling — see [[Tags and Keywords]].

## People network

`/people/network/` visualises connections by institution, tag, or work package. Tag display groups are defined in `site/_data/tag_groups.yml`.

## Search

Directory entries are indexed in `site/search.json` with `type` values `person`, `institution`, or `project`.

## Slug rules

Lowercase ASCII letters, digits, and hyphens only. Norwegian characters: æ→ae, ø→oe, å→aa.
