# REST API

The same data as the MCP tools is available as plain JSON over `GET`, with no key and no account. The machine-readable
description is the [OpenAPI file](https://pkmnreborn.com/api/v1/openapi.json). The base URL is
`https://pkmnreborn.com/api/v1`.

| Route | What it returns |
|---|---|
| `GET /pokedex/{species}/variants` | Every registered form of one species (same data as `get_pokedex_variants`) |
| `GET /pokedex/variants?names=A,B` | Whether each exact name exists, 1 to 25 names (same data as `check_pokedex_forms`) |
| `GET /market` | Colored forms with reference prices. Filters: `q`, `color`, `type`, `generation`, `sort`, `priced_only`, `page`, `per_page` (up to 100) |
| `GET /market/summary` | Market totals, the last 30 days and how prices are made |
| `GET /market/trending` | The last 30 days: biggest risers, fallers and most traded |
| `GET /market/{name}` | One colored form |
| `GET /market/{name}/history` | Recorded sales (`limit` up to 500) and the daily reference price series |

Responses are wrapped as `{"api_version": "v1", "data": ..., "meta": ...}`.

```bash
curl -s https://pkmnreborn.com/api/v1/pokedex/Mew/variants
curl -s 'https://pkmnreborn.com/api/v1/pokedex/variants?names=FrostMegaLugia,GlitterMegaRegice'
curl -s 'https://pkmnreborn.com/api/v1/market?q=shellder&color=Shadow&per_page=5'
curl -s https://pkmnreborn.com/api/v1/market/ShadowShellder/history?limit=5
```

The same rate limits and the same `404` when the Stock Market is off apply as for the MCP endpoint. Prices are GC coins,
the game's fictional currency. See [data-notes.md](data-notes.md).

The routes above were called on 2026-11-15 and all answered `200` (the names route answers `400` without `names`).
