# Dusk Reborn MCP server

A read-only [Model Context Protocol](https://modelcontextprotocol.io) server for **Pokemon Dusk Reborn**, a free
fan-made browser game ([play it here](https://pkmnreborn.com)). It lets an AI assistant check which forms exist in the
game and what colored forms sell for between players, instead of scraping web pages.

This is an unofficial fan project. It is not affiliated with, endorsed by or connected to Nintendo, The Pokemon
Company, Creatures, GAME FREAK or Niantic. This repository holds documentation and examples only: no game code, no
game assets and no Pokemon artwork. The MCP results themselves contain links to the game's own sprite images, so a
client that renders those links will show artwork hosted by the game.

## Connect

The server is hosted by the game. There is nothing to install, no account and no API key.

```
https://pkmnreborn.com/mcp
```

Transport: Streamable HTTP, one JSON response per request, no sessions, no authentication.

**Claude Code**

```bash
claude mcp add --transport http dusk-reborn https://pkmnreborn.com/mcp
```

**VS Code** (`.vscode/mcp.json`)

```json
{
  "servers": {
    "dusk-reborn": { "type": "http", "url": "https://pkmnreborn.com/mcp" }
  }
}
```

**Other clients that take a remote server URL** (Cursor, Windsurf, Claude Desktop's custom connector, MCP Inspector):
see [docs/examples](docs/examples/README.md).

**Plain HTTP check**

```bash
curl -s https://pkmnreborn.com/mcp \
  -H 'Content-Type: application/json' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"get_pokedex_variants","arguments":{"species":"Mew"}}}'
```

## Tools

Seven tools. All are read-only and return structured JSON.

| Tool | What it answers |
|---|---|
| `get_pokedex_variants` | Every form of one species that is registered in the game: color, form type and exact in-game name |
| `check_pokedex_forms` | Give up to 25 exact in-game form names, get back whether each is registered |
| `search_pokemon` | Find colored forms on the game's Stock Market by name, with reference price and recent sales |
| `get_pokemon_price` | The Stock Market record for one colored form |
| `get_price_history` | Recorded player-to-player sales for one form, newest first, plus a daily reference price |
| `get_market_trends` | Biggest risers, fallers and most traded forms over the last 30 days |
| `get_market_summary` | Market totals and a plain explanation of how reference prices are worked out |

Input and result details for each tool: [docs/tools.md](docs/tools.md).

## Things you can ask

- "Which forms of Lugia are registered in Dusk Reborn?"
- "Does a Frost Mega Lugia exist in the game?"
- "What did Shadow Shellder recently sell for on the Dusk Reborn market?"
- "Which colored forms moved the most in the last 30 days?"

## What the data is, and is not

Short version below. The long version is in [docs/data-notes.md](docs/data-notes.md).

- **Registered forms** means forms that exist in the game's database. It does not say how many players own them.
- **Prices** are in GC coins, the game's fictional currency. They are not real money and not financial advice.
- **Reference prices** are rebuilt about once an hour from completed player sales. They are not live quotes.
- No player accounts, inventories, trades or private data are exposed. Nothing can be changed through this server.

## Limits

About 60 requests a minute and 1,000 an hour per client address. Over that the server answers `429` with a
`Retry-After` header. If the game's Stock Market is switched off, `/mcp` answers `404`.

## Also available

- Official MCP Registry entry: `com.pkmnreborn/pokemon-dusk-reborn` ([registry API](https://registry.modelcontextprotocol.io/v0/servers?search=pkmnreborn))
- Human-readable developer guide: <https://pkmnreborn.com/developers>
- REST API with the same data: [OpenAPI description](https://pkmnreborn.com/api/v1/openapi.json), notes in
  [docs/api.md](docs/api.md)
- Server Card: <https://pkmnreborn.com/mcp/server-card>
- AI Catalog: <https://pkmnreborn.com/.well-known/ai-catalog.json>
- Plain-text site map for language models: <https://pkmnreborn.com/llms.txt>
- Answers to common questions: [docs/faq.md](docs/faq.md)

## About the game

Pokemon Dusk Reborn is a free-to-play browser RPG made by fans, for fans. It is run as a not-for-profit hobby
project. You can play it at <https://pkmnreborn.com> (how to play: <https://pkmnreborn.com/how-to-play.php>) and chat
with players on [Discord](https://discord.gg/FwWCv3S).

## Feedback and problems

Tell us in the **#bugs-and-errors** channel on [Discord](https://discord.gg/FwWCv3S), or open an issue here if it is
about this documentation or about wrong data. Security reports: see [SECURITY.md](SECURITY.md).

## Rights holders and attribution

Pokemon and related names, characters and artwork are trademarks and copyrights of their respective owners, including
Nintendo, Creatures, GAME FREAK and The Pokemon Company. This project uses them as a fan project and does not claim
them. If you represent a rights holder and have a question or a request about this repository or the server, write to
<admin@pkmnreborn.com>.

## License

The documentation and examples in this repository are released under the [MIT License](LICENSE). The game itself and
the MCP server's code are not part of this repository and are not covered by that license.
