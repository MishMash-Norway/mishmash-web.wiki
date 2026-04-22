# Search

The site has a full-text client-side search backed by a Jekyll-generated JSON index.

## How it works

1. **Index generation** — `search.json` is a Liquid template that Jekyll renders into a JSON array at build time. It collects all pages, events, news, and directory entries.
2. **Search UI** — `search/index.html` loads `search.json` via `fetch()` and filters results in JavaScript as the user types.

## What is indexed

| Content | Type value |
|---|---|
| Jekyll pages | `page` |
| `_events/` collection items | `event` |
| `_news/` collection items | `news` |
| `directory/` — people | `person` |
| `directory/` — institutions | `institution` |
| `directory/` — projects | `project` |

## Search index fields (per item)

```json
{
  "title": "...",
  "url": "/events/meshup07/",
  "date": "2026-03-12",
  "categories": ["MeshUp", "WP7"],
  "tags": ["Sports Media", "AI Production"],
  "description": "...",
  "content": "first 100 words of body text",
  "type": "event"
}
```

## Filtering

The search UI supports:
- **Full-text search** across `title`, `description`, `content`, `tags`, `categories`
- **Type filter chips** — Event, News, Page, Person, Institution, Project
- **Category and tag filters**

## Badge colours

Type badges in search results are coloured via `assets/css/custom.css`:

| Type | CSS class | Colour |
|---|---|---|
| Event | `.result-type-event` | teal |
| News | `.result-type-news` | blue-grey |
| Person | `.result-type-person` | terracotta `#d9806b` |
| Institution | `.result-type-institution` | steel blue `#4a90b8` |
| Project | `.result-type-project` | amber `#e0a030` |
