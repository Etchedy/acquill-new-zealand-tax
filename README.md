# Acquill New Zealand Tax

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-etchedy-acquill-new-zealand-tax-19c7cae5/badge.svg)](https://www.tensorblock.co/mcp/servers/github-etchedy-acquill-new-zealand-tax-19c7cae5)

Search Inland Revenue's rulings, statements and guidance for New Zealand from Claude, ChatGPT or any other AI app that takes MCP connectors. It is free, needs no sign-in or API key, and has no monthly limit.

Address: `https://tax-nz.acquill.com/mcp` (Streamable HTTP)

## What it covers

- Interpretation statements, questions we've been asked, public rulings, operational and practice statements, in full.
- Technical decision summaries and recent case summaries.
- Inland Revenue's articles on new tax legislation.
- Guidance from ird.govt.nz for individuals, businesses and employers.
- Rates and thresholds by tax year, each with its source.

Every result has the official page's address and the date it was read.

## Not covered

- The text of the Acts (see legislation.govt.nz).
- Court and Taxation Review Authority decisions in full.
- Private and product rulings.
- Customs and excise duties.

## Add it

- **Claude.** Settings, Connectors, Add custom connector, then paste the address.
- **ChatGPT.** Turn on developer mode in Settings, then create a connector with the address and no authentication.
- **Claude Code.** `claude mcp add --transport http acquill-new-zealand-tax https://tax-nz.acquill.com/mcp`
- **Cursor, VS Code and other MCP apps.** Add a remote server with this JSON:

```json
{ "mcpServers": { "acquill-new-zealand-tax": { "url": "https://tax-nz.acquill.com/mcp" } } }
```

## Tools

| Tool | What it does |
| --- | --- |
| `search_tax` | Search Inland Revenue's tax material for New Zealand. Ask a whole question or give key words; a number ("IS 25/01", "QB 24/02") or a section ("section CB 3") works too. |
| `get_document` | Read a result of search_tax by its ID. Long documents come in windows: continue with next_start_char. To start at a search hit, give its passage_index as passage (the passage before it is included). |
| `tax_rates` | Dated New Zealand tax rates from Inland Revenue pages: personal, company, trust, gst, fringe_benefits, kiwisaver, provisional_tax, interest, depreciation, property, vehicle_and_home. year is a tax year such as 2026-27 (1 April 2026 to 31 March 2027); leave empty for the current one. |
| `check_coverage` | What is loaded, how current it is, and what is not covered. |

All tools are read-only.

## Try

> A client sold a rental in November 2026 that they bought in May 2025. Does the bright-line test apply, and can anything else tax the gain?

## About

This repository holds the connector's public listing files. The server runs at https://tax-nz.acquill.com. It is published by [Acquill](https://acquill.com/new-zealand-tax-connector), which makes an AI agent for accounting firms. Acquill also publishes a [Canadian tax connector](https://acquill.com/canadian-tax-connector) and an [Australian one](https://acquill.com/australian-tax-connector).

It is a research tool, not tax advice. Inland Revenue does not endorse it. Questions are answered and not stored. See the [privacy page](https://tax-nz.acquill.com/privacy).

Support: hello@acquill.com
