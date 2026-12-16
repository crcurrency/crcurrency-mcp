# CrCurrency Crypto MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-crcurrency-crcurrency-mcp-cfac5464/badge.svg)](https://www.tensorblock.co/mcp/servers/github-crcurrency-crcurrency-mcp-cfac5464)

Free, read-only MCP server with live prices, market data and conversions for thousands of cryptocurrencies. No API key, no account, no wallet access.

- Remote URL: https://crcurrency.com/mcp
- Transport: Streamable HTTP
- Auth: none
- Rate limit: 120 requests per minute per IP
- Homepage: https://crcurrency.com/crypto-mcp-server
- Privacy: https://crcurrency.com/privacy-policy
- Contact: info@crcurrency.com

## Connect

Claude Code:

```
claude mcp add --transport http crcurrency https://crcurrency.com/mcp
```

Generic client config:

```json
{
  "mcpServers": {
    "crcurrency": {
      "type": "http",
      "url": "https://crcurrency.com/mcp"
    }
  }
}
```

## Tools (all read-only)

- get_coin_price: current price of a coin
- search_coins: find coins by name or symbol
- list_top_coins: top coins by market cap
- get_market_overview: total market cap and BTC dominance
- get_market_movers: biggest gainers and losers
- convert_currency: convert between crypto and fiat
- get_price_history: daily price history
- get_coin_info: details for one coin
- list_largest_icos: largest ICOs
- search_crypto_funds: search crypto funds
- list_funding_rounds: blockchain funding rounds

## Example prompts

- What is the price of Solana right now and how did it move this week?
- Convert 0.5 BTC to ETH and to USD.
- Give me a quick crypto market overview: total cap and BTC dominance.

## Disclaimer

Data is for information only, may contain errors or delays, and is not financial advice.
