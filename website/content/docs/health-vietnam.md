---
title: "Health Vietnam MCP"
---

Health Vietnam is an optional external read-only service you connect to Magec. Magec does not include or enable it by default. See [MCP Tools](/docs/mcp/) for general setup and per-agent tool selection.

[Health Vietnam MCP](https://github.com/healthvietnam/healthvietnam.com) exposes 12 read-only tools for searching evidence-based medical reference guides, browsing topic graphs, and running WHO Asia-Pacific clinical/nutrition calculators over Streamable HTTP with no account or API key required (CC BY 4.0; informational reference only, not for diagnosis). Never send personally identifiable information (PII) or protected health information (PHI) to a public remote endpoint.

## Configure the server

In the Admin UI, go to **MCP Servers**, click **New**, and enter these fields:

```text
Name:     Health Vietnam
Type:     HTTP
Endpoint: https://healthvietnam.com/mcp
Headers:  User-Agent = Magec (https://github.com/achetronic/magec)
Prompt:   Use search_medical_guides and calculate_health_metric for general informational lookups with de-identified parameters only.
          Do not include patient identifiers or personal health records in MCP requests.
```

In **Headers**, add `User-Agent` as the key and `Magec (https://github.com/achetronic/magec)` as the value. Leave **Skip TLS verification** off. No `Authorization` header is required.

## Try it

Save the server, then [enable it on the agent](/docs/mcp/#connecting-mcp-servers-to-agents). Try asking: "List the available Health Vietnam health topics, or calculate WHO Asia-Pacific BMI for a 35-year-old male, height 170 cm, weight 68 kg."

If the tools do not appear, confirm the server is enabled on that agent and that Magec can reach `https://healthvietnam.com/mcp`. Consult the [Health Vietnam repository](https://github.com/healthvietnam/healthvietnam.com) for the full tool catalog and `SKILL.md` skills.
