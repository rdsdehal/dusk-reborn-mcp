# What the data is, and is not

This server describes a fan-made browser game. Read these notes before you build something on top of it.

## Currency

Every price is in **GC coins**, the game's fictional currency. GC coins are not money, cannot be bought or sold through
this server and say nothing about real-world value. Please do not present them as financial data or advice.

## Registered forms

The Pokedex tools answer "does this form exist in the game's database?". They do not say how many players own it, how
rare it is or whether it can be obtained right now. `artwork_status` says whether the game has an image file for the
form.

## Reference prices

- A reference price is a weighted middle of the latest recorded sales of one colored form, normalized to a level 5 copy.
- It is rebuilt about once an hour. It is not a live quote, an asking price or a promise.
- Sources are completed player trades, 50/50 trades, Auction House sales and Marketplace sales recorded by the game.
  Listings that never sold are not used.
- Very small sales (gifts), sales between related accounts and repeated sales between the same two players count less or
  not at all. The `get_market_summary` tool returns the game's own plain-language explanation under `methodology`.
- A form with no counted sale has no reference price. A form with only a few sales leans partly on an estimate from its
  promo cost, color, evolution stage and stats until more sales arrive.

## What is not exposed

No player names, accounts, inventories, private trades or contact details. Sales in the history carry a date, venue,
level and coin amount only. `copies_in_game` is a single count, not a list of owners. Nothing can be changed through
this server.

## Images

Results include links (`artwork_url`, `image`) to images hosted on the game's own site. This repository contains none of
them. Pokemon artwork belongs to its respective owners; see the rights-holder section in the [README](../README.md).

## Freshness and stability

The game is live and changes. New forms appear, prices move and fields may be added. Treat unknown fields as optional.
Breaking changes to tool names or arguments will be listed in the [changelog](../CHANGELOG.md).
