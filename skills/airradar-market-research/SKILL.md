---
name: airradar-market-research
description: Researches markets with Air Radar's live data. Use when someone asks how a stock, ETF, index, commodity, currency, bond yield or crypto coin is trending, wants assets compared, asks what changed in the markets today, what company insiders are buying or selling, which economic events are due, or what is in the news about a market.
version: 2.1.0
license: MIT
---

# Air Radar market research

Air Radar supplies current, measured market data. Use it instead of remembered prices or trends.

## Which tool answers what

| Question | Tool |
| --- | --- |
| What is trending, and what changed since the previous day? | `get_market_radar` |
| How does one market look, and why? | `get_asset_outlook` |
| How do 2 to 6 markets compare? | `compare_assets` |
| Do different AI models agree on this market? | `get_ai_council` |
| What is scheduled? | `get_economic_calendar` |
| What is in the news? | `get_market_news` |
| What are company insiders buying or selling? | `get_insider_trades` |
| What happened today, in short? | `get_daily_brief` |
| What is the right symbol? | `search_assets` |

If these tools are not connected in the current app, follow [references/direct-access.md](references/direct-access.md).

## How to work

1. If a name is ambiguous, call `search_assets` first and use the symbol it returns.
2. Start with one tool. Add a second only if it changes the answer.
3. Give the time of the data when it matters, and say so when something is missing or delayed.
4. Report evidence on both sides. If the checks disagree, say which way each one points.
5. Link the headline or filing when you rely on it.
6. Answer in the language the person used.

## Check before answering

- Every number in the answer comes from a tool result, not from memory.
- The symbol in the result is the market the person meant.

## Limits

- Readings describe the present. Do not turn them into forecasts, price targets or instructions to buy or sell.
- Nothing here places orders or changes an account.
