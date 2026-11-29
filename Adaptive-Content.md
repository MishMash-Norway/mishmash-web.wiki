This page covers writing pages that adapt to different readers. For the thinking behind this, see [[Web Philosophy]]; for how the levels map to typical readers and tone, see the [communication strategy](https://mishmash.no/internal/communication-strategy/).

## The pieces

| File | Role |
| --- | --- |
| `site/_data/audiences.yml` | Defines the three reading levels (key, labels EN/NB, description) and the default level |
| `site/assets/css/adaptive.css` | Visibility rules (generated from the data file via Liquid), switcher and stretchtext styling |
| `site/assets/js/adaptive.js` | Applies the chosen level, wires the switcher buttons and stretchtext toggles |
| `site/_includes/audience-switcher.html` | The "Text version:" control shown at the top of adaptive pages |
| `site/_includes/stretch.html` | Inline stretchtext include |
| `site/_layouts/default.html` | Loads all of the above when a page sets `adaptive: true` |

The chosen level is stored in `localStorage` under `mishmash-audience` and applied as a `data-audience` attribute on `<html>` by an inline script in the layout head (before paint, so there is no flash of the wrong variant). Everything else is CSS.

## Reading levels

The levels are defined in `site/_data/audiences.yml`, with the keys `simple`, `standard` and `advanced` and the labels Brief, Plain and Full (Kort, Klarspråk and Utfyllende in Norwegian). The labels name the text rather than the reader, since "Simple" and "Advanced" read as a ranking of the person choosing them; the keys are internal and unchanged. The default is `advanced`, because it is the source text each page was written as. The levels describe text complexity only; reader roles are deliberately kept out of the ladder (who typically reads at which level lives in the [communication strategy](https://mishmash.no/internal/communication-strategy/)). Add or change levels only in the data file; the CSS and switcher are generated from it.

## Making a page adaptive

1. Set `adaptive: true` in the page front matter. This loads the assets and shows the switcher.
2. Wrap each variant in an `adaptive` block. `markdown="1"` makes kramdown process the markdown inside:

```html
<div class="adaptive" data-for="simple" markdown="1">
Machines can now make pictures, music, and stories. …
</div>

<div class="adaptive" data-for="standard" markdown="1">
Computers can now produce images, music, and text …
</div>

<div class="adaptive" data-for="advanced" markdown="1">
Human creativity has both shaped and been shaped by …
</div>
```

Rules:

- `data-for` is space-separated: one block can serve several levels (`data-for="simple standard"`).
- Every level must be covered by each set of variant blocks: a level with no matching block sees nothing for that section.
- Content *outside* `adaptive` blocks is shown to everyone. Use this for headings, images, and anything that does not need adapting (the `## Why?` headings on the about page work like this).
- Without JavaScript, only the default level's blocks are shown.

## Stretchtext and the glossary

Stretchtext terms unfold an explanation in place. Definitions live in `site/_data/glossary.yml`, which also renders the site-wide glossary pages ([/about/glossary/](https://mishmash.no/about/glossary/) and [/no/about/glossary/](https://mishmash.no/no/about/glossary/)): write a definition once and it appears both inline and in the list:

```liquid
{% include stretch.html term="creative-ai" %}
{% include stretch.html term="work-package" text="work packages" %}
{% include stretch.html text="LCA" more="life-cycle assessment of environmental impact" %}
```

- `term`: key in `glossary.yml`; the visible text and definition follow the page language and the reader's reading level.
- `text`: overrides the visible text (plural, case), or with `more` defines a one-off explanation that does not belong in the glossary.
- The toggle renders with a dotted underline only (no extra markers). It is a `<button>` with the native button look switched off (`appearance: none`) and the underline drawn as a text decoration, so it is one line tall and Safari and Chrome on Apple devices draw no box around it.
- Requires `adaptive: true` or `stretchtext: true` on the page (that is what loads the CSS/JS).
- Without JavaScript, the extra detail is shown, at the default level.

### Glossary entries

Each entry in `glossary.yml` carries the term in English (`en`), Bokmål (`nb`) and Nynorsk (`nn`), and one text per reading level in English and Bokmål; `scripts/check_terminology.py` fails when a term lacks one of the three languages or the standard text. See [[Terminology]].

```yaml
- key: prompt
  term:
    en: "prompt"
    nb: "instruks (prompt)"
    nn: "instruks (prompt)"
  simple:
    en: "what you tell an AI to do, usually by typing"
    nb: "det du ber en KI om å gjøre, som regel ved å skrive"
  standard:
    en: "the text, command or other input you give a generative AI system …"
    nb: "teksten, kommandoen eller annen informasjon du gir …"
  advanced:
    en: "the input that conditions a generative model's output …"
    nb: "inndataene som styrer hva en generativ modell lager …"
  references:               # optional; shown at the advanced level
    - kind: literature      # literature | standard | policy | norsk
      quote: "…"
      source: "Author year" # or "ISO/IEC 22989:2022, 3.1.4", "EU AI Act, Art. 3(1)"
      url: "https://doi.org/…"
    - kind: norsk
      quote: "«…»"
      source: "Teknologirådet 2026"
      url: "https://teknologiradet.no/ordliste-for-kunstig-intelligens/"
```

- The level keys are the ones in `audiences.yml`. A missing level falls back to `standard`, but every entry should have all three; `scripts/check_readability.py` warns otherwise, and CI runs it.
- Keep each text to a phrase or a sentence or two; `simple` is one concrete sentence with no jargon, `standard` is plain language, `advanced` is precise and may name references.
- `references` are shown only at the advanced level on the glossary pages, under the definition, each with a label by `kind` (In the literature / In standards / In policy / Norwegian definition) and its source as the link text. Quotation marks mean the source's own wording; without them it is a close paraphrase. Prefer, in this order: an ISO/IEC or other standard, an EU/OECD/UNESCO definition, the field-defining paper or book, and the Norwegian definition.
- Norwegian terms and definitions follow [Teknologirådet's *Ordliste for kunstig intelligens*](https://teknologiradet.no/ordliste-for-kunstig-intelligens/) (reviewed by Språkrådet, consolidated August 2026) and the [national AI strategy](https://www.regjeringen.no/contentassets/1febbbb2c4fd4b7d92c67ddd353b6ae8/no/pdfs/ki-strategi.pdf). When Teknologirådet has a term, use it (e.g. *instruks* for prompt, *KI-agent*, *stor språkmodell*) and quote its definition in `norsk`.

Use stretchtext most in the *simple* and *standard* variants, where it lets plain-language text carry its own glossary.

## Writing the variants

| Level | Aim for |
| --- | --- |
| `simple` | Short sentences, concrete examples, direct address, zero jargon; explain any unavoidable term with stretchtext |
| `standard` | Plain language (klarspråk); why it matters to society; introduce key terms with stretchtext |
| `advanced` | Full precision and detail, including academic references; nothing simplified away |

Keep variants factually identical: same claims, different depth. When you update one variant, update them all; drift between variants is the main failure mode of this approach.

CI runs `python3 scripts/check_readability.py --strict` (non-blocking): it reports a LIX readability score per level per page, warns when a simpler level reads harder than a more advanced one, and warns when a heading section covers some levels but not all.

## Pages with reading levels

- [/about/description/](https://mishmash.no/about/description/) and [/no/about/description/](https://mishmash.no/no/about/description/): all three levels
- [/about/glossary/](https://mishmash.no/about/glossary/) and [/no/about/glossary/](https://mishmash.no/no/about/glossary/): every entry at all three levels, generated from `glossary.yml`
- `/wp1/` to `/wp7/`, with the WP1 Bokmål mirror at `/no/wp1/`; the remaining WP mirrors and their leader review are issue #61 work
- The generated Nynorsk pages of all of these, under `/nn/`

The mechanism is language-independent: level labels come from `audiences.yml` per language, and the switcher label follows `page.lang`. The abbreviation toggles described in [[Site Features]] use the same stretchtext styling.

The seven work package pages share one pattern: the intro, description, research questions, approaches and sustainability sections carry all three levels, while the leaders, members, projects and events sections are shared. The advanced text is the page as it was written; the simple and standard texts are drafts until the work package leaders have read them. `python3 scripts/check_readability.py --strict` reports the LIX score per level and fails when a section covers some levels but not all, or when the levels are out of order; in CI that step is non-blocking.

## How this page has developed

- The description page was the pilot for reading levels.
- August 2026: the Norwegian glossary terms were consolidated against Teknologirådet's list.
- 25 September 2026: reading levels were added to all seven work package pages; WP1 was the pilot for issue #61. Its LIX scores were 29, 45 and 58.
- 26 September 2026: the default reading level changed from simple to advanced, and the glossary terms gained a Nynorsk form.
