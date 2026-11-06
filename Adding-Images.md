Pictures on mishmash.no are files in the repository, referenced by their address. There is no media library and no upload dialog beyond GitHub's own.

## Where images go

| Kind of image | Folder |
| --- | --- |
| Photographs for a news post | `site/assets/images/news/` |
| Photographs for an event | `site/assets/images/events/` |
| Portraits of people | `site/assets/images/portraits/` |
| Institution logos | `site/assets/images/logos/` |
| Drawings and diagrams | `site/assets/images/illustrations/` |
| Icons | `site/assets/images/icons/` |
| The MishMash logo (wordmark, favicon, social image) | `site/assets/images/logo/`, see [[Visual Identity and Theming]] |
| The MishMash bubbles (placeholder thumbnails) | `site/assets/images/bubbles/` |
| Listing thumbnails (generated, never by hand) | `site/assets/images/thumbs/` |
| Copies of partner pictures (generated, never by hand) | `site/assets/images/partner-thumbs/` |

For a set of photographs from one occasion, make a subfolder named after it, for example `site/assets/images/news/opening-2026-04-08/`, to keep the folder navigable.

Portraits are downloaded automatically from the national research archive by the nightly sync, so do not add them by hand unless the person has no entry there. See [[Directory]].

## Uploading in the browser

1. Open the folder you want in the repository, for example [`site/assets/images/news/`](https://github.com/MishMash-Norway/mishmash-web/tree/main/site/assets/images/news).
2. Click `Add file`, then `Upload files`.
3. Drag your images in.
4. Write a short description of what you are adding, and click `Commit changes`.

To create a subfolder at the same time, click `Add file`, then `Create new file`, and type `my-event-2026/placeholder.md` in the name box. GitHub makes the folder as you type the slash. Upload into it afterwards.

## Referencing an image

An image is referenced in one of two ways, depending on where it appears.

As the thumbnail for a news post or event, in the frontmatter:

```yaml
image: /assets/images/news/opening-2026-04-08/L1006333_1920px.jpg
```

Inside the text of a page, in Markdown:

```markdown
![Participants in the Aula during the opening ceremony](/assets/images/news/opening-2026-04-08/L1006246_1920px.webp)
```

The path always starts with `/assets/`, never with `site/assets/` and never with `./`. The `site` folder is the root of the published website, so it disappears from the address.

## Alternative text

The text in square brackets is read aloud to people using screen readers, and shown if the image fails to load. Describe what is in the picture.

```markdown
![Four people on a panel stage in front of an audience](/assets/images/events/panel.jpg)
```

Do not write `![alt text]` or `![image]`. The accessibility scan in CI checks for this on the pages it lists, and a single error fails it.

For a decorative image that adds nothing to the meaning, leave the brackets empty: `![](/assets/images/illustrations/divider.png)`.

## File names, formats and sizes

Name files in lowercase with hyphens, no spaces and no Norwegian characters. Write `opening-ceremony-aula.jpg`, not `Opening Ceremony Ãula.JPG`. Spaces in image paths cause errors that are hard to trace.

Use `.jpg` for photographs, `.png` for screenshots and anything with sharp edges, `.svg` for logos and diagrams that should scale, `.webp` where you have it, since it is considerably smaller than JPEG at the same quality.

Resize before uploading. Around 1920 pixels on the long edge is plenty for a full-width photograph, and 1000 is plenty for anything inline. The repository is public and cloned by students; a folder of ten-megabyte camera originals makes that slow for everyone, because Git keeps every version forever.

There are helper scripts for bulk work: compressing oversized portraits (`compress_large_portraits.py`) and cropping them square with a size cap (`make_portraits_transparent.py`). See [[Scripts and Automation]].

## Permission to publish

The site is public and licensed CC BY 4.0. Before uploading, be sure the picture may be published: that you or MishMash hold the rights, or that the licence permits it, and that identifiable people have agreed to appear.

Where a photographer needs crediting, name them in the caption or in the post text.

The longer-term ambition is to keep openly licensed images on Wikimedia Commons and embed them, rather than duplicating them here. See [[Web Philosophy]].

## Thumbnails in listings

The front page and the news and events listings show a small square thumbnail. `scripts/build_thumbnails.py` builds a 240 px WebP for every image in the news, events, portraits and illustrations folders into `site/assets/images/thumbs/`, and the listings use it when it exists. The nightly workflow runs the script, so a new photograph gets its thumbnail by the next morning; run the script yourself to have it at once.

At deploy, `scripts/build_avif.py` also makes an AVIF variant of each picture in the news, events and illustrations folders. Those files are git-ignored, so never commit `.avif` files.

## Sounds from Freesound

A sound on [Freesound](https://freesound.org/) can be embedded by its numeric ID. The page shows a button, and Freesound's own player loads only when the reader presses it, as the YouTube embeds do; the player links to the licence and author:

```liquid
{% include freesound.html id="123456" title="Rain on a tin roof" %}
```

## Rotating photo galleries in a post

For a set of photographs from one occasion, a post can show a rotating gallery instead of a column of images. List the photos in the post's frontmatter and place the include where the gallery should appear:

```yaml
galleries:
  evening:
    caption: "The reception on Monday evening. Photos: Name of photographer."
    images:
      - src: /assets/images/news/my-event-2026/reception-01.jpg
        alt: "Guests talking in the foyer"
```

```liquid
{% include photo-carousel.html name="evening" %}
```

The gallery advances by itself every few seconds, stops when the reader hovers, focuses or presses Pause, stays still for readers who ask their system for reduced motion, and shows the photos one after another when JavaScript is off. Only the first photo is sent to a reader who arrives; the rest are fetched as the gallery reaches them, so a gallery of twenty photos loads only one on arrival. Every photo needs `alt` text. See `/news/opening-conference/` for an example.

## Video

A video on YouTube goes in through an include, never as an `<iframe>`:

```liquid
{% include youtube.html id="rq8UnZlzYk4" title="The opening ceremony" %}
```

The page then shows a poster and a button. Nothing reaches YouTube until a reader presses it, and the player that appears loads from the no-cookie domain. Add `lang="nb"` on a Bokmål page so the note under the button is in Norwegian. The privacy page describes this, so an embedded player pasted straight into a post would make that description untrue.

## Galleries

The `/gallery/` page collects artistic and scientific work from the MishMash community. It is built from `site/_data/gallery.yml` rather than from image frontmatter, and follows its own conventions. See [[Site Features]].

## Related

- [[Adding News]] and [[Adding Events]]: where the `image` field goes
- [[Markdown Basics]]: image syntax alongside the rest
- [[Directory]]: portraits, which are synced automatically
