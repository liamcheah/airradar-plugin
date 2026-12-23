---
name: airradar-market-research
description: Researches companies and the US economy with Air Radar, using official public data. Use when someone asks how a US-listed company is doing (revenue, profit, margins, debt), wants companies compared, asks what a company filed with the SEC, what insiders bought or sold, or asks about Treasury yields, exchange rates, futures positioning, inflation, jobs, interest rates or upcoming US economic releases.
version: 3.0.1
license: MIT
---

# Air Radar market research

Air Radar supplies dated figures from official publishers. Use it instead of remembered numbers.

## Which tool answers what

| Question | Tool |
| --- | --- |
| What is the ticker of this company? | `search_companies` |
| Is the company growing, profitable, in debt? | `get_company_financials` |
| How do 2 to 5 companies compare? | `compare_companies` |
| What did the company report to the SEC, and what does it mean? | `get_company_filings` |
| What are company insiders buying or selling? | `get_insider_trades` |
| Where are US interest rates, and is the curve inverted? | `get_treasury_yields` |
| How has a currency moved? | `get_exchange_rates` |
| How are large speculators positioned? | `get_futures_positioning` |
| Which US releases are coming up? | `get_economic_calendar` |
| Where do US inflation, jobs and interest rates stand? | `get_economic_indicators` |

If these tools are not connected in the current app, follow [references/direct-access.md](references/direct-access.md).

## How to work

1. If the user gives a name instead of a ticker, call `search_companies` first.
2. Start with one tool. Add a second only if it changes the answer.
3. Give the date of every figure: the period end for company results, the report date for positioning.
4. A missing figure means the company or publisher did not report it separately. Say so. Do not estimate it.
5. When comparing companies, point out different period ends and currencies.
6. Name the official source, and link the filing when you rely on it.
7. Answer in the language the person used.

## Check before answering

- Every number in the answer comes from a tool result, not from memory.
- The company in the result is the one the person meant.
- Any `warning` in the result is passed on.

## Limits

- There are no live prices, trends, forecasts or news here. If someone needs them, say that these tools do not cover it.
- Do not turn figures into price targets or instructions to buy or sell.
- Nothing here places orders or changes an account.
