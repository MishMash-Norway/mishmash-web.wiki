# Adding News

News posts are stored as Markdown files in the `_news/` collection. Each file becomes a page at `/news/{slug}/`.

## File naming

```
_news/YYYY-MM-DD-short-slug.md
```

**Example:** `_news/2026-04-09-opening.md` → `/news/2026-04-09-opening/`

## Frontmatter fields

```yaml
---
title: "MishMash Centre officially opens"
date: 2026-04-09                         # Required — publication date (YYYY-MM-DD)
author: "Alexander Refsum Jensenius"     # Optional — author name
layout: default                          # Use default or page
categories: [Announcement]              # News category
description: "Short summary shown in listings and meta tags."
image: /assets/images/bubbles/mishmash_bubbles_notext.svg  # Optional — featured image
---
```

**Common categories used:** `Announcement`, `Vacancy`, `Publication`, `Press`

## Body content

Write the news content in Markdown below the frontmatter. You can use standard Markdown: headings, bold, links, images, lists.

## Where news appears

- The front page shows the latest items via `_includes/news_front_page.html`
- All news is listed at `/news/`
- News is included in the search index
- An RSS/Atom feed is generated at `/news/feed.xml`
