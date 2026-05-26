This wiki documents how the [mishmash.no](https://mishmash.no) website is built and how to add or update content.

## Pages

- [[Site Architecture]]: How Jekyll builds the site (folders, collections, layouts, config)
- [[Adding Events]]: How to create a new event page
- [[Adding News]]: How to create a news post
- [[Work Package Pages]]: Public and internal WP pages
- [[Directory]]: The people and institutions directory and how to update it
- [[Scripts and Automation]]: Python/Ruby utility scripts for data fetching and generation
- [[Search]]: How the search index and search UI work
- [[Deployment]]: How the site is built and deployed via GitHub Actions
- [[Maintaining the Page]]: Day-to-day maintenance checklist, validation steps, and common pitfalls

## Quick reference — content type overview

- Events: Source `_events/`, URL `/events/{slug}/`, layout `event`
- News: Source `_news/`, URL `/news/{slug}/`, layout `default` or `page`
- WP pages (public): Source `wp1/` to `wp7/`, URL `/wp1/` to `/wp7/`, layout `page`
- WP pages (internal): Source `internal/wp1/` and similar, URL `/internal/wp1/` and similar, layout `internal`
- Directory people: Source `directory/people/{slug}/`, URL `/directory/people/{slug}/`, collection output
- Directory institutions: Source `directory/institutions/{slug}/`, URL `/directory/institutions/{slug}/`, collection output
- General pages: Source `index.md` files, URL follows folder path, layout `page` or `default`

## Repository

[github.com/MishMash-Norway/mishmash-web](https://github.com/MishMash-Norway/mishmash-web)
