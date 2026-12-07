# VAT Number API MCP server (remote)

Hosted MCP server that lets an AI agent validate a VAT number before it issues an invoice or onboards a B2B customer.

- **Endpoint:** `https://vatnumberapi.com/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Official MCP Registry id:** `com.vatnumberapi/vat`
- **Homepage and docs:** https://vatnumberapi.com/

This repository documents the hosted endpoint. There is nothing to install or run locally.

## Tool

### `check_vat`

Validate a VAT number: format, checksum (FR, GB, XI, NO, CH, AU) and live EU VIES registry status with company name and address when the member state returns them.

| Argument | Type | Description |
| --- | --- | --- |
| `vat` | string, required | VAT number with 2-letter country prefix, e.g. `FR40303265045`, `DE811907980`, `GB980780684` |

## Connect

**Claude Code**

```bash
claude mcp add --transport http vatnumberapi https://vatnumberapi.com/mcp
```

**mcp.json** (Cursor, VS Code, other clients)

```json
{
  "mcpServers": {
    "vatnumberapi": {
      "url": "https://vatnumberapi.com/mcp"
    }
  }
}
```

**With a Pro key**

```json
{
  "mcpServers": {
    "vatnumberapi": {
      "url": "https://vatnumberapi.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

## Limits and pricing

- Free: 20 checks per day per IP, no sign-up.
- Pro: 9 EUR/month, 5000 checks per month, key sent as `Authorization: Bearer <key>`. See https://vatnumberapi.com/

The same quota applies to the REST API (`https://vatnumberapi.com/openapi.json`) and to the MCP endpoint.

## Quick test

```bash
curl -s -X POST https://vatnumberapi.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_vat","arguments":{"vat":"FR40303265045"}}}'
```

## License

Documentation under MIT. The hosted service is operated by vatnumberapi.com.
