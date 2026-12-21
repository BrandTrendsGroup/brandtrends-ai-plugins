# BrandTrends for AI assistants

Connects AI assistants to the BrandTrends MCP server
(`https://intelligence.brandtrends.ai/api/mcp`): brand KPIs per survey wave,
country, gender and age band; demand by product category; the brands an
audience also wants or likes. You sign in with your BrandTrends account, and
need API access in BrandTrends Intelligence.

Full guide: <https://intelligence.brandtrends.ai/developers/mcp>

## Claude (Claude Desktop, Claude Code, Cowork)

This repository is a Claude plugin marketplace. In Claude Desktop:
**Customize → Plugins → Add marketplace**, enter `BrandTrendsGroup/brandtrends-ai-plugins`,
then install **brandtrends**. In Claude Code:

```
/plugin marketplace add BrandTrendsGroup/brandtrends-ai-plugins
/plugin install brandtrends@brandtrends
```

Then sign in to the BrandTrends connector when Claude asks.

On claude.ai (web, then desktop and mobile), without the plugin:
[Add BrandTrends to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=BrandTrends&connectorUrl=https%3A%2F%2Fintelligence.brandtrends.ai%2Fapi%2Fmcp)
opens the *Add custom connector* dialog already filled in.

## Gemini CLI

This repository is also a Gemini CLI extension:

```
gemini extensions install https://github.com/BrandTrendsGroup/brandtrends-ai-plugins
```

## Other chat apps

ChatGPT, Gemini (web app) and Le Chat connect by URL: see the guide.

---

Source of truth: `integrations/ai-plugins/` in the BrandTrends Intelligence
repository. Edit it there; this repository is a copy.
