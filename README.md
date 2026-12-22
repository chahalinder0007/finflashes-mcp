# FinFlashes MCP: India economic and market data for ChatGPT and Claude

FinFlashes is a hosted [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server that gives ChatGPT, Claude,
Grok and Claude Code India's economic statistics: **CPI inflation, industrial production (IIP), GDP growth,
unemployment, the release calendar with times in IST, and FII/DII flows**. Ask in plain words; your assistant fetches
the numbers and draws the chart.

- **Server address:** `https://mcp.finflashes.com/mcp` (Streamable HTTP, OAuth sign-in)
- **Website and setup guide:** https://finflashes.com/mcp
- **ChatGPT setup:** https://finflashes.com/mcp/chatgpt
- **Plans:** https://finflashes.com/plans
- **Official MCP Registry:** `com.finflashes/finflashes`

## What makes it different

- **First prints, not just today's revised figure.** Every CPI, IIP and quarterly GDP number as it was first
  published, with its base year and release date, back to 2010.
- **Release times in India time.** Each release carries its scheduled time in IST and when FinFlashes recorded it.
- **Receipts.** India releases carry the exact sentence from the official press release, so your assistant can quote it.
- **Release calendar for India and the US**, with values added once a number is out.

## Questions to start with

Type these into your assistant once FinFlashes is connected. All of the first four work on the Free plan.

- Using FinFlashes, when is India's next CPI release, and what was the last print?
- Using FinFlashes, what's on India's and the US's data calendar for the next two weeks? Times in IST.
- Using FinFlashes, quote the official press release's exact sentence for August 2026's industrial production.
- Using FinFlashes, compare July 2026's first print for industrial production with the figure today.
- Using FinFlashes, chart India's industrial production growth every month since 2013 as bars, and mark the lockdown. *(Pro: full history)*
- Using FinFlashes, make a heatmap of India's CPI inflation by month and year. *(Pro: full history)*

## Setup

There is nothing to install: FinFlashes is a hosted server. Add the address below to your app, then sign in with a
FinFlashes account. It takes about a minute, and the Free plan needs no card.

| Setting | Value |
|---|---|
| Server address | `https://mcp.finflashes.com/mcp` |
| Transport | Streamable HTTP |
| Authentication | OAuth (sign in with your FinFlashes account) |

### Claude (claude.ai, then also the desktop and phone apps)

1. Open claude.ai/settings/connectors.
2. Click Add, then Add custom connector.
3. Name it FinFlashes, paste `https://mcp.finflashes.com/mcp` and click Continue.
4. Sign in with your FinFlashes account and allow access.

### Claude Code

1. Add FinFlashes in Claude on the web first, using the Claude steps above.
2. Claude Code signed in with the same Claude account picks it up by itself.
3. To check, type `/mcp` in Claude Code and look for FinFlashes.

### ChatGPT (chatgpt.com on a computer)

Step by step guide with pictures: https://finflashes.com/mcp/chatgpt

1. Open chatgpt.com/plugins.
2. Click Add, then Add custom MCP server.
3. Name it FinFlashes and paste `https://mcp.finflashes.com/mcp`. Leave Authentication on OAuth.
4. Tick I understand and want to continue, then click Create as a plugin.
5. Click Continue to FinFlashes, sign in and click Allow ChatGPT.
6. In a chat, type @FinFlashes before your question.

### Grok

Open grok.com/connectors, click New Connector, then Custom, and paste `https://mcp.finflashes.com/mcp`.

### Other MCP apps

Other apps can list the tools, but signing in works only in Claude, ChatGPT and Grok for now. If you'd like FinFlashes in
another app, write to support@finflashes.com.

## Tools

| Tool | What it does |
|---|---|
| `list_datasets` | The datasets your plan can use: what each holds, its columns and its date coverage. It uses no request. |
| `get_releases` | Statistics as first published, with the scheduled release time (UTC and IST), when FinFlashes recorded the number and, for India, the sentence from the official press release. |
| `get_calendar` | The release calendar for India and the US between two dates, with scheduled times in IST and the actual value once it's out. |
| `get_table` | Rows from a data table, such as India's first prints and CPI and industrial production as they stand today. Pro adds index closes, FII and DII flows, foreign investor holdings, mutual fund flows and more economic data. |
| `search_news` | Market news summaries by words, stock symbol and date. One search a day on Free; within the daily requests on Pro. |
| `show_india_macro_dashboard` | An interactive dashboard of India's CPI inflation, industrial production and GDP growth as first published, the latest US figures and the next releases. Hosts that can't show it get a text summary. |
| `get_company_links` | How a listed Indian company is linked: its sector and business group, the companies it competes with, the inputs it buys, the regions it earns revenue in and the currency pairs it does business in, each with a short reason. One company per call, for the about 250 companies with stock futures and options. From FinFlashes research on public company information. It may be incomplete. |

Pro also adds end of day prices and a chart of FII and DII flows. Pro Plus adds minute prices after the close, more
macro indicators and a global economic calendar. The full list is at https://finflashes.com/plans. All tools are
read-only. Which datasets and tools you see depends on your plan.

## Plans

The Free plan needs no card. What each plan includes and what it costs: https://finflashes.com/plans

Free includes one news search a day; Pro searches within its daily requests. Paid plans are sold to customers in India. Every payment comes with a GST invoice.

## Claude skill

The [`finflashes-india-markets`](finflashes-india-markets/) folder holds a free Claude skill that teaches Claude how to
answer Indian market questions with the FinFlashes connector. How to add it: https://finflashes.com/mcp#skill

## About this repository

This repository holds the documentation for the hosted FinFlashes MCP server. The server itself is operated by
FinFlashes and is not open source. Data comes from official and licensed sources.

FinFlashes reports what was published and when. It is information only, not investment advice.

Questions and support: support@finflashes.com

## License

The files in this repository (this README, the Claude skill and its docs) are under the [MIT License](LICENSE). The
FinFlashes server and its data are not covered by it.
