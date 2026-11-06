Time to change the real website. This page walks through one small edit, click by click, in your web browser. No software to install, no command line.

Before you start you need a GitHub account with access to the MishMash organisation. If you do not have that yet, do [[Start Here]] first.

## What we are going to do

Fix a small piece of text on a page of mishmash.no, and watch it go live.

We are deliberately picking something tiny. The point of this exercise is not the edit, it is to prove to yourself that the loop works: change text, save, see it on the website. Once you believe that, everything else is variations on the theme.

## Step 1: find the page

Every page on mishmash.no has a matching file in the repository. The path is usually predictable:

| Page on the website | File in the repository |
| --- | --- |
| `mishmash.no/about/` | `site/about/index.md` |
| `mishmash.no/faq/` | `site/faq/index.md` |
| `mishmash.no/wp3/` | `site/wp3/index.md` |
| `mishmash.no/no/about/` | `site/no/about/index.md` |

The pattern: take the address after `mishmash.no`, put `site/` in front of it, and add `index.md` at the end.

Open [the repository](https://github.com/MishMash-Norway/mishmash-web), click into the `site` folder, and find the file for a page you know. If you cannot guess where something lives, press `t` on the repository page and start typing the name of the file. GitHub filters the whole list as you type.

For a full map of what lives where, see [[Site Architecture]].

## Step 2: open the editor

With the file open, look at the row of small icons at the top right of the file contents. Click the pencil, `Edit this file`.

The file is now editable, right there in the browser.

If you see `Fork this repository and edit the file` instead of a plain pencil, stop. It means you do not have write access yet, and continuing would put your change in a personal copy that nobody publishes. Go back to step 2 of [[Start Here]].

## Step 3: look before you type

You are now looking at a Markdown file. At the top there is a block fenced by three dashes:

```
---
layout: default
title: FAQ
page_about:
  ...
---
```

That block is called frontmatter. It is settings, not content: the page title, which template to use, what shows up in search results. It is explained in [[Markdown Basics]].

For this first edit, leave the frontmatter alone. Everything below the closing `---` is the actual page text, and that is what we are changing.

## Step 4: make the change

Find a sentence below the frontmatter and improve it. Fix a typo, or reword something clumsy. Keep it to one sentence.

Most English pages have a Bokmål counterpart under `site/no/`, such as `site/no/faq/index.md` for the FAQ. If your sentence says something the Bokmål page says too, make the same change there; the two are kept in step by hand, and the Nynorsk page follows the Bokmål one by itself.

Two things to leave alone for now:

- Anything in curly braces, like `{% include events_wp_pages.html wp="WP1" %}`. Those are instructions to the website builder, and deleting one removes a chunk of the page.
- The `---` lines at the top and the settings between them.

If you want to check how your Markdown will look, click the `Preview` tab above the editing box.

## Step 5: save it

Click the green `Commit changes...` button at the top right.

A box appears asking for a description of your change. Replace the default text with something a colleague would understand in six months, for example `Fix typo on FAQ page`. The longer description field underneath is optional and you can leave it empty.

Underneath, leave the setting on `Commit directly to the main branch`.

Click `Commit changes`.

That is it. Your change is saved.

## Step 6: watch it go live

The website now rebuilds itself. This takes two to three minutes.

To watch it happen, open the [Actions tab](https://github.com/MishMash-Norway/mishmash-web/actions) of the repository. Your change appears at the top of the list with a yellow dot next to it while it is building.

- A green checkmark means it is done. Reload the page on mishmash.no and your text is there.
- A red cross means something went wrong. Nothing is broken that cannot be undone. Go to [[When Things Go Wrong]].

If the page looks unchanged after three minutes and the checkmark is green, your browser is showing you a cached copy. Reload with `Ctrl+Shift+R`, or `Cmd+Shift+R` on a Mac.

## What just happened

You edited a text file. GitHub saved the change and kept a permanent record of who made it and when. That record triggered a program that rebuilt all several hundred pages of mishmash.no from their text files and published the result.

Every change to the site works this way, including the ones made by the nightly scripts that keep the people directory up to date. There is no separate, more official way of editing that you are missing.

## A note on committing straight to main

You committed directly to the live site, with nobody reviewing it in between. That is on purpose: for a typo, the ceremony of review costs more than it saves, and being able to fix something in thirty seconds is worth a lot.

The trade-off is that there is no safety net, so two habits matter.

Read your change before you commit it. And learn how to undo one, which is the subject of [[When Things Go Wrong]] and takes about a minute to read.

Once you are editing more than single sentences, [[Branches and Pull Requests]] shows the safer way of working, where changes are checked before they reach the live site. Use it for anything substantial.

## Next

- [[Markdown Basics]]: the formatting you will need, in five minutes
- [[Adding News]]: write a news post from a template
- [[Adding Events]]: add an event to the calendar
