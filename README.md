# Productboard plugin

Connects your AI agent to [Productboard](https://www.productboard.com) through the hosted Productboard MCP server (`https://mcp.productboard.com`).

With it, your agent can:

- Log customer feedback from emails, calls and chats
- Search features, initiatives and specs, and answer questions from your product data
- Create and update features and initiatives, and write and edit specs
- Build from the current spec, so what gets built matches what the team agreed

The agent sees only what you can see in Productboard.

## Requirements

- A Productboard account
- A workspace admin must turn on MCP access for the workspace

## Install

**Cursor:** install **Productboard** from the [marketplace](https://cursor.com/marketplace). On first use, sign in to Productboard in the browser (OAuth).

**Manual setup:** add the server to your client's MCP config:

```json
{
  "mcpServers": {
    "productboard": {
      "type": "http",
      "url": "https://mcp.productboard.com"
    }
  }
}
```

## Documentation

[Productboard MCP Server](https://developer.productboard.com/reference/mcp-server)

## Support

Email ecosystem@productboard.com.

## License

[MIT](LICENSE)
