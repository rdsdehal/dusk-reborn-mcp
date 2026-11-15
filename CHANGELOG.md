# Changelog

All notable changes to the public MCP server and its documentation. Dates are when the change was live.

## 1.0.1 - 2026-11-15

- Renamed to "Dusk Reborn RPG MCP server" (registry title and documentation). The registry name
  `com.pkmnreborn/pokemon-dusk-reborn` and the endpoint are unchanged.
- README rebuilt: banner, architecture diagram, real example output and design notes.
- Docs link check now retries transient network errors.

## 1.0.0 - 2026-11-15

First tagged release and first registry listing.

- Seven read-only tools: `search_pokemon`, `get_pokemon_price`, `get_price_history`, `get_market_trends`,
  `get_market_summary`, `get_pokedex_variants`, `check_pokedex_forms`.
- Streamable HTTP endpoint at `https://pkmnreborn.com/mcp`, no authentication, no sessions.
- Fixed: the `color` argument of `search_pokemon` listed the text `VM_LINES` instead of the eight colors in the tool
  schema it advertises. Calls themselves always worked; clients that validate against the schema now see the real
  list.
- Documentation: tool reference with result fields, REST API notes, data notes, FAQ and client configuration examples.
