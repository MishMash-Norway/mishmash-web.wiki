# MishMash Website Wiki

This wiki documents how the [mishmash.no](https://mishmash.no) website is built and how to add or update content.

## Pages

| Page | What it covers |
|---|---|
| [[Site Architecture]] | How Jekyll builds the site — folders, collections, layouts, config |
| [[Adding Events]] | How to create a new event page |
| [[Adding News]] | How to create a news post |
| [[Work Package Pages]] | Public and internal WP pages |
| [[Directory]] | The people and institutions directory — how it works and how to update it |
| [[Scripts and Automation]] | Python/Ruby utility scripts for data fetching and generation |
| [[Search]] | How the search index and search UI work |
| [[Deployment]] | How the site is built and deployed via GitHub Actions |

## Quick reference — content type overview

| Content type | Source folder | URL pattern | Layout |
|---|---|---|---|
| Events | `_events/` | `/events/{slug}/` | `event` |
| News | `_news/` | `/news/{slug}/` | `default` or `page` |
| WP pages (public) | `wp1/` … `wp7/` | `/wp1/` … `/wp7/` | `page` |
| WP pages (internal) | `internal/wp1/` … | `/internal/wp1/` … | `internal` |
| Directory — people | `directory/people/{slug}/` | `/directory/people/{slug}/` | *(collection)* |
| Directory — institutions | `directory/institutions/{slug}/` | `/directory/institutions/{slug}/` | *(collection)* |
| General pages | anywhere as `index.md` | mirrors folder path | `page` or `default` |

## Repository

[github.com/MishMash-Norway/mishmash-web](https://github.com/MishMash-Norway/mishmash-web)
