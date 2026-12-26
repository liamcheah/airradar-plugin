---
name: airradar-market-research
description: Researches companies and the US economy with Air Radar, using official public data. Use when someone asks for an analysis of a stock or company, how a US-listed company is doing (revenue, profit, margins, debt), wants companies compared, asks what a company filed with the SEC, what insiders bought or sold, or asks about Treasury yields, exchange rates, futures positioning, inflation, jobs, interest rates or upcoming US economic releases. Also use when someone wants to keep a stock watchlist, asks what changed on it, wants a daily check or email alerts about companies, wants to record or review why they made an investment decision, or wants to save research for later. Also use to search the US market for companies that fit a set of conditions, to find warning signs or insider buying across all companies, to see what a large investor such as Berkshire Hathaway holds, to find new risks in an annual report, or to check a whole portfolio at once.
version: 3.4.0
license: MIT
---

# Air Radar market research

Air Radar supplies dated figures from official publishers. Use it instead of remembered numbers.

## Which tool answers what

| Question | Tool |
| --- | --- |
| What is the ticker of this company? | `search_companies` |
| How is this company doing? What does Air Radar say about it? | `get_company_report` |
| Is the company growing, profitable, in debt? | `get_company_financials` |
| How do 2 to 5 companies compare? | `compare_companies` |
| What did the company report to the SEC, and what does it mean? | `get_company_filings` |
| What are company insiders buying or selling? | `get_insider_trades` |
| Where are US interest rates, and is the curve inverted? | `get_treasury_yields` |
| How has a currency moved? | `get_exchange_rates` |
| How are large speculators positioned? | `get_futures_positioning` |
| Which US releases are coming up? | `get_economic_calendar` |
| Where do US inflation, jobs and interest rates stand? | `get_economic_indicators` |

These need the person's free Air Radar account. The app asks them to sign in when one is used:

| Request | Tool |
| --- | --- |
| Show, add to or shorten my watchlist | `get_watchlist`, `add_to_watchlist`, `remove_from_watchlist` |
| What did I miss? Anything new on my stocks? | `check_watchlist_changes` |
| My morning check, or a scheduled task | `get_daily_check` |
| Email me when something happens at these companies | `set_company_alerts`, `get_company_alerts`, `remove_company_alerts` |
| Write down what I decided and why | `save_decision` |
| Was my thinking right? What happened since? | `review_decisions`, `delete_decision` |
| Keep this research, or find it again | `save_research`, `get_saved_research`, `delete_research` |
| Check everything I own | `review_portfolio` |
| Find companies that fit these conditions | `search_market` |
| Which companies reported warning signs, deals or a new boss? | `get_market_events` |
| What does this large investor hold, buy and sell? | `get_investor_holdings` |
| Which risks are new in the annual report? | `get_risk_changes` |
| Keep looking and email me when something new fits | `set_market_watch`, `get_market_watches`, `remove_market_watch` |
| Which plan do I have, and what does it hold? | `get_account_status` |

If these tools are not connected in the current app, follow [references/direct-access.md](references/direct-access.md).

## How to work

1. If the user gives a name instead of a ticker, call `search_companies` first.
2. For an open question about a company, start with `get_company_report`. Give its overall reading, the checks behind it, what changed and what to watch. Mention any check marked weak or caution. Add a second tool only if it changes the answer.
3. Give the date of every figure: the period end for company results, the report date for positioning.
4. A missing figure means the company or publisher did not report it separately. Say so. Do not estimate it.
5. When comparing companies, point out different period ends and currencies.
6. Name the official source, and link the filing when you rely on it.
7. Answer in the language the person used.

## The daily check

- Call `get_daily_check` once. When `anythingNew` is false, answer in one sentence and stop.
- Otherwise keep it under 150 words: what is new at each company and why it matters, any decision due for review, then the economic releases of the next two days. Link the filing for each fact.
- For a list or a screenshot of holdings, show the tickers you read from it and wait for a yes before adding them to the watchlist. Never ask for account numbers or passwords.

## Whole-market questions

- `search_market` answers "which companies": growth, profit, size, cash against debt, insiders buying. Say which conditions were used, and that takeovers and one-off items can distort growth.
- For a long list, show the ten most relevant in a table and offer the rest. Follow up with `get_company_report` for one or two names, not for all.
- Holdings of large investors are up to four and a half months old when the next report comes. Give the date of the report.
- A search result or an event is a reason to read the filing. It is not a verdict on the company.
- When a result says a plan limit was reached, state the limit once as a fact and go on with what was returned.

## Check before answering

- Every number in the answer comes from a tool result, not from memory.
- The company in the result is the one the person meant.
- Any `warning` in the result is passed on.
- The company report describes reported results. It is not a view on the share price.

## Limits

- There are no live prices, trends, forecasts or news here. If someone needs them, say that these tools do not cover it.
- Do not turn figures into price targets or instructions to buy or sell.
- Nothing here places orders or moves money.
- Change the watchlist, alerts, market watches, journal or saved research only when the person asks for it. Save a decision in their own words, and confirm before deleting anything.
- After setting an alert or a market watch, say when the emails come. The result states it.
