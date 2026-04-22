# Directory

The directory is a Jekyll collection that records **people**, **institutions**, and **projects** associated with MishMash. It is populated automatically from governance source files (WP leaders, board, council) using a Python script.

## Structure

```
directory/
├── people/
│   ├── _template/index.md          # Template for new entries
│   └── {slug}/index.md             # One folder per person
└── institutions/
    ├── _template/index.md          # Template for new entries
    └── {slug}/index.md             # One folder per institution
```

Each entry is a Markdown file whose frontmatter carries all the data. Body content is optional (rendered as a summary/bio).

## Person entry frontmatter

```yaml
---
type: person
slug: alexander-refsum-jensenius
name: Alexander Refsum Jensenius
image: /assets/images/people/alexander-refsum-jensenius.jpg
institutions:
  - university-of-oslo          # slugs of affiliated institutions
projects: []
roles:
  - Board Observer              # role(s) in MishMash
urls:
  website: https://www.hf.uio.no/ritmo/english/people/management/alexanje/
  github:
  linkedin:
  orcid:
aliases: []
tags: []
search_keywords: []
source_mentions:
  - about/organisation/board/index.md
summary:
---
```

## Institution entry frontmatter

```yaml
---
type: institution
slug: university-of-oslo
name: University of Oslo
image:
people:
  - alexander-refsum-jensenius   # slugs of affiliated people
projects: []
country: Norway
city: Oslo
urls:
  website: https://www.uio.no
  wikipedia:
aliases:
  - UiO
tags: []
search_keywords: []
source_mentions:
  - about/organisation/board/index.md
summary:
---
```

## Automated generation

The directory is regenerated from three authoritative source files:

| Source file | What it provides |
|---|---|
| `about/organisation/wp-leaders/index.md` | WP leaders and their institutions |
| `about/organisation/board/index.md` | Board members and observers |
| `about/organisation/council/index.md` | Council members |

**To regenerate:**

```bash
python scripts/generate_directory_governance.py --root /path/to/repo --reset
```

The `--reset` flag deletes existing generated entries before writing new ones (templates are preserved).

**To validate:**

```bash
python scripts/validate_directory.py --root /path/to/repo
```

This checks:
- All required fields are present
- Slug matches the folder name
- Cross-links (`institutions` in people entries, `people` in institution entries) resolve to existing slugs
- Cross-links are bidirectional (reciprocal)

## Manually adding or editing entries

1. Copy the appropriate template (`directory/people/_template/index.md` or `directory/institutions/_template/index.md`) to a new folder named after the slug.
2. Fill in the frontmatter fields.
3. Run `validate_directory.py` to check for errors.

> **Note:** Slugs must use only lowercase ASCII letters, digits, and hyphens. Norwegian characters (æ, ø, å) are replaced: æ→ae, ø→oe, å→aa.

## Search integration

Directory entries are included in the main search index (`search.json`). Their `type` field (`person`, `institution`, `project`) is used to filter results on the search page.
