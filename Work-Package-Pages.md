Each of the seven work packages has both a public page and an internal page.

## Public WP pages

Location: `site/wp1/index.md` … `site/wp7/index.md`  
URL: `/wp1/` … `/wp7/`

Frontmatter:

```yaml
---
layout: page
title: "WP1: AI for artistic performances"
description: "One sentence, used in listings, search and link previews."
adaptive: true
---
```

Every work package page carries its text at three reading levels, in `div.adaptive` blocks for the introduction, the description, the research questions, the approaches and the sustainability section, so `adaptive: true` is part of the frontmatter. See [[Adaptive Content]]. The pages sit in the blue section band with news and events.

The title contains a colon, so it must be in double quotes. See [[Markdown Basics]].

The content is written in Markdown below the frontmatter. Three includes pull in directory and event data:

```liquid
{% include wp-directory-list.html wp="WP1" section="members" %}
{% include wp-directory-list.html wp="WP1" section="projects" %}
{% include events_wp_pages.html wp="WP1" %}
```

The members list contains every published person whose `wps` field contains the label, plus everyone taking part in a seed-funding project tagged with it. The WP leaders (from `site/_data/work_packages.yml`) are written by hand at the top of the page and skipped by the include. If someone is missing from a WP page, add the label to `wps` in their directory entry. See [[Directory]].

## Internal WP pages

Location: `site/internal/wp1/index.md` … `site/internal/wp7/index.md`  
URL: `/internal/wp1/` … `/internal/wp7/`

```yaml
---
layout: internal
title: "Internal – WP1: AI for artistic performances"
---
```

The `internal` layout requires a password before showing content. The shared password hash is stored in the root `_config.yml` as `internal_password_hash`, with the current password recorded in a comment beside it. An individual page can override it with a `password_hash` frontmatter field.

To rotate the shared password, compute a new hash with `echo -n 'newpassword' | sha256sum`, replace the value, and redeploy.

### How authentication works

The `internal` layout uses the browser's `SubtleCrypto` API to hash the user's input and compare it client-side against the stored SHA-256 hash. There is no server involved, so this is a lightweight access barrier rather than cryptographic security.

## Internal section index

Location: `site/internal/index.md`

The top-level internal page (`/internal/`) uses `layout: page`, so it is public, and links to the internal material: the work package pages, the funding and acknowledgment pages, the communication and channel strategies, the MeshUp run-of-show, computing access, the kiosk, the QR code generator and the surveys. Only the work package pages and the funding page use `layout: internal`.

Internal pages, in both languages, are disallowed in `robots.txt` and excluded from the sitemap. The English ones under `/internal/` are also stripped out of the student theme previews at `/ui/`; the Bokmål ones under `/no/internal/` are not.

## Board and council meetings

Meeting pages use the `meeting` layout:

```yaml
---
layout: meeting
meeting_title: "Board Meeting #3"
meeting_date: 2026-04-15
meeting_start: "10:00"
meeting_end: "12:00"
meeting_location: "University of Oslo"
---
```

Board meeting documents are public pages in Bokmål only, under `site/no/about/organisation/board/meetings/`, listed on the board page in every language via `_includes/board_meetings.html`; `build_nynorsk.py` skips them. Council meetings are under `site/about/organisation/council/meetings/`, listed via `_includes/council_meetings.html`.

## Related

- [[Adding Events]]: work packages go in `categories`, which is what puts an event on the work package page
- [[Directory]]: the `Work Package Leader` role and `site/_data/work_packages.yml`
- [[Site Features]]: the rest of the internal section

## How this page has developed

- 25 September 2026: reading levels were added to all seven work package pages, WP1 first as the pilot for issue #61, and the pages moved from the purple band to the blue band.
