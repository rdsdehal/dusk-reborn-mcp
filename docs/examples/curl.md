# curl

Status: run against the live server on 2026-11-15.

List the tools:

```bash
curl -s https://pkmnreborn.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Call one:

```bash
curl -s https://pkmnreborn.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"check_pokedex_forms","arguments":{"names":["FrostMegaLugia","GlitterMegaRegice"]}}}'
```

Search the market:

```bash
curl -s https://pkmnreborn.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"search_pokemon","arguments":{"query":"shellder","color":"Shadow","limit":3}}}'
```

The legacy protocol revisions allow calling `tools/list` and `tools/call` without an `initialize` step, as above.
