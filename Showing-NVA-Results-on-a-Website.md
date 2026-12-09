This page explains how the [results page](https://mishmash.no/results/) on mishmash.no is filled from [NVA](https://nva.sikt.no/), the Norwegian national research archive, and how another centre or project can do the same. Nobody at MishMash types a result into the website: researchers register it once in NVA, and the site reads it from there every night.

## The idea

A Research Council centre already has to report its results through NVA. If every result is linked to the centre's project in NVA, the same records can feed the website, and the website and the report to the Research Council can never disagree. The work is in the registration, not in the website.

There are three parts:

1. A project in NVA that every result is linked to.
2. A script that asks NVA's open search API for all results linked to that project.
3. A scheduled job that runs the script every night and rebuilds the site.

## 1. Link every result to the project

MishMash is NVA project 2744839, which carries the Research Council grant. Researchers add the project under Project affiliation on the first page of the NVA registration form, for new results and for results registered earlier. The instruction we give everyone in the network is public at [mishmash.no/internal/nva](https://mishmash.no/internal/nva/), and it can be copied.

This is the step that decides whether the page is complete. A result without the project link does not appear on the website, and it is not counted for the centre either.

## 2. Ask NVA for the project's results

NVA's search API is open for reading and needs no login. One request returns the results linked to a project, 100 at a time:

```
https://api.nva.unit.no/search/resources?project=https://api.nva.unit.no/cristin/project/2744839&size=100&from=0
```

Replace 2744839 with your own project number, which is the number at the end of the project's address in NVA (`https://nva.sikt.no/projects/<number>`). Opening the address in a browser shows the raw records; `totalHits` says how many there are, and `from` pages through them.

A minimal script, which needs Python and the `requests` package, writes the title, year, type, authors, DOI and NVA link of every result as JSON:

```python
"""List every result tagged with an NVA project, newest first, as JSON."""
import json
import sys

import requests

PROJECT = sys.argv[1] if len(sys.argv) > 1 else "2744839"  # MishMash
SEARCH = "https://api.nva.unit.no/search/resources"
project_url = f"https://api.nva.unit.no/cristin/project/{PROJECT}"

hits, offset = [], 0
while True:
    r = requests.get(SEARCH, params={"project": project_url, "size": 100, "from": offset},
                     headers={"Accept": "application/json"}, timeout=30)
    r.raise_for_status()
    data = r.json()
    batch = data.get("hits") or []
    hits.extend(batch)
    offset += len(batch)
    if not batch or offset >= int(data.get("totalHits") or 0):
        break

results = []
for h in hits:
    ed = h.get("entityDescription") or {}
    pd = ed.get("publicationDate") or {}
    ref = ed.get("reference") or {}
    results.append({
        "title": ed.get("mainTitle"),
        "year": pd.get("year"),
        "type": (ref.get("publicationInstance") or {}).get("type"),
        "authors": [(c.get("identity") or {}).get("name") for c in ed.get("contributors") or []],
        "doi": ref.get("doi"),
        "nva": f"https://nva.sikt.no/registration/{h.get('identifier')}",
    })
results.sort(key=lambda x: x["year"] or "", reverse=True)
json.dump(results, sys.stdout, ensure_ascii=False, indent=2)
print(f"\n{len(results)} results", file=sys.stderr)
```

Run it as `python nva_project_results.py 2744839 > results.json`. Any website that can read a JSON file can then show the list: a static site generator such as Jekyll or Hugo, a WordPress plugin, or a page with a little JavaScript.

## 3. Run it every night

MishMash runs the script in [GitHub Actions](https://docs.github.com/en/actions) at 05:00 UTC, commits the data file if anything changed, and rebuilds the site. A result registered in NVA during the day is on the website the next morning. A minimal workflow:

```yaml
name: Sync results from NVA
on:
  schedule:
    - cron: "0 5 * * *"
  workflow_dispatch:
permissions:
  contents: write
jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v6
        with:
          python-version: "3.12"
      - run: pip install requests
      - run: python nva_project_results.py 2744839 > data/results.json
      - run: |
          git config user.name "github-actions"
          git config user.email "github-actions@users.noreply.github.com"
          git add data/results.json
          git diff --cached --quiet || git commit -m "Sync results from NVA"
          git push
```

A cron job on any server does the same.

## What the MishMash site adds

The script above is the core. The [script the site runs](https://github.com/MishMash-Norway/mishmash-web/blob/main/scripts/sync_results_from_nva.py) does more with the same records:

- Groups the NVA result types (lecture, conference lecture, academic article, media interview and so on) into a shorter list for filtering.
- Writes a full reference for each result, with the journal or venue, and keeps the abstract.
- Links each contributor to their page in the site's [[Directory]] and each institution to its own page.
- Records the language of each result, so the page can be filtered by language.
- Asks [OpenAlex](https://openalex.org/) and [Crossref](https://www.crossref.org/) whether each publication is free to read (`enrich_results_from_openalex.py`).

The site also reads people's affiliations and selected works from NVA in the same nightly run; see [[Scripts and Automation]] for the whole chain. All the code is open in the [mishmash-web repository](https://github.com/MishMash-Norway/mishmash-web).

## Things to know

- Reading needs no login. The site's nightly job has NVA API credentials, but the results query returns the same records without them.
- NVA has no licence statement on its metadata. Showing a centre's own results on its own website is uncontroversial, but check with Sikt before republishing other people's records on a large scale.
- Results by members who are not at a Norwegian institution are not in NVA. MishMash asks them to register in their [ORCID](https://orcid.org/) profile and tell the centre.
- NVA has no type for software. MishMash registers software as a dataset whose abstract starts with "Software.".
- The page is only as good as the registrations. An abstract and an open full text make each entry useful; the [registration instruction](https://mishmash.no/internal/nva/) asks for both.

Questions go to [contact@mishmash.no](mailto:contact@mishmash.no).
