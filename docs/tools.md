# Tool reference

Every tool is read-only (`readOnlyHint: true`, `destructiveHint: false`). Each result carries the data in
`structuredContent` and a text copy in `content`. A bad argument returns a normal result with `isError: true` and a
short message the model can read, not an HTTP error.

Market tools accept a form name with or without the space (`ShadowShellder` or `Shadow Shellder`). The Pokedex tools
want the exact in-game name.

Colors on the Stock Market: Shadow, Haunted, Frost, Glitter, Demon, Golden, Eternal, Baby. The Pokedex tools also use
`Normal` and `Shiny` for the uncolored base forms and shiny forms. `form_type` is `base`, `mega`, `mega_x`, `mega_y` or
`unbound`. Forms written with brackets, such as `Mew(Christmas)`, `Vulpix(Alolan)` or `Shaymin(Sky)`, are exact in-game
names of their own.

The field lists below were checked against the live server on 2026-11-15, and the Pokedex tools again on 2026-12-26. Fields can be added over
time, so read the
ones you need by name and ignore the rest.

## get_pokedex_variants

Every form registered in the game for one base species.

| Argument | Type | Notes |
|---|---|---|
| `species` | string, required | Base species name such as `Mew`, `Lugia` or `Rayquaza`, up to 40 characters. A colored form name returns a not-found message. |

Result: `result` with `species`, `dex_number`, `page` (the game's Pokedex page), `count` and `variants`. Each variant has
`name` (exact in-game name), `label`, `species`, `color`, `form_type`, `irregular_name`, `artwork_url`,
`artwork_status`, `stats` and `types`. A `meta` object names the source.

## check_pokedex_forms

Does each exact form name exist?

| Argument | Type | Notes |
|---|---|---|
| `names` | array of strings, required | 1 to 25 exact in-game names of up to 40 characters, for example `["FrostMegaLugia", "GlitterMegaRegice"]` |

Result: `result.count` and `result.results`. Each entry has `requested`, `status`, `name`, `artwork_status`,
`artwork_url`, `stats` and `types`. `status` is `registered`, `registered_artwork_missing` or
`not_registered`. For a name that is not
registered, `name`, `artwork_status` and `artwork_url` are `null`.

## Stats and types

Both Pokedex tools return them for each registered form.

- `types`: a list of one or two type names, for example `["Fire", "Dragon"]`.
- `stats`: `hp`, `attack`, `defense`, `speed`, `special_attack` and `special_defense`. It is `null` when the game has no
  stats for a record, and so are the two special stats for the few records without them.

In the game, special moves use the two special stats blended with attack and defense. Team simulations (Draft and
Factions) do not use them yet.

## search_pokemon

Find colored forms on the Stock Market by part of a name.

| Argument | Type | Notes |
|---|---|---|
| `query` | string, required | Part of a name, 1 to 40 characters |
| `color` | string | One of the eight Stock Market colors above |
| `limit` | integer | 1 to 25, default 10 |

Result: `total_matches` and `results`. Each result has `name`, `display_name`, `color`, `dex`, `generation`, `types`,
`url` (the form's Stock Market page), `reference_price`, `change_30d_pct`, `recorded_sales`, `sales_last_30d`,
`copies_in_game` and `color_bonus`.

## get_pokemon_price

| Argument | Type | Notes |
|---|---|---|
| `name` | string, required | A colored form such as `ShadowShellder`, up to 60 characters |

Result: `pokemon` with the same fields as a search result plus `price_status`, `first_recorded_sale`,
`latest_recorded_sale`, `promo`, `in_game_since_no_later_than` and `image` (a share-card URL on the game's site).
`reference_price` is `{amount, currency: "GC", basis: "level_5_copy"}`. A form with no counted sale has no reference
price. `meta.currency` repeats that GC coins are fictional.

## get_price_history

| Argument | Type | Notes |
|---|---|---|
| `name` | string, required | A colored form, up to 60 characters |
| `limit` | integer | 1 to 200, default 50: how many of the newest sales |

Result: `history` with `name`, `display_name`, `url`, `sales_total`, `sales` and `reference_price_series`. Each sale has
`date`, `date_kind`, `venue` (for example `auction_house` or `marketplace`), `level` and `coins`. Sales carry no player
names. `reference_price_series` is a list of `{date, reference_price}` and is always complete.

## get_market_trends

No arguments. Result: `trends` with the `period` (last 30 days) and lists of the biggest risers, fallers and most traded
forms. Each entry has the form name, `url`, `reference_price`, `reference_price_30d_ago`, `change_30d_pct`,
`sales_last_30d`, `coins_traded_last_30d` and `recorded_sales`.

## get_market_summary

No arguments. Result: `summary` (forms listed, forms with a reference price, the colors, the last 30 days in totals,
when the data was last rebuilt and the date of the latest sale) and `methodology`, which explains in plain words how
reference prices are calculated, what is excluded and how thin data is handled.

## Errors and limits

- Tool errors: `isError: true` with a message such as `color must be one of Shadow, Haunted, ...; limit must be 1 to 25.`
- HTTP `429` with `Retry-After`: the per-client limit was hit (about 60 a minute, 1,000 an hour).
- HTTP `404`: the Stock Market is switched off in the game, so the endpoint is hidden.
- `GET` and `DELETE` on `/mcp` answer `405`: there is no event stream and there are no sessions to close.
