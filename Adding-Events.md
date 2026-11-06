An event is a Markdown file in `site/_events/`. It becomes a page at `/events/{slug}/`, appears in the events list and on the front page, and is added to the site's calendar feed automatically.

Events have more settings than news posts, mostly because of dates and times. Work from the template and you will not have to think about it.

If you have not made an edit before, do [[Your First Edit]] first.

If you use AI assistance, read the repository's [CONTENT_HANDOVER.yml](https://github.com/MishMash-Norway/mishmash-web/blob/main/CONTENT_HANDOVER.yml) before writing. It covers the shared style, MeshUp activity rules, partner-event routing, date and timezone conventions, and validation steps.

## The quick recipe

1. Go to [`site/_events/`](https://github.com/MishMash-Norway/mishmash-web/tree/main/site/_events) in the repository.
2. Open an existing event that resembles yours, and copy its contents. That is often faster than starting from scratch.
3. Go back, click `Add file`, then `Create new file`.
4. Name the file `2026-11-05-short-slug.md`, using the date of the event.
5. Paste the template below and fill it in.
6. Click `Commit changes...`, then `Commit changes` again.

The template:

```yaml
---
title: "MeshUp #40: Machine listening"
date: 2026-11-05 14:00:00 +01:00
end_date: 2026-11-05 16:00:00 +01:00
location: "Zoom / University of Oslo"
layout: event
categories: [MeshUp, WP3]
tags: [Machine Listening, Music Information Retrieval]
description: "One sentence about the event, shown in listings and link previews."
image: /assets/images/bubbles/mishmash_bubbles_notext.svg
image_alt: ""
slug: meshup40
---

What the event is about, in a paragraph.

## Programme

- 14:00 Welcome
- 14:15 First talk

## Registration

[Sign up here](https://example.com/)
```

## The three things that go wrong

Almost every broken event comes from one of these.

The timezone offset is not optional. Write `date: 2026-11-05 14:00:00 +01:00`, not `date: 2026-11-05`. Use `+01:00` for Oslo in winter and `+02:00` for summer time, which runs from late March to late October. Without the offset the calendar entry is wrong for everyone who subscribes to it, and with the summer offset on a winter date the page shows the event an hour early. CI checks every event's offset against its date with `scripts/check_event_offsets.py`.

Work packages go in `categories`, never in `tags`. Write `categories: [MeshUp, WP3]`. A work package listed in `tags` will not show up on the work package page, which is usually the whole point of labelling it.

The title needs double quotes if it contains a colon. `title: "MeshUp: machine listening"` is fine. Without the quotes, YAML reads everything after the colon as a separate setting and the build fails.

## The fields

| Field | Required | Notes |
| --- | --- | --- |
| `title` | Yes | In double quotes |
| `date` | Yes | Start time with timezone offset. Sorts the event |
| `end_date` | Yes in practice | Same format. All current events set it |
| `location` | Yes | Venue, or `Zoom`, or both |
| `layout` | Yes | Always `event`. Nothing else generates the calendar entry |
| `categories` | Yes | Event type plus work package. See below |
| `tags` | Recommended | Topic keywords only |
| `description` | Yes | One sentence for listings and link previews |
| `image` | Recommended | See [[Adding Images]] |
| `image_alt` | Yes when the picture shows a person | Names who is in the picture. CI checks it against the directory and the page text with `scripts/check_event_alt.py`. For a picture of two speakers, name both: `Lise Amy Hansen (left) and Roos van Berkel (right)` |
| `slug` | Recommended | Shortens the web address |
| `redirect_from` | Rarely | Old addresses that should redirect here |
| `subpage` | Rarely | `true` on a sub-page of a larger event. See below |
| `permalink` | Rarely | Only on sub-pages, to nest them under the event |

## Categories and tags

Categories describe what kind of event it is and which work package owns it. Existing event types are `MeshUp`, `Conference` and `Webinar`; work packages are `WP1` through `WP7`. An event can belong to more than one work package, or to none.

Tags are research topics: `Machine Listening`, `AI Ethics`, `Sports Media`. They feed search and topic filtering, and they are normalised across the whole site, so prefer an existing tag over a new spelling of one. See [[Tags and Keywords]].

Never put `WP3` in `tags`. Never put a research topic in `categories`.

A MeshUp has `MeshUp` and its work package in `categories`. A speaker portrait goes in `site/assets/images/portraits/` at 600 by 600 pixels.

## The slug and the address

By default the filename without its date becomes the address: `2026-11-05-machine-listening.md` gives `/events/machine-listening/`.

Setting `slug: meshup40` changes that to `/events/meshup40/`, which is easier to put on a poster. Every dated event on the site sets a slug.

Keep slugs lowercase, hyphenated, ASCII only: `aa` for å, `oe` for ø, `ae` for æ.

## Larger events: a folder with sub-pages and files

A conference usually grows beyond one page: a programme, a list of speakers, a book of abstracts, photos afterwards. For those, give the event its own folder instead of a single file.

The event page itself is `site/_events/{slug}/index.md`, for example [`site/_events/kristiania2027/index.md`](https://github.com/MishMash-Norway/mishmash-web/blob/main/site/_events/kristiania2027/index.md). The front matter is the same as for any event, including `slug`. The date in the filename is not needed, because the `date` field is what sorts the event.

Sub-pages go in the same folder as ordinary Markdown files. They need three extra settings so that they nest under the event and stay out of the event listings, feed and calendar:

```yaml
---
title: "Programme"
layout: page
subpage: true
permalink: /events/kristiania2027/programme/
---
```

Without `subpage: true` the sub-page is treated as an event of its own. Without `permalink` it is published at `/events/programme/` instead of under the event. Sub-pages are still indexed by site search.

PDFs and images do not go in the event folder. Jekyll would publish them at the root of the site, not next to the event. Put them in one folder per event under `site/assets/events/`, for example `site/assets/events/kristiania2027/`, and link to them with an absolute path such as `/assets/events/kristiania2027/ar-k27-mishmash-cfp.pdf`.

Videos, and any file larger than about 10 MB, should not be committed to the repository at all. Embed videos from Vimeo or YouTube, as other pages on the site do, and link to institutional storage for large documents.

## Future events publish immediately

The site is configured with `future: true`, so an event dated next year appears the moment you commit it. There is no scheduling step and no separate publish action.

This also means a typo in the year hides your event at the bottom of the list, or puts it in the past. Check the date.

## Where the event appears

- On the front page, in the upcoming events list
- In the full list at `/events/`
- On the relevant work package page, if a `WPn` category is set
- In the calendar feed at `/events/calendar.ics`, which people can subscribe to
- On the event page itself, as an `Add to Google Calendar` link
- In site search, indexed with type `event`

The calendar entry and the Google Calendar link both come from `layout: event`. If you change the layout, they disappear.

## Partner events

Events run by partner institutions rather than by MishMash are handled differently. They are records in `site/_data/partner_events.yml`, shown in a separate list at `/events/partner-events/`. A record is added by hand or through the event issue form, which `scripts/issue_to_pr.py` turns into an entry. After adding one, run `python3 scripts/fetch_partner_og_data.py`, which fills the title, description and picture address from the partner's page, then `python3 scripts/build_partner_thumbnails.py`, which keeps a small copy of the picture on this site, and commit the new thumbnail with the record. The nightly workflow runs the thumbnail step again for any record that lacks one. Do not add partner events as event files. See [[Scripts and Automation]].

Events also go out as a feed at `/events/feed.xml`.

## Related

- [[Adding Images]]: uploading and referencing pictures
- [[Tags and Keywords]]: keeping topic tags consistent
- [[Work Package Pages]]: how work package event lists are built
- [[When Things Go Wrong]]: if the build fails
