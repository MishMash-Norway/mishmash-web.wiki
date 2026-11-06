Committing straight to `main` publishes immediately. That is convenient for a typo and risky for anything bigger, because the quality checks report the problem after the site is already live.

A branch fixes that. You make your changes somewhere separate, the checks run there, and only then does it reach mishmash.no.

Use a branch for a new page, a restructured section, anything touching layouts, CSS or `_config.yml`, anything spanning several files, and anything you would like a second pair of eyes on. Use it for anything you are unsure about.

## The idea in one paragraph

A branch is a parallel copy of the site where you can work without affecting the live version. A pull request is a request to fold that copy back into `main`. While the pull request is open, GitHub runs all the quality checks and shows the result, and anyone can comment. Merging it publishes the change.

## In the browser

You have almost done this already. It is one different choice at the commit step.

1. Edit a file the usual way, as in [[Your First Edit]].
2. Click `Commit changes...`.
3. This time choose `Create a new branch for this commit and start a pull request` instead of committing to `main`.
4. Name the branch something descriptive, for example `add-meshup12-event`.
5. Click `Propose changes`.
6. On the next screen, write a sentence about what you did and click `Create pull request`.

To add more files to the same pull request, keep editing while the branch is selected in the branch dropdown at the top left of the file view. Every commit you make there joins the pull request.

## In VS Code

1. Click the branch name in the bottom left corner of the window. It says `main`.
2. Choose `Create new branch...` and give it a name.
3. Edit, commit and push as usual, following [[Editing in VS Code]]. VS Code offers to publish the branch the first time.
4. Go to [the repository](https://github.com/MishMash-Norway/mishmash-web) in your browser. A yellow banner offers to open a pull request from your branch. Click it.

When you are finished, click the branch name in VS Code again and switch back to `main`, then pull.

## Reading the checks

On the pull request page, the checks appear at the bottom and take a few minutes.

| Check | Blocking | What it looks at |
| --- | --- | --- |
| Validate directory data | Yes | People, institutions and projects are consistent; also image provenance, dashes, Liquid conditions, terminology, event picture descriptions, event time offsets and the script unit tests |
| Build static site | Yes | The Nynorsk mirror holds to the glossary and the term list, the site builds at all, and every event page describes itself as a schema.org Event |
| Check links in generated HTML | Yes | No internal links point at missing pages |
| Validate HTML (Nu) | Yes | The generated HTML is well formed |
| Accessibility scan (Pa11y) | Yes | Contrast at WCAG AAA (7:1), image descriptions, keyboard access |
| Menus, abbreviations and contrast | Yes | The open menus and the unfolded abbreviations behave, text in states a page scan cannot reach reaches 7:1, lines stay within 80 characters and targets reach 24 pixels |
| Ask MishMash finds the right pages | Yes | The chat's retrieval scores at least 0.9 on the question set |
| External link audit (non-blocking) | No | Links to other websites still resolve |
| Student themes (non-blocking) | No | The themes build, and their front pages are scanned and screenshotted |
| Visual regression (non-blocking) | No | Seven stable pages still look as they did |
| Lighthouse (non-blocking) | No | Performance, accessibility and best practice scores |

A red cross means click through to the log and fix it. Push another commit to the same branch and the checks run again. There is no limit on attempts, and nothing is published while you iterate.

[[When Things Go Wrong]] covers what the common failures mean.

## Merging

When the checks are green, click `Merge pull request`, then `Confirm merge`. GitHub offers to delete the branch afterwards; accept, since it has served its purpose.

The site rebuilds and your change goes live, two or three minutes later.

## Asking for review

For anything you would like checked before it is published, add a reviewer from the panel on the right of the pull request, or paste the link to the pull request in an email or a message. Reviewers can comment on individual lines, which is far easier than describing where the problem is in prose.

Nothing forces a review. `main` requires no checks and no reviews, so you can merge your own pull request. Whether to ask is a judgement call, and asking is rarely wrong for a change that affects pages other people wrote.

## Conflicts

If GitHub says the branch cannot be merged automatically, you and someone else changed the same lines. Click `Resolve conflicts`, and GitHub shows both versions marked with `<<<<<<<` and `>>>>>>>`. Delete the markers and the text you do not want, keep what you do, and click `Mark as resolved`, then `Commit merge`.

If a conflict is in a file you do not understand, ask rather than guess. Resolving one badly can quietly delete someone else's work.

## Related

- [[When Things Go Wrong]]: what the failing checks mean
- [[Editing in VS Code]]: branches from the editor
- [[Deployment]]: what the workflows do in full
