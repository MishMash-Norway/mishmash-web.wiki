Tags describe research topics on person profiles, projects, and events. They power search, the people network graph, and topic filtering.

## Where tags live

| Location | Fields |
| --- | --- |
| `site/_directory/people/*/index.md` | `tags`, `search_keywords` |
| `site/_directory/projects/*/index.md` | `tags` |
| `site/_events/*.md` | `tags` |
| `site/_data/tag_groups.yml` | grouped tag lists for network display |
| `site/_data/tag_list.yml` | a tag vocabulary that nothing reads or writes; kept only as a record |
| `site/_data/tag_clustering.yml` | how search and the people network cluster tags |

`search_keywords` usually mirrors `tags` on person profiles (both are set by the NVA sync).

## Sources of tags

1. NVA/ORCID sync: research topics imported nightly (`scripts/enrich_directory_from_nva.py`)
2. Manual editing: events, projects, and fields NVA does not overwrite
3. Tag merge script: normalises variants site-wide

> Note: When a person has `urls.nva`, the nightly sync overwrites `tags` and `search_keywords`. The nightly CI runs `merge_tags.py` automatically after each NVA sync. Add new mappings to `config/tag_merge_map.yml` when `--report` finds unmapped duplicates.

## Tag merge system

Configuration: `config/tag_merge_map.yml`

```yaml
merges:
  Artificial intelligence:
    - Artificial Intelligence
    - AI

  Human computer interaction:
    - Human-Computer Interaction
    - Human–Computer Interaction

aliases:
  Digital libary: Digital library
```

Each canonical key absorbs listed variants. The script updates front matter and `tag_groups.yml`.

### Commands

```bash
python3 scripts/merge_tags.py --report      # audit usage, find unmapped duplicates
python3 scripts/merge_tags.py --report --suggest  # print YAML for new groups
python3 scripts/merge_tags.py --dry-run       # preview changes
python3 scripts/merge_tags.py                 # apply mappings
```

### Workflow

1. Run `--report` to see duplicate or near-duplicate tags
2. Add mappings to `config/tag_merge_map.yml`
3. Run `--dry-run` to preview
4. Run without flags to apply
5. Commit the map file and updated content

## Tag groups (people network)

`site/_data/tag_groups.yml` maps specific tags to broader labels on the network page (e.g. "Music Technology" → "Music & sound"). Groups match by exact tag first, then substring `patterns`.

When adding merge mappings, run `merge_tags.py` so `tag_groups.yml` stays consistent.

## Tag vocabulary and clustering

The vocabulary in use is whatever the built search index holds, visible on `/search/` with clustering switched off. `site/_data/tag_list.yml` is a snapshot that no script generates and nothing on the site reads.

`site/_data/tag_clustering.yml` controls how `/search/` and `/lab/people-network/` group tags. The source is `offline`, which loads the precomputed groups from `site/assets/data/tag-clusters.json`; `runtime` would cluster in the browser instead. No script in the repository regenerates the clusters file.

## Event tags vs categories

On events, categories include work packages (`WP1`, `MeshUp`, …). Tags are topic keywords only, so do not put WP labels in `tags`. See [[Adding Events]].

## How this page has developed

- 8 August 2026: the offline clustering option and `tag_list.yml` were added; the vocabulary file has not been regenerated since.
