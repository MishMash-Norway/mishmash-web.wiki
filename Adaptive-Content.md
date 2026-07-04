How to author pages that adapt to different readers. For the thinking behind this, see [[Web Philosophy]]; for who the reader groups are and how to write for them, see the [communication strategy](https://mishmash.no/internal/communication-strategy/).

## The pieces

| File | Role |
| --- | --- |
| `site/_data/audiences.yml` | Defines the reader groups (key, labels EN/NB, description) and the default group |
| `site/assets/css/adaptive.css` | Visibility rules (generated from the data file via Liquid), switcher and stretchtext styling |
| `site/assets/js/adaptive.js` | Applies the chosen group, wires the switcher buttons and stretchtext toggles |
| `site/_includes/audience-switcher.html` | The "Read as:" control shown at the top of adaptive pages |
| `site/_includes/stretch.html` | Inline stretchtext include |
| `site/_layouts/default.html` | Loads all of the above when a page sets `adaptive: true` |

The chosen group is stored in `localStorage` under `mishmash-audience` and applied as a `data-audience` attribute on `<html>` by an inline script in the layout head (before paint, so there is no flash of the wrong variant). Everything else is CSS.

## Reader groups

Defined in `site/_data/audiences.yml` — currently `young`, `general` (default), `academic`, `expert`. Add or change groups **only there**; the CSS and switcher are generated from the data file.

## Making a page adaptive

1. Set `adaptive: true` in the page front matter. This loads the assets and shows the switcher.
2. Wrap each variant in an `adaptive` block. `markdown="1"` makes kramdown process the markdown inside:

```html
<div class="adaptive" data-for="young" markdown="1">
Machines can now make pictures, music, and stories. …
</div>

<div class="adaptive" data-for="general" markdown="1">
Computers can now produce images, music, and text …
</div>

<div class="adaptive" data-for="academic expert" markdown="1">
Human creativity has both shaped and been shaped by …
</div>
```

Rules of the game:

- `data-for` is space-separated: one block can serve several groups (`data-for="academic expert"`).
- **Every group must be covered** by each set of variant blocks — a group with no matching block sees nothing for that section.
- Content *outside* `adaptive` blocks is shown to everyone. Use this for headings, images, and anything that does not need adapting (the `## Why?` headings on the about page work like this).
- Without JavaScript, only the default group's blocks are shown.

## Stretchtext

Inline terms that unfold an explanation in place:

```liquid
{% include stretch.html text="Creative AI" more="machine systems that can produce results that are both *novel* and *meaningful*" %}
```

- `text` — the visible term (becomes a toggle button, dotted underline with a `+`).
- `more` — the extra detail, revealed inline; supports inline markdown.
- Requires `adaptive: true` on the page (that is what loads the CSS/JS).
- Without JavaScript, the extra detail is simply shown.

Use stretchtext most in the *young* and *everyone* variants — it lets plain-language text carry its own glossary. Keep the `more` text to a phrase or a sentence; anything longer deserves its own paragraph or page.

## Writing the variants

| Group | Aim for |
| --- | --- |
| `young` | Short sentences, concrete examples, direct address, zero jargon; explain any unavoidable term with stretchtext |
| `general` | Plain language (klarspråk); why it matters to society; introduce key terms with stretchtext |
| `academic` | Normal academic register for readers from *other* fields; keep discipline jargon explained |
| `expert` | Full precision and detail; nothing simplified away |

Keep variants **factually identical** — same claims, different depth. When you update one variant, update them all; drift between variants is the main failure mode of this approach.

## Current adaptive pages

- [/about/description/](https://mishmash.no/about/description/) — the pilot page, all four levels

Norwegian pages do not have adaptive variants yet; the mechanism is language-independent (labels come from `audiences.yml`), so mirroring the about page under `/no/…` is a natural next step.
