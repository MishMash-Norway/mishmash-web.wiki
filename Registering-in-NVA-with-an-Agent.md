Talks, papers, performances, datasets, and other research outputs from MishMash should be registered in [NVA](https://nva.sikt.no/), the Norwegian national research archive, and linked to the MishMash project. The centre reports to the Research Council from NVA, and the website's [[Directory]] reads from it every night. Records without the project link are not counted for the centre.

This page explains how to use a coding agent (GitHub Copilot, Claude Code, Codex, or similar) to prepare and upload records, which you can later log in and publish from the NVA web page.

## The MishMash project in NVA

Link every record to this project:

- MishMash Centre for AI and Creativity, `https://api.nva.unit.no/cristin/project/2744839`

In the web form, search for "MishMash" under Projects. This also works for already registered records.

## The division of labour

The agent:

1. Finds what is missing. NVA's public search needs no login: `https://api.nva.unit.no/search/resources?contributor=<your NVA person URL>&size=100` lists your records, 100 at a time, and the agent can compare them with your CV, your calendar, your Zenodo records or your folders of slides. Your NVA person URL has the form `https://api.nva.unit.no/cristin/person/<number>`; the agent can find it with `https://api.nva.unit.no/cristin/person?name=<your full name>`.
2. Collects the facts for each missing item from your own files: the title as it stood on the programme or the slide, date, place, organiser, language, co-authors or co-presenters.
3. Writes one record per item in NVA's publication format, and a readable list of the same records for you to check.
4. Writes a small script that sends the records to NVA as drafts, with a dry run that shows what would be sent.

You:

1. Read the list, fill in the brackets with questions, and correct what is wrong.
2. Run the script yourself, with your own login (below). It creates drafts only.
3. Open each draft in NVA, check it, attach the slides or the paper if you want, and press Publish.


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
| Dataset or software | research data, with the DOI |
| Column or commentary in a journal or magazine | `JournalLetter` |
| Interviewed in a newspaper or online | `MediaInterview` |
| On radio, TV or a podcast | `MediaParticipationInRadioOrTv` |
| Op-ed or letter in a newspaper | `MediaReaderOpinion` |

Event times are stored in UTC, so a Norwegian date starts at 23:00 the day before in winter and 22:00 in summer. A proceedings paper needs the volume as its own record first: create the volume, then the chapter that points to it.

## Logging in

NVA has no personal API keys. The script uses the same login as the web application:

1. Log in at [nva.sikt.no](https://nva.sikt.no/).
2. Open the browser's developer tools, then choose Application/Storage -> Local Storage and look for the nva.sikt.no entry.
3. Copy the value of the key ending in `.accessToken`. It lasts about an hour.
4. In your own terminal, not in the agent's chat: `export NVA_TOKEN='<paste>'`, then run the script, first as a dry run and then for real.

Do not paste the token into a chat with an agent, and do not save it in a repository. The script should check that the token hasn't expired before sending anything (the token is a JWT: its middle part, base64-decoded, holds `exp` in seconds since 1970), and report how many drafts were created and which failed.

## For agents: the essentials

If you are an agent reading this page for a researcher, these are the facts you need.

- Read without a login. Search: `GET https://api.nva.unit.no/search/resources?contributor=<person URL>&size=100`, with the header `Accept: application/json`. The answer has `totalHits`, `hits` and, while there are more, `nextResults`, a URL for the next page: follow it until it is missing, since researchers often have more than a thousand records. One record: `GET https://api.nva.unit.no/publication/<identifier>`. A person: `GET https://api.nva.unit.no/cristin/person?name=<name>`.
- Search by person finds only records where the person is linked by identity. Someone entered by name only is not found, so an absence is a reason to search by title, not proof that the item is missing.
- Write as drafts. `POST https://api.nva.unit.no/publication/` with `Authorization: Bearer <token>` and `Content-Type: application/json` creates a draft owned by the token's user; nothing is published until the researcher presses Publish in the web form. Never handle the token yourself: write a script that reads it from the `NVA_TOKEN` environment variable, and let the researcher run it.
- The body is a `Publication` with an `entityDescription` (`mainTitle`, `language` as a lexvo URI such as `http://lexvo.org/id/iso639-3/nob` or `.../eng`, `publicationDate` with `year`, `month`, `day` as strings, `contributors`, and a `reference` with `publicationContext` and `publicationInstance`) and a `projects` list. Each contributor has `identity` (`id` as the person URL, `name`, and `orcId` if known), `affiliations` (organization URLs of the form `https://api.nva.unit.no/cristin/organization/<id>`, copied from the person's own record), a `role` (`Creator` for an author, `InterviewSubject` for an interview) and `sequence`. The project link is `{"type": "ResearchProject", "id": "https://api.nva.unit.no/cristin/project/2744839"}`. Copy everything else from one of the researcher's published records of the same category, since the context differs by category (an event for a talk, a journal channel for an article, a media channel for an interview).
- Leave a field you cannot confirm in square brackets, and make the script refuse to send any record that still has a bracket.

## Example prompt

You can ask your agent something like this: 

> Read my NVA records from the public search API and compare them with the talks in [folder] and the papers in [list]. For each missing item, write an NVA record in the format of my published record [identifier], linked to the MishMash project (cristin/project/2744839). Put anything you are unsure of in square brackets. Write the records to a JSON file, a readable Markdown list of the same records, and a script that posts them to https://api.nva.unit.no/publication/ as drafts using a token from the NVA_TOKEN environment variable, with a dry run by default. Do not run the script.

## When something goes wrong

- 401 Unauthorized: the token has expired, or you copied the wrong key. Log in again and copy `.accessToken`.
- A record appears twice: keep a list of what the script has created, and let the script skip anything on it. Before the first run, also search NVA for the title, since a co-author may already have registered the item.
- Co-authors entered by name only are not linked to their NVA profiles. Check them in the form before publishing.
- Attaching files through the API is not straightforward; use the web form for that.