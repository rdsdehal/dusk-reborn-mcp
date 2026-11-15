# Tool reference

Every tool is read-only (`readOnlyHint: true`, `destructiveHint: false`). A bad argument returns a normal result with
`isError: true` and a short message the model can read, not an HTTP error. Names work with or without the space
(`ShadowShellder` or `Shadow Shellder`) on the market tools; the Pokedex tools want the exact in-game name.

Colors used by the game: Shadow, Haunted, Frost, Glitter, Demon, Golden, Eternal, Baby.

## get_pokedex_variants

Every form registered in the game for one base species.

| Argument | Type | Notes |
|---|---|---|
| `species` | string, required | Base species name such as `Mew`, `Lugia` or `Rayquaza`. A colored form name returns a not-found message. |

Result: `species`, `dex_number`, `count`, and `variants`, a list of `{name, label, color, form_type, ...}`.

## check_pokedex_forms

Does each exact form name exist?

| Argument | Type | Notes |
|---|---|---|
| `names` | array of strings, required | 1 to 25 exact in-game names, for example `["FrostMegaLugia", "GlitterMegaRegice"]` |

Each result has `status`: `registered`, `registered_artwork_missing` or `not_registered`.

## search_pokemon

| Argument | Type | Notes |
|---|---|---|
| `query` | string, required | Part of a name, 1 to 40 characters |
| `color` | string | One of the colors above |
| `limit` | integer | 1 to 25, default 10 |

## get_pokemon_price

| Argument | Type | Notes |
|---|---|---|
| `name` | string, required | A colored form such as `ShadowShellder` |

Result: reference price of a level 5 copy in GC coins, 30 day change, recorded sales, copies in the game, color battle
bonus. A form with no counted sale has no reference price.

## get_price_history

| Argument | Type | Notes |
|---|---|---|
| `name` | string, required | A colored form |
| `limit` | integer | 1 to 200, default 50: how many of the newest sales |

## get_market_trends

No arguments. The last 30 days: biggest risers and fallers by reference price, and the most traded forms.

## get_market_summary

No arguments. Totals, when the data was last rebuilt, and how reference prices are calculated.
