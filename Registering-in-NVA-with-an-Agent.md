Everything you do in MishMash, a talk, a paper, a performance, a dataset, should be in [NVA](https://nva.sikt.no/), the Norwegian national research archive, and linked to the MishMash project. The centre reports to the Research Council from NVA, and the website's [[Directory]] reads people's work from it every night. A record without the project link does not count for the centre.

This page explains how a coding agent (GitHub Copilot, Claude Code, Codex or similar) can do most of the work, while you keep control of the login and the publish button. If you register one or two things a year, the NVA web form is quicker; the agent route pays off when you have a backlog.

## The MishMash project in NVA

Link every record to this project:

- MishMash Centre for AI and Creativity, `https://api.nva.unit.no/cristin/project/2744839`

In the web form, search for "MishMash" under Projects. For records you have already registered, open each one and add the project; that is the most common gap.

## The division of labour

The agent:

1. Finds what is missing. NVA's public search needs no login: `https://api.nva.unit.no/search/resources?contributor=<your NVA person URL>&size=100` lists your records, and the agent can compare them with your CV, your calendar, your Zenodo records or your folders of slides.
2. Collects the facts for each missing item from your own files: the title as it stood on the programme or the slide, date, place, organiser, language, co-authors or co-presenters.
3. Writes one record per item in NVA's publication format, and a readable list of the same records for you to check. Anything it does not know, it puts in square brackets, and a record with a bracket left in it is never sent.
4. Writes a small script that sends the records to NVA as drafts, with a dry run that shows what would be sent.

You:

1. Read the list, fill in the brackets, and correct what is wrong.
2. Run the script yourself, with your own login (below). It creates drafts only.
3. Open each draft in NVA, check it, attach the slides or the paper if you want, and press Publish.

Nothing is published by the agent, and the agent never sees your login.

## The record format

Ask the agent to start from one of your own published records rather than from the documentation. Any record can be read in full without a login:

    curl -s -H "Accept: application/json" https://api.nva.unit.no/publication/<identifier>

The identifier is the last part of the record's address in NVA. Copy its shape: your person and affiliation identifiers, the project list, and the category. Categories that cover most of what MishMash people do:

| What | NVA category |
|---|---|
| Invited talk or lecture | `Lecture` |
| Talk in a conference programme | `ConferenceLecture` |
| Panel, workshop, board presentation | `OtherPresentation` |
| Concert or performance | `MusicPerformance` |
| Paper in conference proceedings | `AcademicChapter` inside an `Anthology` record for the volume |
| Dataset or software on Zenodo | research data, with the DOI |

Two things that trip agents up. Event times are stored in UTC, so a Norwegian date starts at 23:00 the day before in winter and 22:00 in summer. And a proceedings paper needs the volume to exist as its own record first, so it goes in two steps: create the volume, then the chapter that points to it.

## Logging in

NVA has no personal API keys. The script uses the same login as the web application:

1. Log in at [nva.sikt.no](https://nva.sikt.no/).
2. Open the browser's developer tools, then Application (Storage in Firefox), Local Storage, the nva.sikt.no entry.
3. Copy the value of the key ending in `.accessToken`. It lasts about an hour.
4. In your own terminal, not in the agent's chat: `export NVA_TOKEN='<paste>'`, then run the script, first as a dry run and then for real.

Do not paste the token into a chat with an agent, and do not save it in a repository. A token is your identity in NVA for that hour. A good script checks how long the token has left before it sends anything, and reports honestly how many drafts were created and which failed.

## A prompt to start from

> Read my NVA records from the public search API and compare them with the talks in [folder] and the papers in [list]. For each item that is missing, write an NVA record in the format of my published record [identifier], linked to the MishMash project (cristin/project/2744839). Put anything you are unsure of in square brackets. Write the records to a JSON file, a readable Markdown list of the same records, and a script that posts them to https://api.nva.unit.no/publication/ as drafts using a token from the NVA_TOKEN environment variable, with a dry run by default. Do not run the script.

## When something goes wrong

- 401 Unauthorized: the token has expired, or you copied the wrong key. Log in again and copy `.accessToken`.
- A record appears twice: keep a list of what the script has created, and let the script skip anything on it.
- Co-authors entered by name only are not linked to their NVA profiles. Check them in the form before publishing.
- Attaching files through the API is not straightforward; use the web form for that.

Questions go to the MishMash administration.
