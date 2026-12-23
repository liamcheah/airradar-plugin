# Using Air Radar without a connected MCP server

First choice: connect the server in the app's MCP settings. Address: `https://airradar.pro/api/developer/mcp/public`, type Streamable HTTP, no sign-in.

If the app cannot connect MCP servers but can send web requests, the same tools answer a plain HTTPS POST to that address. No key is needed. Send only the research question, never personal or account details.

List the tools and their inputs:

```bash
curl -s https://airradar.pro/api/developer/mcp/public \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Call one:

```bash
curl -s https://airradar.pro/api/developer/mcp/public \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_company_financials","arguments":{"symbol":"NVDA"}}}'
```

The answer is in `result.content[0].text`. If the request fails, say that Air Radar could not be reached. Do not fill the gap with remembered figures.
