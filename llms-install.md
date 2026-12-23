# Installing Air Radar (for AI agents)

Air Radar is a hosted remote MCP server. There is nothing to download, build or run, and no key is needed.

1. Add this server to the app's MCP settings:

```json
{
  "mcpServers": {
    "airradar": {
      "type": "streamableHttp",
      "url": "https://airradar.pro/api/developer/mcp/public"
    }
  }
}
```

Some apps name the type `http` or `streamable-http`, or need only `url`. More about the tools: https://airradar.pro/mcp/public-data

2. Check it: call `search_companies` with `{"query": "nvidia"}`. It should return NVDA.
