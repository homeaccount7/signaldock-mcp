# SignalDock

For SignalDock clients. Sign-in required.

Connects a SignalDock client account to an MCP-compatible client. Accounts are
arranged directly with SignalDock at [signaldock.app/contact](https://www.signaldock.app/contact).
Read-only.

## Connect

This package configures one Streamable HTTP server:
`https://www.signaldock.app/api/mcp`.

```json
{
  "mcpServers": {
    "signaldock": {
      "type": "http",
      "url": "https://www.signaldock.app/api/mcp"
    }
  }
}
```

The client asks you to sign in to your SignalDock account in the browser. No key
or shared credential is bundled. This repository holds the connection
configuration only, not the hosted server.

## Links and license

- [Contact](https://www.signaldock.app/contact)
- [Privacy](https://www.signaldock.app/privacy)
- [Terms](https://www.signaldock.app/terms)

See [LICENSE](LICENSE). Research and information only, not investment advice.
