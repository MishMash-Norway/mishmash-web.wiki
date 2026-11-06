This wiki documents the [mishmash.no](https://mishmash.no) website: how to edit it, how it is built, and why it works the way it does.

The site belongs to the MishMash Centre for AI and Creativity, a Norwegian research consortium on AI and creativity running from 2025 to 2030. It is published in English, Bokmål and Nynorsk. The source is at [github.com/MishMash-Norway/mishmash-web](https://github.com/MishMash-Norway/mishmash-web).

## Where to start

New to GitHub, and want to change something on the website. Read [[Start Here]], then [[Your First Edit]]. Together they take about half an hour, and at the end of them you will have changed the live site. No software to install, no command line, no prior knowledge assumed.

Comfortable editing in the browser, and want to add content. Go to [[Adding News]], [[Adding Events]] or [[Adding Images]]. Each begins with a template you can copy.

Editing often, and want better tools. [[Editing in VS Code]] moves you onto your own machine, [[Using GitHub Copilot]] adds AI assistance free through GitHub Education, and [[Running the Site Locally]] lets you see the site as you write it.

Using AI to help edit the site. Point the agent (Copilot, Codex, Claude or another) at the repository's [AGENTS.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/AGENTS.md); Copilot and Claude Code read it by themselves through `.github/copilot-instructions.md` and `CLAUDE.md`. See also [CONTENT_HANDOVER.yml](https://github.com/MishMash-Norway/mishmash-web/blob/main/CONTENT_HANDOVER.yml) for machine-readable content rules, source paths, automation warnings, validation commands, and writing style. It includes guidance for news, events, MeshUps, partner content, and directory people.

Building or maintaining the site. The reference section covers the architecture, the directory, the automation and the deployment pipeline. [[Nynorsk]] explains the third language version, and [[Lab]] how to publish a browser experiment.

Wondering why any of this is set up as it is. [[Web Philosophy]] is the argument for a plain-text site in a public repository rather than a content management system.

## Everyone should do this

Sign up for [GitHub Education](https://github.com/education). It is free for academic staff and students, and it includes GitHub Copilot. Step 3 of [[Start Here]] has the detail.

## All pages

Getting started

- [[Start Here]]: account, access, GitHub Education
- [[Your First Edit]]: change something on the live site, click by click
- [[Markdown Basics]]: the formatting you need, plus frontmatter

Everyday editing

- [[Adding News]]: write a news post
- [[Adding Events]]: add an event and a calendar entry
- [[Adding Images]]: upload and reference pictures
- [[When Things Go Wrong]]: read the errors, undo a change

Working on your own machine

- [[Editing in VS Code]]: clone the site, edit and commit without the command line
- [[Using GitHub Copilot]]: AI assistance, and how to declare it
- [[Branches and Pull Requests]]: the safer way to make larger changes
- [[Running the Site Locally]]: build and preview before you publish

Reference

- [[Site Architecture]]: repository layout, collections, layouts, data files
- [[Visual Identity and Theming]]: the 2026 identity, where it lives, and how to swap the site's look
- [[Site Features]]: gallery, FAQ, chat, pulse, lab, open data, partner feeds
- [[Directory]]: people, institutions, projects, roles, the nightly sync
- [[Tags and Keywords]]: keeping research tags consistent
- [[Work Package Pages]]: public and internal work package pages
- [[Page Metadata]]: the "About the page" footer block
- [[Adaptive Content]]: reading levels and stretchtext
- [[Nynorsk]]: the third language version and how to review it
- [[Terminology]]: the glossary and the term list, in three languages
- [[Lab]]: browser experiments and heritage objects
- [[Search]]: the search index and interface
- [[Deployment]]: what runs when, and where it publishes
- [[Scripts and Automation]]: the Python and Node automation
- [[Maintaining the Page]]: the maintenance runbook

Background

- [[Web Philosophy]]: why the site works this way
- [[Student Development]]: student frontend themes and backend projects

## Where content lives

Paths are relative to `site/` in the repository. Published addresses drop the `site/` prefix.

| Content | Source | Published at | Layout |
| --- | --- | --- | --- |
| Pages | `**/index.md` | Follows the folder path | `page` or `default` |
| Events | `_events/*.md` | `/events/{slug}/` | `event` |
| News | `_news/*.md` | `/news/{slug}/` | `page` |
| Work packages | `wp1/` … `wp7/` | `/wp1/` … `/wp7/` | `page` |
| Work packages, internal | `internal/wp1/` … | `/internal/wp1/` … | `internal` |
| People | `_directory/people/{slug}/` | `/people/{slug}/` | `person` |
| Institutions | `_directory/institutions/{slug}/` | `/institutions/{slug}/` | `page` |
| Projects | `_directory/projects/{slug}/` | `/projects/{slug}/` | `page` |
| Vacancies | `vacancies/index.md` | `/vacancies/` | `page` |
| Results | `results/index.md` and `_data/mishmash_results.yml` | `/results/` | `page` |
| Nynorsk | `nn-auto/` (generated, git-ignored) and reviewed pages in `nn/` | `/nn/…` | as the source page |

Older `/directory/people/…` and `/directory/institutions/…` addresses redirect, through `redirect_from` in the frontmatter.

## Scale

The nightly sync adds people and projects, so the numbers move. Count the entries rather than quoting a figure:

```
ls -p site/_directory/people | grep / | grep -vc _template
ls -p site/_directory/institutions | grep / | grep -vc _template
ls -p site/_directory/projects | grep -c /
ls site/_events/*.md | wc -l
```

Measured on 6 November 2026: 251 people, 65 institutions, 39 projects and 50 events.

## Languages

- English is the default, at the root: `/about/`, `/events/` and so on
- Norwegian bokmål lives under `site/no/…`, with `lang: nb` and `translation_url` linking the two
- Norwegian nynorsk is generated from bokmål by `scripts/build_nynorsk.py` into `site/nn-auto/` (git-ignored) at build time; a reviewed page placed at `site/nn/<path>` takes precedence. See [[Nynorsk]]
- Interface strings are in `site/_data/translations.yml`; the nynorsk strings are generated into `translations_nn.yml`
- The language order is in `site/_data/languages.yml`

## Automation in one paragraph

Merging to `main` publishes the site. Every night at 05:00 UTC a workflow refreshes people and publications from the national research archive and ORCID, resolves Wikidata identifiers, repairs cross-links, normalises tags, fetches Research Catalogue expositions and members' own posts, looks up open-access status, fetches the centre's grant from the Research Council's project database, regenerates the bubble artwork, builds listing and partner thumbnails, marks provenance on generated images, validates the directory, commits whatever changed and starts the deploy itself. Directory validation and a set of quality checks also run on every pull request. See [[Deployment]].

## How this page has developed

- August 2026: the directory held about 170 people, 40 institutions and 38 projects, and the site about 45 events.
- 26 September 2026: the counts became a measurement, the news layout and the nynorsk mirror were corrected, and the nightly list caught up with the workflow.
- 6 November 2026: the counts were measured again, Terminology joined the page list, and the nightly paragraph gained the grant lookup and the deploy it starts.
