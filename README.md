# TickPulse24 MCP Server
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-benkelaya-tickpulse24-mcp-44710f4d/badge.svg)](https://www.tensorblock.co/mcp/servers/github-benkelaya-tickpulse24-mcp-44710f4d)
[![TickPulse24 on Glama](https://glama.ai/mcp/connectors/com.tickpulse24.mcp/tick-pulse24/badges/score.svg)](https://glama.ai/mcp/connectors/com.tickpulse24.mcp/tick-pulse24)
[![M8ven Score](https://m8ven.ai/badge/mcp/benkelaya-tickpulse24-mcp-qnhh6u?v=0f3c90a27d88454a364dabc571475d0f)](https://m8ven.ai/mcp/benkelaya-tickpulse24-mcp-qnhh6u?s=readme)


Official remote **Model Context Protocol (MCP)** server for **[TickPulse24](https://tickpulse24.com)** — real-time **24/7 tokenized US stocks & Pre-IPO markets** across 26 CEX/DEX venues plus live **SEC EDGAR filings** (Form 4 insider trades, Form 8-K material events, Form 13F superinvestor holdings, and Form S-1/F-1 IPO pipelines).

- **Remote MCP Endpoint (Streamable HTTP)**: `https://mcp.tickpulse24.com/mcp`
- **Claude Connectors Directory**: https://claude.ai/directory/connectors/tickpulse24
- **Documentation**: https://tickpulse24.com/docs#mcp
- **Methodology & Data Sources**: https://tickpulse24.com/about
- **Privacy Policy**: https://tickpulse24.com/privacy#mcp
- **Live Web Comparator**: https://tickpulse24.com

---

## Key Capabilities

- **20 public read-only tools (zero authentication required)**:
  - Live 24/7 tokenized stock, ETF, Pre-IPO, and crypto prices across 26 active venues (Hyperliquid HIP-3, xStocks Solana, Ondo Global Markets, Binance bStocks, PreStocks, OKX, Bybit, Bitget, Gate.io, MEXC, KuCoin, Backpack, etc.).
  - Multi-venue execution cost & fee calculator ranking venues by taker fee, half-spread, and ±2% order-book slippage at `$100`, `$1,000`, and `$10,000`.
  - Weekend Radar: live premium/discount vs. the last completed official 16:00 ET Wall Street close.
  - SEC EDGAR intelligence: Form 4 executive insider trades, buying clusters, non-10b5-1 streaks, sector heatmaps, Form 8-K corporate events, Form 13F superinvestor portfolios, and S-1/F-1 IPO pipelines.
- **7 optional authenticated tools (OAuth 2.1 lazy sign-in with PKCE S256)**:
  - Manage personal price, arbitrage spread, weekend-move, and SEC filing alert rules, inspect account quotas, and export paginated market/insider datasets.
- **Protocol**: Streamable HTTP (`2025-11-25`, backwards-compatible with `2025-06-18` and `2025-03-26`), `outputSchema` + `structuredContent`, 3 prompts, 2 resources.

---

## Quick Setup

### Claude (Web / Desktop)
Install directly from the official Claude Directory:
https://claude.ai/directory/connectors/tickpulse24

Or add as a Custom Connector using:
```text
https://mcp.tickpulse24.com/mcp
```

### Cursor / Windsurf / VS Code / Generic MCP Client
```json
{
  "mcpServers": {
    "tickpulse24": {
      "url": "https://mcp.tickpulse24.com/mcp"
    }
  }
}
```

### Claude Code CLI
```bash
claude mcp add --transport http tickpulse24 https://mcp.tickpulse24.com/mcp
```

---

## Example Prompts

- *"What is the cheapest venue to buy $1,000 of tokenized NVDA right now, including taker fees, spread, and slippage?"*
- *"Show me the top 10 weekend stock movers compared to the last official Wall Street close."*
- *"Find SEC Form 4 insider cluster buys from the last 30 days and show Berkshire Hathaway's latest 13F holdings."*
- *"Compare Hyperliquid vs xStocks (Solana) spreads and ±2% depth across overlapping US equities."*

---

## Available Tools (27)

### Public Market & SEC Tools (No Sign-In Required)
| Tool | Description |
| :--- | :--- |
| `get_live_price` | Live 24/7 price, spread, depth, and weekend gap vs. US close across active venues |
| `get_asset` | Full asset profile, multi-venue quotes, Form 4, 8-K, and 13F holdings |
| `search_assets` | Search 10,500+ US equities, ETFs, Pre-IPO tokens, and crypto |
| `list_venues` | Active 24/7 venues with fees, backing model, and live health status |
| `compare_venues` | Rank all venues for a ticker by all-in execution cost |
| `compare_two_venues` | Head-to-head spread & depth matrix between two venues |
| `calculate_fees` | All-in cost & slippage calculator for any USD order size |
| `get_weekend_movers` | Weekend Radar ranked by deviation vs. official 16:00 ET US close |
| `get_price_history` | Historical 1m / 1h / 1d OHLCV candles |
| `get_tokenized_rankings` | Tokenized stock market cap, volume, and issuer share rankings |
| `list_ipos` | Pre-IPO tokens (PreStocks / BNB Chain) + SEC S-1 / F-1 pipeline |
| `list_insider_trades` | Live SEC Form 4 open-market insider buys and sells |
| `get_insider_clusters` | Multi-executive conviction buying clusters |
| `get_insider_streaks` | Discretionary (non-10b5-1) executive buying streaks |
| `get_insider_heatmap` | Sector-level insider buying/selling momentum |
| `list_sec_filings` | Real-time SEC Form 8-K material corporate disclosures |
| `list_superinvestors` | Tracked institutional 13F superinvestor funds |
| `get_superinvestor_holdings` | Latest quarterly 13F portfolio for a superinvestor CIK |
| `get_market_overview` | Platform-wide 24/7 market & venue coverage statistics |
| `get_system_status` | Live feed freshness & venue health status |

### Authenticated Account & Alert Tools (OAuth 2.1 Lazy Auth)
`get_my_account`, `list_my_alerts`, `create_alert`, `delete_alert`, `send_test_alert`, `export_insider_trades`, `export_market_data`.

---

## Disclaimer

Informational market data and SEC EDGAR filings only. TickPulse24 does not execute trades, custody assets, or provide investment advice.

Contact: `contact@tickpulse24.com` · Website: https://tickpulse24.com
