# VAT Number API MCP server (remote)

Hosted MCP server that lets an AI agent validate a VAT number before it issues an invoice or onboards a B2B customer.

- **Endpoint:** `https://vatnumberapi.com/mcp`
- **Transport:** Streamable HTTP (stateless)
- **Official MCP Registry id:** `com.vatnumberapi/vat`
- **Homepage and docs:** [vatnumberapi.com](https://vatnumberapi.com/)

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
- Pro: 9 EUR/month, 5000 checks per month, key sent as `Authorization: Bearer <key>`. See [VAT Number API pricing](https://vatnumberapi.com/#pricing).

The same quota applies to the REST API (`https://vatnumberapi.com/openapi.json`) and to the MCP endpoint.

## Quick test

```bash
curl -s -X POST https://vatnumberapi.com/mcp \
  -H 'content-type: application/json' \
  -H 'accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"check_vat","arguments":{"vat":"FR40303265045"}}}'
```

## Example response (real call, 7 December 2026)

`structuredContent` returned by `check_vat` for `FR40303265045`:

```json
{
  "input": "FR40303265045",
  "normalized": "FR40303265045",
  "country": "FR",
  "format_valid": true,
  "checksum_valid": true,
  "registry": "VIES",
  "registry_status": "valid",
  "name": "SA SODIMAS",
  "address": "11 RUE AMPERE\n26600 PONT DE L ISERE",
  "request_date": "2026-12-07T20:56:59.919Z"
}
```

When the free quota is used up, the tool does not fail at protocol level: it returns a result with `isError: true` and `{"error": "free_daily_limit", "limit": 20, "upgrade": "https://vatnumberapi.com/#pricing"}`, so the agent can tell the user why it stopped.

When VIES itself fails (`MS_UNAVAILABLE`, `MS_MAX_CONCURRENT_REQ`, `INVALID_INPUT`, `TIMEOUT`), the tool returns `registry_status: "unavailable"` or a dated cached answer instead of a wrong `invalid`. Real responses for each code and the matching retry policy: [VIES API error codes and retry](https://vatnumberapi.com/vies-api-error-codes?ref=gh-mcp-readme).

## How this server was built and published

Step by step guide (stateless Streamable HTTP handler, registry HTTP domain auth with ed25519, measured delays before directory listings): [Publishing a remote MCP server to the official registry](https://dev.to/ricco020/publishing-a-remote-mcp-server-to-the-official-registry-the-exact-steps-and-the-timings-i-measured-1h3n).

## License

Documentation under MIT. The hosted service is operated by vatnumberapi.com.
