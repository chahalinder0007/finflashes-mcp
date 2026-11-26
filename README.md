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

## Connect

It takes about a minute. The Free plan needs no card.

**Claude** (claude.ai, then also the desktop and phone apps)
1. Open claude.ai/settings/connectors.
2. Click Add, then Add custom connector.
3. Name it FinFlashes, paste `https://mcp.finflashes.com/mcp` and click Continue.
4. Sign in with your FinFlashes account and allow access.

**ChatGPT** (chatgpt.com on a computer)
1. Open chatgpt.com/plugins.
2. Click Add, then Add custom MCP server.
3. Name it FinFlashes and paste `https://mcp.finflashes.com/mcp`. Leave Authentication on OAuth.
4. Tick I understand and want to continue, then click Create as a plugin.
5. Click Continue to FinFlashes, sign in and click Allow ChatGPT.
6. In a chat, type @FinFlashes before your question.

**Grok:** grok.com/connectors, New Connector, then Custom, and paste the same address.

**Claude Code**

```bash
claude mcp add --transport http finflashes https://mcp.finflashes.com/mcp
```

## Tools

| Tool | What it does |
|---|---|
| `list_datasets` | The datasets available on your plan, with what each holds and its date coverage. |
| `get_releases` | Statistics as first published, with scheduled release time (UTC and IST), recorded time and the press-release quote. |
| `get_calendar` | Upcoming Indian and US releases with their scheduled times. |
| `get_table` | Data tables such as monthly CPI and IIP series and FII/DII flows. |
| `get_daily_prices` | Daily prices for Indian listed securities (paid plans). |
| `get_minute_bars` | One-minute price bars (paid plans). |
| `search_news` | Market news summaries by words, stock symbol and date (paid plans). |

All tools are read-only. Which datasets you see depends on your plan.

## Plans

- **Free:** 5 requests a day and the last 6 months of data, no card.
- **Pro:** ₹300 + ₹54 GST = ₹354 a month: 200 requests a day and the full history.
- **Pro Plus:** more data and a higher limit. See https://finflashes.com/plans.

Paid plans are sold to customers in India. Every payment comes with a GST invoice.

## About this repository

This repository holds the documentation for the hosted FinFlashes MCP server. The server itself is operated by
FinFlashes and is not open source. Data comes from official and licensed sources.

FinFlashes reports what was published and when. It is information only, not investment advice.

Questions and support: support@finflashes.com
