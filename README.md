# Clarivate IPOne for Antigravity

This plugin connects Antigravity to Clarivate IPOne MCP servers across trademarks, patents, and IP litigation:

| Server key | Tool prefix | Endpoint | Documentation |
| :--- | :--- | :--- | :--- |
| `trademarks` | `mcp_ipone_trademarks_` | `https://ipone.clarivate.com/trademarks/mcp` | [CompuMark MCP Docs](https://ipone.clarivate.com/trademarks/mcp/docs) |
| `patents` | `mcp_ipone_patents_` | `https://ipone.clarivate.com/patents/mcp` | [Derwent Patents MCP Docs](https://ipone.clarivate.com/patents/mcp/docs) |
| `litigation` | `mcp_ipone_litigation_` | `https://ipone.clarivate.com/litigation/mcp` | [Darts-IP Litigation MCP Docs](https://ipone.clarivate.com/litigation/mcp/docs) |

Available tools depend on the signed-in account and product entitlements. Results are not legal advice or a substitute for an exhaustive clearance or freedom-to-operate search.

## Validate and test

From this directory, with the Antigravity CLI installed:

```bash
agy plugin validate --strict .
agy plugin install .
agy plugin list --json
```

Local installation does not publish the plugin.

## Authentication and publication

All three endpoints use OAuth 2.0. Confirm OAuth compatibility and test sign-in for each server (including accounts entitled to only a subset of the three products) before publication:

- If a server supports open RFC 7591 dynamic client registration, confirm Antigravity can register and sign in.
- If dynamic registration restricts redirect URIs, allowlist `https://antigravity.google/oauth-callback` for local surfaces and `https://antigravity.google.com/oauth/callback` for Remote Agents.
- Otherwise, register an OAuth client with the required callback URIs. For a public PKCE client, configure its verified client ID as `oauth.clientId` in the server entry. For a confidential client, provide credentials through the Antigravity Marketplace partner intake form or Google partner contact; never commit a plaintext client secret.

After strict validation and authenticated end-to-end testing, submit the plugin through the Antigravity Marketplace partner intake form. This package has not been submitted or published.
