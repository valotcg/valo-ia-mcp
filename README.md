# Valo.IA — MCP server for trading card prices

[![mcptry](https://mcptry.com/badge/com.valotcg/valo-ia)](https://mcptry.com/servers/com.valotcg/valo-ia)
[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-com.valotcg%2Fvalo--ia-blue)](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.valotcg/valo-ia)
[![Valo.IA (ValoTCG) MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.valotcg/valo-ia/badges/score.svg)](https://glama.ai/mcp/connectors/com.valotcg/valo-ia)

**Ask your AI agent what any trading card is worth, and get a sourced, dated answer.** Valo.IA is the hosted [MCP](https://modelcontextprotocol.io) server behind [ValoTCG](https://valotcg.com): 540,000+ card references across 14 games, with the real European price (Cardmarket in EUR), the US market price, what the card actually sold for on eBay, graded sales and PSA populations, sealed products and 365 days of history. One line of config, one API key, and your agent prices a collection, a shop inventory or a single pull like a market analyst.

**Games covered:** Pokémon · One Piece Card Game · Disney Lorcana · Yu-Gi-Oh! · Magic: The Gathering · Dragon Ball Super Card Game (Masters) · Dragon Ball Super Card Game Fusion World · Union Arena · Riftbound: League of Legends TCG · Cyberpunk Trading Card Game · Naruto Mythos TCG · Flesh and Blood · Gundam Card Game · Star Wars: Unlimited. Cards in English, French, Japanese and Chinese where the game prints them; the live coverage per source is at <https://valotcg.com/developers/coverage>.

**Why agents like it**

- Every price says where it comes from, in which currency and on which day. No blended figure, no silent conversion, and `status: "missing"` instead of a guess when a source has nothing.
- Graded and raw in the same call: eBay medians for PSA 9 and PSA 10 over 30 and 90 days next to the raw price, plus PSA and CCC populations by grade, to decide whether a card is worth grading.
- Ready-made answers: `price_summary` returns a recommended price with its reliability and recent change, `top_movers` and `top_priced` rank a whole set, `compare_prices` lines up ten cards side by side.
- Built for tooling: 16 read-only, idempotent tools, credit metering in the response, errors never billed, free Sandbox key to try.
- For collectors too: with Valo.IA Connect, a ValoTCG user links their own account by OAuth and the assistant reads, and with their consent edits, their wallets, wishlists and binders (see below).

- **Endpoint:** `https://api.valotcg.com/mcp` (Streamable HTTP, stateless, JSON responses)
- **Registry name:** `com.valotcg/valo-ia`
- **Auth:** `Authorization: Bearer <Valo.Data API key>` — `initialize` and `tools/list` work without a key; tool calls need one
- **Docs:** <https://valotcg.com/developers/docs> · **Product page:** <https://valotcg.com/developers/ia>

This repository holds the public metadata of the server (`server.json`), setup instructions and examples. The server itself runs on ValoTCG's infrastructure; nothing needs to be installed or built from here.

## Quick start

1. Create a free Sandbox key at <https://valotcg.com/developers/account> (no credit card). Keys look like `vd_test_…` (Sandbox) or `vd_live_…` (paid plans).
2. Add the server to your client.

**Claude Code**

```sh
claude mcp add --transport http valotcg https://api.valotcg.com/mcp \
  --header "Authorization: Bearer $VALO_DATA_API_KEY"
```

**Cursor, VS Code, Windsurf and other JSON-configured clients**

```json
{
  "mcpServers": {
    "valotcg": {
      "type": "streamable-http",
      "url": "https://api.valotcg.com/mcp",
      "headers": {
        "Authorization": "Bearer vd_live_…"
      }
    }
  }
}
```

3. Ask your agent something like *"What is the current Cardmarket price of Charizard ex 199/165 from 151, French print?"* — it will call `identify_card` then `get_card_prices` or `price_summary`.

## Tools

All 16 tools are read-only and idempotent. Each call is metered in Valo.Data credits (the credit cost is documented per tool in `tools/list`); an error is never billed.

| Tool | What it does |
| --- | --- |
| `list_games` | The 14 games listed above, their card languages and per-source coverage. Free. |
| `list_editions` | Sets and expansions of a game, searchable by name or set code. |
| `search_cards` | Search cards by name (FR/EN), number, edition, language or rarity. |
| `get_card` | One card sheet: name, number, rarity, image, Cardmarket and US market ids. |
| `get_card_prices` | Current prices of a card per source, each dated; optional graded medians and PSA/CCC populations. |
| `get_cards_batch` | Prices for up to 100 cards or sealed products in one call. |
| `get_price_history` | Daily history of one source for a card, up to 365 days, one point per observed day. |
| `search_sealed` | Search sealed products (boosters, displays, ETBs, boxes). |
| `get_sealed_prices` | Current prices of a sealed product per source. |
| `identify_card` | Find a card from free text such as "dracaufeu 199 151 fr". |
| `price_summary` | Recommended price, reliability and recent changes of a card or sealed product. |
| `compare_prices` | Price summaries of up to 10 cards and sealed products side by side. |
| `top_movers` | Largest price rises or falls of a game or an edition over 7, 30 or 90 days. |
| `top_priced` | Most valuable cards or sealed products of a game, an edition or a language. |
| `edition_overview` | Chase cards, sealed products and price coverage of an edition. |
| `scan_card` | Recognise a card from a photo and return its Valo.Data ids (keys with the Vision scope only). |

A quote that does not exist comes back with `status: "missing"` and a null amount, never an invented figure. Every price carries its source, currency and observation date; nothing is converted between currencies.

## Valo.IA Connect: your own ValoTCG collection

The key-based server above is for developers. **Valo.IA Connect** is the same catalogue and prices for a ValoTCG user, plus their own collection, from the assistant they already use (Claude, ChatGPT or any MCP client with OAuth). No API key and no credits: the user signs in on valotcg.com and chooses what the assistant may do.

- **Endpoint:** `https://api.valotcg.com/mcp/connect` (Streamable HTTP, OAuth 2.1)
- **Claude:** ValoTCG is in the connectors directory. **Setup for other clients:** <https://valotcg.com/developers/ia#connect>
- **Access is granted per scope**, and `tools/list` only shows the tools of the scopes granted.

| Scope | Tools |
| --- | --- |
| `catalog:read` | The catalogue and price tools listed above (without `scan_card` and `get_cards_batch`), plus `resolve_items`, which matches a list of cards and sealed products (a pasted list, a CSV file read by the assistant) to catalogue ids. |
| `collection:read` | `portfolio_summary`, `list_wallets`, `wallet_cards`, `wishlist_items`, `list_binders`, `collection_completion`, `grading_profitability`. |
| `collection:write` | `collection_items`, then `create_collection` (a new wallet, wishlist or binder), `wallet_add_items`, `wallet_update_items`, `wallet_move_items`, `wallet_remove_items`, `wishlist_add_items`, `wishlist_remove_items`, `undo_batch`. |

How writes work:

- `collection:write` is never granted by default. The user grants it separately, and it is reserved for the Valo Pro and Valo Pro+ plans of the app.
- Every write tool runs as a dry run first (`dry_run` defaults to `true`) and returns a recap. The assistant shows that recap, and only calls again with `dry_run=false` once the user has confirmed.
- Each confirmed write returns a `batch_id`; `undo_batch` reverts it for 30 days.
- The limits of the app apply (number of wallets, wishlists and binders per plan).

Example: *"Here is my inventory as a CSV: create a wallet called Pokémon 151 and add everything to it."* The assistant calls `resolve_items`, then `create_collection` and `wallet_add_items`, each confirmed by the user.

## Behaviour and limits

- `initialize` and `tools/list` answer without a key, so directories and clients can inspect the server. A `tools/call` without a valid key returns a tool error (`invalid_api_key`, not billed) pointing to the key page.
- `GET` and `DELETE` on `/mcp` return `405`: the server is stateless, without SSE streams or sessions.
- Coverage differs by game; the live matrix is at <https://valotcg.com/developers/coverage>.
- The Sandbox key is for prototyping and non-commercial use; paid plans add the commercial licence. Prices are net, VAT not applicable (art. 293 B of the French tax code). Plans: <https://valotcg.com/developers/pricing>.

## Links

- Official MCP Registry: <https://registry.modelcontextprotocol.io/v0.1/servers?search=com.valotcg/valo-ia>
- Glama: <https://glama.ai/mcp/connectors/com.valotcg/valo-ia>
- mcptry: <https://mcptry.com/servers/com.valotcg/valo-ia>
- REST API (same key, same data): <https://valotcg.com/developers/api/pokemon>
- Contact: <contact@valotcg.com>

## Licence

The files in this repository are released under the MIT licence (see `LICENSE`). Use of the Valo.IA service itself is governed by the [API terms](https://valotcg.com/developers/terms).
