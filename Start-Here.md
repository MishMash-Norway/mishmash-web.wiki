Welcome. This page is for you if you have never used GitHub before, and it assumes nothing.

By the end of it you will have an account, access to the website, and a free GitHub Education membership. Then you can go on to [[Your First Edit]] and change something real.

Set aside about twenty minutes. Most of that is waiting for approvals.

## What you are about to work on

[mishmash.no](https://mishmash.no) is the website of the MishMash Centre for AI and Creativity. It is a little unusual: there is no login page, no editing dashboard, no "publish" button of the kind you may know from WordPress.

Instead, the entire website is a folder of text files. Every page you see on mishmash.no is a text file somewhere in that folder. When you change one of those files, the website rebuilds itself and your change appears a couple of minutes later.

That folder lives on GitHub. So learning to edit the website is really just learning three small things:

1. Where the file for a given page is.
2. How to change text in it.
3. How to save your change so the website picks it up.

That is genuinely all. The rest of this wiki is detail you can look up when you need it.

Why the site is built this way, rather than on a normal content management system, is explained in [[Web Philosophy]]. It is worth reading eventually, but not now.

## Two words you will meet immediately

GitHub is a website that stores folders of files and remembers every change anyone ever makes to them. Think of it as a shared drive with a perfect memory. Our folder is called a repository, or repo, and ours is at [github.com/MishMash-Norway/mishmash-web](https://github.com/MishMash-Norway/mishmash-web).

Markdown is a way of writing formatted text using ordinary characters. You write `## Heading` to get a heading and `[text](link)` to get a link. If you have ever typed `*like this*` in a chat app to make something italic, you have already used something very close to Markdown. [[Markdown Basics]] covers everything you need, and it is a short page.

You do not need to learn Git, the command line, or anything about programming to do useful work here.

## Step 1: create a GitHub account

Go to [github.com/signup](https://github.com/signup) and create an account.

A few tips that will save you trouble later:

- Use your work email address. This matters for step 3, where GitHub checks that you work at a university.
- Pick a username you are happy to be seen publicly. Every change you make to the website is recorded under it, and the repository is public.
- Turn on two-factor authentication when GitHub asks. It is required for the organisation, so you will have to do it sooner or later.

## Step 2: get access to the website

Having an account is not the same as being allowed to edit our website. Someone has to add you to the MishMash-Norway organisation on GitHub.

Send your GitHub username to contact@mishmash.no and ask to be added to the MishMash-Norway organisation with write access. You will get an email invitation, and you have to click the accept link in it. It is easy to miss.

You can check whether it worked: open [the repository](https://github.com/MishMash-Norway/mishmash-web) and look at any file. If you see a pencil icon that says `Edit this file`, you are in. If instead you are told that you need to fork the repository first, the invitation has not gone through yet.

Do not go ahead and fork it. Wait for the invitation, otherwise your edits will end up in a personal copy of the site that nobody looks at.

## Step 3: sign up for GitHub Education

GitHub Education gives academic staff and students a free upgrade to their GitHub account. The part that matters for us is GitHub Copilot, an AI assistant that writes and explains text and code inside your editor. Paid separately it is not cheap, and through Education it costs nothing.

Everyone working on this website should sign up.

1. Go to [github.com/education](https://github.com/education).
2. Choose the teacher route if you hold a teaching or research position, or the student route if you are a student.
3. Apply with your university email address, and upload proof of affiliation when asked. A staff card, a screenshot of your entry in the university's staff directory, or an employment confirmation all work.
4. Wait. Approval usually takes a few days.

You do not need to wait for approval to continue. Everything up to [[Editing in VS Code]] works without it. Copilot enters the picture in [[Using GitHub Copilot]], which is where you will want it.

If you work with an AI agent, Copilot or another, the repository has a brief written for it, [AGENTS.md](https://github.com/MishMash-Norway/mishmash-web/blob/main/AGENTS.md). Copilot and Claude Code read it by themselves; [[Using GitHub Copilot]] has the detail.

## Step 4: make your first edit

That is the setup finished. Go to [[Your First Edit]] and change something on the live website.

## If you get stuck

Write to contact@mishmash.no, or open an issue in [the repository](https://github.com/MishMash-Norway/mishmash-web/issues). Neither is a bother. The wiki you are reading exists because the entry barrier to this way of working is real, and nobody expects you to clear it alone.
