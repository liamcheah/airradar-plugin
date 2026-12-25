# Air Radar
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-liamcheah-airradar-plugin-18c05fa2/badge.svg)](https://www.tensorblock.co/mcp/servers/github-liamcheah-airradar-plugin-18c05fa2)


[简体中文](README.zh-CN.md)

Company and economic research for your AI assistant, taken from official public data and explained in plain English. Every answer carries its date and names its source.

- **Server:** `https://airradar.pro/api/developer/mcp/public` (Streamable HTTP)
- **Sign-in:** none for research. A free Air Radar account adds a watchlist and a decision journal; your app asks you to sign in the first time you use one.
- **Access:** the research tools only read. With your permission, the account tools can change your watchlist and your saved decisions. Nothing can place trades or move money.

## Things to ask

- What does Air Radar say about Apple today, and why?
- Is Nvidia still growing? Show its latest results.
- Compare Apple, Microsoft and Costco on growth, margins and debt.
- What important events has Tesla reported to the SEC recently?
- Have any executives bought shares in their own company this week?
- Which big US economic releases are due in the next two weeks, and where does inflation stand now?

With a free account:

- Add Apple, Costco and Nvidia to my Air Radar watchlist.
- What did I miss on my watchlist since I last checked?
- Save my decision: I am watching Costco because its sales keep growing. I would change my mind if growth falls below 3%.
- Review my saved decisions. What has each company reported since?

## Tools

| Tool | What it returns | Official source |
| --- | --- | --- |
| `search_companies` | The ticker for a company name | SEC |
| `get_company_report` | One reading of a company, strong, mixed or weak, with the evidence, what changed and what to watch | SEC |
| `get_company_financials` | Revenue, profit, margins, growth, cash and debt | SEC |
| `compare_companies` | 2 to 5 companies side by side | SEC |
| `get_company_filings` | Recent filings and what each one means | SEC |
| `get_insider_trades` | What company insiders bought and sold | SEC |
| `get_treasury_yields` | The yield curve and how it changed | US Treasury |
| `get_exchange_rates` | Daily reference rates for about 30 currencies | European Central Bank |
| `get_futures_positioning` | How large speculators are positioned in 24 markets | CFTC |
| `get_economic_calendar` | Upcoming US releases and Federal Reserve decisions | BLS, BEA, Census Bureau, Federal Reserve |
| `get_economic_indicators` | US inflation, jobs, wages and interest rates | BLS, Federal Reserve |

With a free account:

| Tool | What it does |
| --- | --- |
| `get_watchlist` | Lists the companies you follow |
| `add_to_watchlist` | Adds companies |
| `remove_from_watchlist` | Takes companies off the list |
| `check_watchlist_changes` | New reports, important events and insider trades since your last check |
| `save_decision` | Keeps what you decided about a company and why |
| `review_decisions` | Shows each decision next to what the company has reported since |
| `delete_decision` | Deletes a saved decision |
| `get_account_status` | Your plan and how many places you have used |

Air Radar is independent. None of these institutions endorses it.

## Install

**Claude Code**

```
claude mcp add --transport http airradar https://airradar.pro/api/developer/mcp/public
```

Or install the plugin with its skill: `/plugin marketplace add liamcheah/airradar-plugin`, then `/plugin install airradar-market-intelligence@airradar`.

**Codex**

```
codex mcp add airradar --url https://airradar.pro/api/developer/mcp/public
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

**Any other app:** add the server address above. More about the tools: https://airradar.pro/mcp/public-data

## Limits

Company data covers firms that report to the US SEC. Some foreign companies publish only yearly figures. There are no live prices, forecasts, trade signals or financial advice. The company report follows fixed rules and describes reported results, not the share price.

## Privacy

The plugin runs no code on your computer. Your assistant sends Air Radar only the tool inputs, such as a ticker. If you sign in, Air Radar keeps the watchlist and decisions you save. You can disconnect an app or delete a decision at https://airradar.pro/connected-apps. Full policy: https://airradar.pro/privacy

## Support

support@airradar.pro or https://airradar.pro/contact

The files in this repository are under the MIT licence. The Air Radar service is covered by the [terms of service](https://airradar.pro/terms).
