A news post is a Markdown file in `site/_news/`. It becomes a page at `/news/{slug}/`, appears on the front page, and goes into the search index and the RSS feed.

If you have not made an edit before, do [[Your First Edit]] first. This page assumes you know how to edit a file in the browser and commit it.

If you use AI assistance, read the repository's [CONTENT_HANDOVER.yml](https://github.com/MishMash-Norway/mishmash-web/blob/main/CONTENT_HANDOVER.yml) before writing. It defines the shared style: clear British English, active voice, short sentences, no em dashes or inline bold, and language that works first for a broad interdisciplinary audience.

## Without git: the form

If you would rather not edit files, [submit the post through the form](https://github.com/MishMash-Norway/mishmash-web/issues/new?template=news.yml). A maintainer reads it and publishes it with `python3 scripts/issue_to_pr.py <issue number>`, which writes the file and opens a pull request. There are forms for events and MeshUp talks too.

## The quick recipe

1. Go to [`site/_news/`](https://github.com/MishMash-Norway/mishmash-web/tree/main/site/_news) in the repository.
2. Click `Add file`, then `Create new file`.
3. Name the file `2026-08-18-short-slug.md`, using today's date and a few words describing the post.
4. Paste the template below.
5. Change the lines at the top, write your text underneath.
6. Click `Commit changes...`, then `Commit changes` again.

```yaml
---
title: "Your headline here"
date: 2026-08-18
author: "Your Name"
layout: page
categories: [Announcement]
description: "One sentence summarising the post. This is what shows up in listings and link previews."
image: /assets/images/bubbles/mishmash_bubbles_notext.svg
---

Write the post here, in Markdown.

Start with a paragraph that makes sense on its own, because it may be read out of context.

## A subheading if the post is long

More text.
```

Two to three minutes after you commit, the post is live at `/news/` and on the front page.

## The fields

| Field | Required | Notes |
| --- | --- | --- |
| `title` | Yes | In double quotes. Sentence case, no full stop |
| `date` | Yes | `YYYY-MM-DD`. Sorts the post and shows on the page |
| `author` | Recommended | Your full name, in double quotes |
| `layout` | Yes | Use `page`, which shows the title as the page heading. All current news posts do |
| `categories` | Recommended | See below |
| `description` | Yes | One sentence. Used in listings, search results, and link previews |
| `image` | Recommended | Leading slash, no `site` prefix. See [[Adding Images]] |

Categories in use are `Administration`, `Announcement` and `Seed Funding`; a post about one work package adds it, as in `[Seed Funding, WP5]`. See the existing posts with `grep -h '^categories' site/_news/*.md`, and prefer an existing category over inventing a new one.

If you have no photograph, the MishMash bubbles in the template above are a reasonable default. A post with no `image` at all still works, but looks thin in listings.

## The filename

```
site/_news/YYYY-MM-DD-short-slug.md
```

The date is dropped from the address: `site/_news/2026-04-09-opening.md` becomes `/news/opening/`.

The part after the date becomes the web address, so keep the slug short, lowercase, and hyphenated. Use only ASCII letters: write `aa` for å, `oe` for ø, `ae` for æ. Person slugs in the directory follow a different rule; see [[Directory]].

Once a post is published, changing the filename changes its address and breaks any link anyone has shared. Get it right the first time, or add a `redirect_from` field listing the old address.

## Writing the body

Everything below the closing `---` is the post, written in Markdown. See [[Markdown Basics]].

Start headings at `##`. The title comes from the frontmatter.

Link to people, projects and events on the site. Use the address without the domain, such as `[Alexander Refsum Jensenius](/people/alexander-refsum-jensenius/)`, so the links keep working.

Give images real alternative text rather than `![alt text]`. Screen readers read it aloud, and the accessibility check in CI looks for it.

The first hundred words go into the search index, so put the substance early.

## Where the post appears

- On the front page, through `_includes/news_front_page.html`
- In the full list at `/news/`
- In site search, indexed with type `news`
- In the RSS and Atom feed at `/news/feed.xml`

## Norwegian

News posts are published in English only. If you write one in Norwegian, add `lang: nb` to the frontmatter so the page is marked correctly for screen readers and search engines.

## Related

- [[Adding Images]]: uploading and referencing pictures
- [[Adding Events]]: for something with a date and a place
- [[Markdown Basics]]: formatting and frontmatter
- [[When Things Go Wrong]]: if the build fails
