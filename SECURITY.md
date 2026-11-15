# Security

## What this is

The Dusk Reborn RPG MCP server and REST API are public and read-only. They need no account and no key, and they expose no
player accounts, inventories, trades or private data. Nothing can be changed through them.

## Reporting a problem

If you think you found a security problem with the public MCP endpoint or the API (for example a way to read data that
should not be public, to change anything, or to overload the service), please do not post details in a public issue.

- Email <admin@pkmnreborn.com> with what you found and how to reproduce it, or
- ask for a private contact in the **#bugs-and-errors** channel on [Discord](https://discord.gg/FwWCv3S) without
  posting the details there.

This is a hobby project run by volunteers, so there is no bounty and no guaranteed response time, but reports are read
and taken seriously.

## Scope

In scope: `https://pkmnreborn.com/mcp`, `https://pkmnreborn.com/api/v1/...` and the documentation in this repository.

Out of scope: load or denial-of-service testing, social engineering, and the player-facing game itself. For problems in
the game, use #bugs-and-errors on Discord.

## Rate limits

About 60 requests a minute and 1,000 an hour per client address. Please stay inside them when testing.
