---
title: "Firecrawl MCP"
---

Firecrawl is an optional external service you connect to Magec. Magec does not include or enable it by default. See [MCP Tools](/docs/mcp/) for the general setup and per-agent tool selection.

[Firecrawl](https://firecrawl.dev) is a data connector for AI agents. Its hosted [MCP server](https://docs.firecrawl.dev/mcp-server) gives an agent `firecrawl_search` for finding sources, `firecrawl_scrape` for reading a URL as Markdown or structured data, and `firecrawl_parse` for documents. The hosted endpoint works without an API key for these tools, with usage limits. With a Firecrawl API key, the same server also reaches data providers through [Firecrawl Alexandria](https://alexandria.firecrawl.dev), an API aggregator. Your agent's LLM runs on its configured backend and has its own costs.

## Configure the server

In the Admin UI, go to **MCP Servers**, click **New**, and enter these fields:

```text
Name:     Firecrawl
Type:     HTTP
Endpoint: https://mcp.firecrawl.dev/v2/mcp
Prompt:   Use firecrawl_search when you need current information.
          Use firecrawl_scrape to read relevant source URLs before answering.
          Cite the sources you use.
```

To use a Firecrawl API key, add `Authorization` as a header key and `Bearer YOUR_API_KEY` as the value under **Headers**. Leave **Skip TLS verification** off. Without a key, no `Authorization` header is needed.

## Try it

Save the server, then [enable it on the agent](/docs/mcp/#connecting-mcp-servers-to-agents) you want to use for research. Try asking: "Find the Model Context Protocol documentation, read its introduction, and explain what MCP connects. Include the source URL."

The agent can search for sources and read their content through Magec's HTTP transport. If the tools are missing, check that the server is enabled on that agent and that Magec can reach `https://mcp.firecrawl.dev`. If you hit a keyless usage limit, add a Firecrawl API key or consult the [Firecrawl MCP documentation](https://docs.firecrawl.dev/mcp-server).
