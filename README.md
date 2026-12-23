# Air Radar

[简体中文](README.zh-CN.md)

Current market research for your AI assistant: stocks, ETFs, indices, currencies, commodities, bond yields and crypto. Every reading comes with the evidence behind it and the time it was measured.

- **Server:** `https://airradar.pro/api/developer/mcp` (Streamable HTTP)
- **Sign-in:** none
- **Access:** read-only. It cannot place trades, move money or change an account.

## Things to ask

- Which stocks and commodities changed trend since yesterday?
- How does Nvidia look right now, and what is that based on?
- Compare Apple, Microsoft and gold on trend and volatility.
- Have any executives bought shares in their own company this week?
- What high-importance economic events are coming in the next 7 days?

## Tools

| Tool | What it returns |
| --- | --- |
| `get_market_radar` | Which markets are trending up, sideways or down, and what changed |
| `get_asset_outlook` | One market's reading and the checks behind it |
| `compare_assets` | 2 to 6 markets side by side |
| `get_ai_council` | What several AI models said about the same facts, and where they disagree |
| `get_insider_trades` | What US company insiders bought and sold, from public SEC filings |
| `get_economic_calendar` | Upcoming economic events |
| `get_market_news` | Recent headlines with source and link |
| `get_daily_brief` | A short brief of today's markets |
| `search_assets` | The right symbol for a name |

## Install

**Claude Code**

```
claude mcp add --transport http airradar https://airradar.pro/api/developer/mcp
```

Or install the plugin with its skill: `/plugin marketplace add liamcheah/airradar-plugin`, then `/plugin install airradar-market-intelligence@airradar`.

**Codex**

```
codex mcp add airradar --url https://airradar.pro/api/developer/mcp
```

**Gemini CLI**

```
gemini extensions install https://github.com/liamcheah/airradar-plugin
```

**Qwen Code**

```
qwen extensions install liamcheah/airradar-plugin:airradar-market-intelligence
```

**Only the skill, for any agent that supports skills**

```
npx skills add liamcheah/airradar-plugin
```

**Any other app:** add the server address above, or follow the steps at https://airradar.pro/mcp.

## What it is not

Readings describe the present. They are not forecasts, trade signals or financial advice.

## Privacy

The plugin runs no code on your computer. Your assistant sends Air Radar only the tool inputs, such as a symbol or a search phrase. Full policy: https://airradar.pro/privacy

## Support

support@airradar.pro or https://airradar.pro/contact

The files in this repository are under the MIT licence. The Air Radar service and its data are covered by the [terms of service](https://airradar.pro/terms).
