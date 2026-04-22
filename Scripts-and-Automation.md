# Scripts and Automation

All scripts live in the `scripts/` folder. Python scripts require the virtual environment at `venv/`:

```bash
source venv/bin/activate
# or call directly:
venv/bin/python scripts/some_script.py
```

Python dependencies are listed in `scripts/requirements.txt`.

## Directory scripts

| Script | Purpose | How to run |
|---|---|---|
| `generate_directory_governance.py` | Generates `directory/people/` and `directory/institutions/` entries from the WP leaders, board, and council source pages. | `python scripts/generate_directory_governance.py --root . --reset` |
| `validate_directory.py` | Validates all directory entries: required fields, slug consistency, cross-link existence, bidirectional reciprocity. | `python scripts/validate_directory.py --root .` |
| `generate_directory_entries.py` | Earlier broad extractor — scans all site content. **Not recommended** (too many false positives); superseded by the governance script. | — |

## Event fetching scripts

| Script | Purpose | How to run |
|---|---|---|
| `fetch_uio_events.py` | Scrapes UiO/Ritmo event pages and generates Jekyll `_events/` Markdown files. | `python scripts/fetch_uio_events.py <url>` |
| `fetch_rss_to_events.py` | Converts RSS feed items into Jekyll event Markdown files. | `python scripts/fetch_rss_to_events.py <rss_url>` |
| `fetch_partner_ai_events.py` | Crawls partner institution sites for AI events and appends to `_data/partner_events.yml`. | `python scripts/fetch_partner_ai_events.py` |

## Image scripts

| Script | Purpose |
|---|---|
| `make_portraits_transparent.py` | Removes background from portrait images. |
| `convert_portraits_to_greyscale.py` | Converts portraits to greyscale. |
| `make_drawings_of_portraits.py` | Creates stylised drawing-versions of portraits. |
| `generate_bubble_gifs.sh` | Generates animated GIF variations of the MishMash bubble logo. |

## Partner and QR scripts

| Script | Purpose |
|---|---|
| `download_partner_logos.py` | Downloads partner institution logos. |
| `fetch_partner_og_data.py` | Extracts Open Graph metadata from partner sites. |
| `retry_failed_logos.py` | Retries failed logo downloads. |
| `make_qr_code.py` | Generates QR codes (used in `internal/qr-code/`). |

## Chat / knowledge base

| Script | Purpose |
|---|---|
| `build_knowledge_base.py` | Builds the knowledge base JSON for the AI chat interface from website content. |
