# Tuvalu Administrative Divisions / Tuvalu



## Overview

| Item | Details |
|------|---------|
| Island | 8 |
| Village | 34 |
| Coordinates | ✅ Included (all levels) |
| Formats | JSON, NDJSON, CSV |
| License | CC-BY-4.0 |
| Last Updated | 2026-06-09 |
| Website | [openadmindata.org/tv](https://openadmindata.org/tv/) |
| API | [openadmindata.org/api/tv](https://openadmindata.org/api/tv/) |

## Browse by Island

| # | Island | Villages | Link |
|---|----|----|------|
| 1 | Nanumanga | 2 | [Browse](divisions/nanumanga/) |
| 2 | Nanumea | 7 | [Browse](divisions/nanumea/) |
| 3 | Niutao | 2 | [Browse](divisions/niutao/) |
| 4 | Nui | 2 | [Browse](divisions/nui/) |
| 5 | Vaitupu | 7 | [Browse](divisions/vaitupu/) |
| 6 | Nukufetau | 2 | [Browse](divisions/nukufetau/) |
| 7 | Funafuti | 9 | [Browse](divisions/funafuti/) |
| 8 | Nukulaelae | 3 | [Browse](divisions/nukulaelae/) |

## Data Files

| File | Format | Description |
|------|--------|-------------|
| [all-island.json](data/all-island.json) | JSON | All 8 island records |
| [all-village.json](data/all-village.json) | JSON | All 34 village records |
| [all-flat.json](data/all-flat.json) | JSON | Levels 1-1 flat array |
| [all-flat.ndjson](data/all-flat.ndjson) | NDJSON | Streaming format |
| [all-flat.csv](data/all-flat.csv) | CSV | Spreadsheet format |
| [hierarchy.json](data/hierarchy.json) | JSON | Nested tree |
| [schema.json](data/schema.json) | JSON Schema | Data schema |

## Quick Start

### Python

```python
import json

with open("data/all-island.json", "r", encoding="utf-8") as f:
    data = json.load(f)

for r in data:
    print(f"{r['name']['local']} ({r['name']['en']}) — {r['children_count']['village']} villages")
```

### JavaScript

```javascript
import { readFileSync } from "fs";

const data = JSON.parse(readFileSync("data/all-island.json", "utf-8"));
console.log(`Total: ${data.length} islands`);
```

## Schema

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier |
| `level` | integer | 1=island, 2=village |
| `level_name` | object | Level label (local + English) |
| `name.local` | string | Name in local script |
| `name.en` | string | English name |
| `name.slug` | string | URL-safe slug |
| `parent` | object/null | Parent division reference |
| `ancestors` | array | Full ancestor chain |
| `children_count` | object | Count of children per level |
| `zip_codes` | array | Postal codes (where available) |
| `geo.lat` | string | Latitude (WGS84) |
| `geo.lon` | string | Longitude (WGS84) |

Full schema: [data/schema.json](data/schema.json)

## Hierarchy Browse

```
divisions/{island-slug}/
```

Villages are listed inline in each island's README.

## AI Integration

- [llms.txt](docs/llms.txt) — Quick reference for AI agents
- [llms-full.txt](docs/llms-full.txt) — Summary with per-island links
- [Per-island data](docs/llms-full/) — Full data by island

## Citation

```
Tuvalu Administrative Divisions Dataset (CC-BY-4.0)
URL: https://github.com/open-admin-data/tuvalu-administrative-divisions
```

See [CITATION.cff](CITATION.cff) for machine-readable citation.

## License

- **Data**: [CC-BY-4.0](LICENSE)

## Related

- [Open Admin Data](https://openadmindata.org) — Browse, search and explore administrative divisions for every country
- [open-admin-data](https://github.com/open-admin-data) — GitHub organization with all country repos
- [ListBase](https://www.listbase.org) — Structured reference data for every country
