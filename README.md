# DomainKits for Orca

Domain data for the agents you run in [Orca](https://github.com/stablyai/orca). The plugin adds the hosted [DomainKits MCP server](https://github.com/domainkits/domainkits-mcp), so Claude Code, Codex and the other agents Orca launches can research domains while they work.

## What your agents can do

- **Find a name for a project**: check availability across TLDs, with registration and aftermarket prices
- **Search domains**: newly registered, expired, deleted, aged, active and for-sale domains
- **Look up a domain**: WHOIS, DNS records, status codes and other domains on the same nameserver
- **Protect a brand**: typosquat variants of a domain and which of them are registered
- **Follow trends**: keyword search volume, and keyword and TLD registration trends

## Install

1. In Orca, open **Settings → Plugins** and search for **DomainKits**.
2. Install and enable the plugin.
3. The server appears in **Settings → MCP servers**, under **From plugins**.

Requires Orca 1.4.276 or later. The plugin contains no code: it only adds the server address `https://api.domainkits.com/v1/mcp`.

## Try it

- "Suggest ten names for this project and check which .com and .dev domains are available."
- "Who registered example.com, and when does it expire?"
- "Show .com domains registered this week that contain 'agent'."
- "Which lookalikes of our domain are already registered?"

## Links

- [DomainKits](https://domainkits.com)
- [All MCP tools](https://github.com/domainkits/domainkits-mcp#tools)
- [Privacy policy](https://domainkits.com/privacy)

MIT license.
