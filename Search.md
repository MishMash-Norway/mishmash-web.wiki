Full-text client-side search backed by a Jekyll-generated JSON index.

## How it works

1. Index: `site/search.json` is a Liquid template rendered at build time into a JSON array of all indexable content.
2. UI: `site/search/index.html` fetches the index and filters in JavaScript as the user types.

## What is indexed

| Content | `type` value |
| --- | --- |
| Jekyll pages | `page` |
| `site/_events/` | `event` |
| `site/_news/` | `news` |
| `site/_directory/people/` | `person` |
| `site/_directory/institutions/` | `institution` |
| `site/_directory/projects/` | `project` |

## Index fields (per item)

```json
{
  "title": "...",
  "url": "/events/meshup07/",
  "date": "2026-03-12",
  "categories": ["MeshUp", "WP7"],
  "tags": ["Sports Media", "AI Production"],
  "description": "...",
  "content": "first 100 words of body text",
  "roles": [],
  "position": "",
  "type": "event"
}
```

## Filtering

- Full-text across `title`, `description`, `content`, `tags`, `categories`
- Person entries also carry `roles`, used by the governance filters
- Person entries also carry `position`. The Role list adds five career-stage chips (Students, PhD fellows, Postdocs/Researchers, Faculty, Others), worked out from the position by the ordered patterns in `site/_data/career_stages.yml`; the first stage whose pattern matches wins, and a position that matches none is in Others. `scripts/test_career_stages.py` checks the patterns on known titles and prints how the directory falls
- Type filter chips: Event, News, Page, Person, Institution, Project
- Category and tag filters

## Badge colours

Type badges use classes in `site/assets/css/custom.css`:

| Type | Class | Colour |
| --- | --- | --- |
| Event | `.result-type-event` | purple tint with a purple rule |
| News | `.result-type-news` | green |
| Page | `.result-type-page` | ink 70 with white text |
| Person | `.result-type-person` | pink |
| Institution | `.result-type-institution` | blue |
| Project | `.result-type-project` | yellow |

All are identity surfaces from `brand.css`, so that every badge reaches 7:1.

The page also offers role chips and work package chips, a type filter that can be set from the address with `?type=`, which the breadcrumbs use for people, and, when tag clustering is on, an ANY/ALL switch and a cluster slider. Meeting pages are indexed by their `meeting_title`.

## Tags and search

Person `tags` and `search_keywords` are indexed. Entries marked `draft` are excluded, as are pages with `search: false`. Keep tags normalised with `scripts/merge_tags.py` so that search and filters agree. See [[Tags and Keywords]].

## How this page has developed

- 13 September 2026: the badge colours moved from an ad hoc set (teal, blue-grey, terracotta, steel blue, amber) to the identity surfaces.

## Semantic search fallback

The lab page at `/lab/semantic-search/` first loads the embedding index, then downloads the model only when a reader submits a search. If the model cannot load, the page keeps the keyword search working and labels the meaning column unavailable instead of showing a false keyword result.
