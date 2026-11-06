Nothing you can do in the browser editor is unrecoverable. Every version of every file is kept forever, so the worst case is always "put it back the way it was". This page shows how.

## Reading the signals

After you commit, look at the [Actions tab](https://github.com/MishMash-Norway/mishmash-web/actions). Your change is at the top.

| What you see | What it means |
| --- | --- |
| Yellow dot | Still running. Two to three minutes is normal |
| Green checkmark | Done. Your change is live |
| Red cross | Something failed. Read on |

Two separate things run on every change, and they behave differently.

`Deploy Jekyll site to Pages` builds and publishes the site. If this one fails, nothing is published and mishmash.no keeps showing the previous version. The live site is safe; your change simply is not on it.

`Web Quality Checks` runs eleven jobs on the result: directory data (with the dash, Liquid, terminology, event picture and event time checks, the script tests and the image provenance check), the build, internal links, HTML validity, accessibility, the menus, abbreviations and contrast, the Ask MishMash retrieval score, and, without blocking, external links, the student themes, visual regression and Lighthouse. This one is a report, not a gate. When you commit directly to `main`, a failure here does not stop publication. The site goes live with the problem, and the red cross is telling you to go and fix it.

That asymmetry is the main reason to use [[Branches and Pull Requests]] for anything larger than a sentence. On a pull request, the checks run before the change reaches the live site.

## Finding out what actually broke

Click the red cross, then the name of the failed job in the left-hand column, then the failed step. The log opens.

The message you want is usually near the bottom, often a few lines above the end. Scroll up from the bottom rather than reading from the top.

## The failures you will actually meet

### The build failed and the page mentions YAML or frontmatter

Nine times out of ten this is the frontmatter block at the top of the file.

- A colon inside an unquoted title. `title: MeshUp: machine listening` breaks; `title: "MeshUp: machine listening"` is fine.
- Indentation with tabs instead of spaces. YAML does not accept tabs.
- A missing `---` line, or a blank line above the opening one. The block must be the very first thing in the file.
- A stray quotation mark, or a smart quote pasted from Word. Straight quotes only.

### Validate directory data failed

Something is inconsistent in `site/_directory/`. The message says which entry and what is wrong. Usually a cross-link pointing at a person or institution that does not exist, or a link that is not reciprocal: if an institution lists a person, that person must list the institution.

The full rules are in [[Directory]]. This check blocks nothing when you commit to `main`, but it should be fixed, because the nightly sync depends on the data being sound.

### Check links in generated HTML failed

An internal link points at a page that does not exist. The log names the source page and the broken address.

Usual causes: a typo in the address, a missing or extra trailing slash, or a link written as `/about` when the page is at `/about/`. Note that this check ignores external links; those are covered by a separate, non-blocking audit.

### Validate HTML failed

Raw HTML in a page is malformed, most often a tag that was opened and not closed. If you have not written any HTML, look for an unclosed `<div>` in something you pasted.

### Accessibility scan failed

Usually a missing image description or insufficient colour contrast. See [[Adding Images]] for alternative text. The log names the page, the rule and the element. The scan runs two engines (axe-core and HTML CodeSniffer) on the pages listed in `.pa11yci.json`, and a single error fails it. It runs at WCAG 2.1 level AAA, where text needs a contrast of 7:1, above the level AA the law requires, as the [accessibility statement](https://mishmash.no/accessibility/) says; the threshold is not something to raise. If a new kind of page is added, add one example of it to the list. The kiosk page at `/kiosk/` is left out on purpose: it is an experiment for information screens.

### Menus, abbreviations and contrast failed

The job opens the menus, unfolds the abbreviations and measures the text colours in states a page scan cannot reach: the focused skip link, an open menu, a search result. A contrast failure names the selector, the two colours and the ratio, which has to reach 7:1, or 4.5:1 for large text. Use the colour tokens in `brand.css` rather than a new grey; see [[Visual Identity and Theming]].

The same job measures the main site with `measure_aaa.mjs`: a paragraph wider than 80 characters, or a link or control outside running text smaller than 24 by 24 pixels, fails it. The log lists each one with its size and page. A new layout that sets its own width or a small button is the usual cause; the rules at the end of `custom.css` show the pattern.

## Undoing a change

### Undo one commit

This is the one to know.

1. Open the [commit history](https://github.com/MishMash-Norway/mishmash-web/commits/main) of the repository.
2. Find your commit and click its description.
3. Click the `...` menu at the top right of the commit view.
4. Choose `Revert`.
5. GitHub offers to create a pull request that undoes exactly that change. Create it, then merge it.

The original commit stays in the history, nothing is erased, and a new commit puts the files back as they were. Two minutes later the site is back to normal.

### Go back to an earlier version of one file

1. Open the file in the repository.
2. Click `History` at the top right.
3. Click the version you want.
4. Click `View file` to see it as it was at that point.
5. Copy what you need into the current version, or click the `...` menu and choose `Revert` on that commit.

### Recover something you deleted

Nothing is ever really gone. Find the commit that deleted it in the history and revert it, exactly as above.

## Nothing failed, but the page looks wrong

Check the green checkmark is against your commit and not an older one.

Reload the page bypassing the cache: `Ctrl+Shift+R`, or `Cmd+Shift+R` on a Mac.

If the whole page below a certain point has vanished, you probably deleted a line in curly braces such as `{% include events_wp_pages.html wp="WP1" %}`. That is Liquid, and it pulls in a section of the page. Revert and try again.

If your text appears but the formatting is wrong, it is Markdown rather than the build. Check that you left a blank line between paragraphs and before lists. See [[Markdown Basics]].

If an event does not show up, check the date, including the year, and check that the work package is in `categories` and not in `tags`. See [[Adding Events]].

If part of a page is missing and you are editing a template rather than content, suspect the condition that decides whether to show it. Liquid has no operator precedence and no brackets: it reads a chain of `and` and `or` from the right, one operator at a time. A chain of only `and`, or only `or`, behaves as you would expect. A chain that mixes them does not:

```liquid
{% if a and a != '' or b and b != '' %}
```

means `a and (a != '' or (b and b != ''))`, so it demands `a` before it will look at `b`.

Write one test per line instead, and combine the results:

```liquid
{% assign has_summary = false %}{% if page.summary and page.summary != '' %}{% assign has_summary = true %}{% endif %}
{% assign has_website = false %}{% if page.urls.website and page.urls.website != '' %}{% assign has_website = true %}{% endif %}
{% if has_summary or has_website %}
```

`scripts/check_liquid_conditions.py` reports any condition that mixes the two operators, and runs on every push to `main` and every pull request.

## When to ask instead

Ask if the same check keeps failing after two attempts, if the failure is in a file you did not touch, or if you are about to change something shared such as a layout, `custom.css`, or `_config.yml`. Small mistakes there affect every page on the site.

Open an issue in [the repository](https://github.com/MishMash-Norway/mishmash-web/issues) or write to contact@mishmash.no. Paste the error message and link the commit; that is usually enough for someone to see the problem immediately.

## Related

- [[Branches and Pull Requests]]: how to get the checks to run before publication
- [[Running the Site Locally]]: catch build errors on your own machine first
- [[Deployment]]: what the workflows do in full

## How this page has developed

- An institution-page condition of this form once required a summary before it showed the website or Wikipedia links, so institutions without a description lost their links. That is the case behind the Liquid example above.
- 26 September 2026: the list of jobs caught up with the workflow, and the kiosk exemption was noted.
- 6 November 2026: the menus, abbreviations and contrast job joined the list, and the accessibility scan was described at level AAA.
