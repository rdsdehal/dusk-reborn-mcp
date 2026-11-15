# FAQ

**Is this an official Pokemon product?** No. It is an unofficial fan project and is not affiliated with Nintendo, The
Pokemon Company, Creatures, GAME FREAK or Niantic.

**Do I need an API key or an account?** No. The endpoint is public and read-only.

**Can it change anything in the game?** No. There are no write tools. Nothing about players, inventories or trades is
exposed.

**Is the code open source?** The documentation and examples here are MIT licensed. The game and the server code are not
part of this repository.

**Are the prices real money?** No. They are in GC coins, the game's fictional currency.

**Why did I get a 404?** The game can switch its Stock Market off. While it is off, `/mcp` answers `404`. Try again
later.

**Why did I get a 429?** You went over the limit of about 60 requests a minute or 1,000 an hour. Wait for the number of
seconds in the `Retry-After` header.

**Why is a form missing a price?** It has no counted sale yet. Registered forms and priced forms are different lists.

**Which protocol versions work?** The server answers the stateless 2026-07-28 revision and the 2025-03-26, 2025-06-18
and 2025-11-25 revisions. It issues no session ids. Details: the [Server Card](https://pkmnreborn.com/mcp/server-card).

**How do I report a wrong value?** Open a "Wrong data" issue here, or use #bugs-and-errors on
[Discord](https://discord.gg/FwWCv3S).

**Who do I contact as a rights holder?** <admin@pkmnreborn.com>.
