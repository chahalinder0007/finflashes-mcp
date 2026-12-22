---
name: finflashes-india-markets
description: Answer Indian market and economy questions with the FinFlashes connector. Official statistics, release times and the calendar, one news search a day on Free, and more news and flows on Pro. Use for "Using FinFlashes" questions.
---

# Indian markets with FinFlashes

FinFlashes is a remote MCP server for Indian market and economic data, collected from official and licensed sources. Official releases come with their scheduled release time and the time FinFlashes recorded them. FinFlashes reports what was published and when. It gives no tips, advice or forecasts, and neither should your answer.

## Connect

- Server address: `https://mcp.finflashes.com/mcp` (streamable HTTP; the user signs in with a FinFlashes account).
- It works in Claude, ChatGPT, Grok and Claude Code. Setup steps: https://finflashes.com/mcp
- If the FinFlashes tools are not available in this conversation, tell the user to connect it with those steps. Don't guess news or numbers.
- If the user can't find the option to add a custom connector, their plan or workspace may not allow custom ones yet. Claude's Free plan allows one custom connector.

## What each plan covers

- **Free:** India's official statistics (consumer inflation, industrial production, GDP and jobs) as first published, and inflation and industrial production as they stand today; release calendars for India and the US; US labour statistics and US interest rate decisions. One market news search a day. The last 6 months of data, and 5 requests a day.
- **Pro:** adds market news summaries by stock, words and date, FII and DII flows, foreign investor flows and holdings, mutual fund flows, who owns the listed market, end of day stock and index prices, more economic data, and the full history. **Free has one news search a day; Pro searches within its daily requests.**
- **Pro Plus:** adds minute prices after the market closes, more macro indicators and a global economic calendar.
- None of the data is live, and there are no live prices. Data may be delayed, revised or incomplete.
- What each plan includes and costs: https://finflashes.com/plans

## Tools

- `list_datasets` (optional `kind`: releases, calendar, prices, table, bars or news). Lists only the datasets this account can use: each one's id, title, number of rows, first and last dates, and a table's columns. It uses no request. Call it first when you're not sure which dataset holds the answer.
- `get_releases` (`series`, such as CPI or part of a name; `since`, the earliest period as YYYY-MM-DD; `dataset`; `limit`, up to 500). Official statistics as first published: the period, the value, the scheduled release time (`release_at` in UTC and `release_at_ist`), when FinFlashes recorded the number, and the delay. India rows carry `quote`, the sentence from the official press release that printed the number, once FinFlashes holds it.
- `get_calendar` (`from` and `to` as YYYY-MM-DD; `importance`: high, medium or low; `dataset`; `limit`). Scheduled releases with `release_at_ist`, and the actual value once it's out. Without dates it covers the last 7 days to 30 days ahead.
- `get_table` (`dataset`, required; `from` and `to` as YYYY-MM-DD, YYYY-MM or YYYY; `where` for exact column matches; `limit`, up to 2000; `offset`). Rows newest first, with `has_more` and `next_offset` for paging. On Free the tables are India's first prints (`in_macro_first_prints`), CPI inflation as it stands today (`in_cpi`) and industrial production as it stands today (`in_iip`). Pro adds flows, holdings, mutual funds, index closes and more. Use the ids `list_datasets` shows.
- `search_news` (`query`, up to 8 plain words that must all appear, no operators; `symbol`, such as HDFCBANK; `from` and `to`; `limit`, up to 50). One a day on Free. Newest first without words, best match first with them. It returns FinFlashes' own summaries, not the original articles.
- `show_india_macro_dashboard` (no arguments). An interactive dashboard of India's CPI inflation, industrial production and GDP growth as first published, the latest US figures and the next releases. Hosts that can't show it get a text summary. It uses one request.
- On Pro: `get_daily_prices` (`symbols`, up to 20; `series`; `from`; `to`) for end of day prices, unadjusted, with an adjusted close for equities; and `show_fii_dii_flows` (no arguments), an interactive chart of FII and DII buying in the cash market over the last 12 months, from provisional same day figures.
- On Pro Plus: `get_minute_bars` for 1 minute prices, available after the market closes.

## How to answer

1. Plan the calls before you make them. Each call except `list_datasets` uses one request from a small daily allowance, so ask for a whole date range in one call, not one call per month or year. One question usually needs 1 to 4 requests.
2. Release dates and times: `get_calendar`. Show times in IST from `release_at_ist`; don't convert `release_at` yourself.
3. A number as first published, its release time, or the official sentence that printed it: `get_releases`. Quote `quote` word for word. If a row has no quote yet, say so (quotes are usually added the same evening). Never write one yourself.
4. A first print against today's figure: take the first print from `get_releases` or the first prints table, and today's value from the CPI or industrial production table. Say which is which and the period each is for.
5. News on a stock or a topic (one a day on Free): `search_news` with the stock symbol, a few words and the dates. Stock tags are automatic, so check that each story is really about the stock before you use it. Give each story's date and say these are FinFlashes summaries.
6. Flows, holdings and other tables (Pro): `get_table`, filtered by date and column so you fetch only what you need.
7. Always give the period a number is for, and say whether it's a first print or a later revised figure.
8. Report what was published. Don't give buy, sell or hold views, price targets or return forecasts.

## When FinFlashes says no

- Each answer ends with how many requests are left today. When they're used up, or the plan doesn't cover the dates asked for, FinFlashes says so in a sentence meant for the user. Pass it on as given and don't retry.
- After the day's one search on Free, `search_news` says so and uses no request. Tell the user so, and don't call it again in this conversation.
- If you then answer from web search or other sources, name them and say those figures are not from FinFlashes.
- If the user asks what a plan includes or costs, point them to https://finflashes.com/plans

## Example questions

On the Free plan:

- "Using FinFlashes, when is India's next CPI release, and what was the last print?"
- "Using FinFlashes, what's on India's and the US's data calendar for the next two weeks? Times in IST."
- "Using FinFlashes, quote the official sentence for the latest industrial production release, and say when it came out."
- "Using FinFlashes, compare the first prints of India's industrial production growth over the last six months with the figures today."
- "Using FinFlashes, show the India macro dashboard."
- "Using FinFlashes, summarise November 2026's news on Reliance in five points."

On the Pro plan:

- "Using FinFlashes, how much did FIIs and DIIs buy or sell in the cash market this week?"
